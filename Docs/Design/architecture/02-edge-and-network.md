# 2. Edge and network: from the browser to our code

Rules applied: `.claude/skills/abin-engineering/rules/web-api.md` and `security.md`.

## 2.1 One request, step by step
A lender's analyst in Lagos opens `https://app.<domain>/benchmarks?lga=NG-LA-IKJ&sector=RET`:

1. **DNS.** The browser asks for `app.<domain>`. Cloudflare DNS answers with a Cloudflare edge address, not our server's. Our server's IP is never published.
2. **TLS at the edge.** The browser connects to the nearest Cloudflare data centre (Lagos) over TLS 1.3 with HTTP/2 or HTTP/3. Cloudflare holds the public certificate.
3. **Edge protection.** Cloudflare's DDoS protection, WAF managed rules, bot checks and the edge rate limit run here. Static assets (CSS, JS, fonts, icons) are served from the edge cache.
4. **Tunnel to the origin.** Cloudflare forwards the request through a **Cloudflare Tunnel**. `cloudflared` on our host keeps an *outbound* encrypted connection open to Cloudflare. **Our host has no open inbound ports at all**: nothing on the internet can connect to it directly, so origin lockdown is built in.
5. **Reverse proxy.** `cloudflared` hands the request to **Caddy** on the host. Caddy:
   - sets security headers;
   - enforces size limits and timeouts;
   - adds a request ID;
   - strips any client-supplied `X-Forwarded-*` headers and sets trusted ones;
   - load-balances across the two web containers with health checks.
6. **Application.** A FastAPI container checks the session, applies the rate limit, authorizes, looks up the answer in the current release (cache first), records usage in a buffer, and returns the response.
7. **Back out.** The same path in reverse. Cloudflare compresses with Brotli at the edge.

## 2.2 Why each layer exists
| Layer | Job | Why not skip it |
|---|---|---|
| **Cloudflare DNS** | Authoritative DNS, DNSSEC, records as code | Registrar DNS is weak. Cloudflare DNS is free, fast and has an API for OpenTofu. |
| **Cloudflare edge (CDN/WAF)** | TLS close to users, DDoS absorption, WAF, edge rate limiting, static caching | A single small server can't absorb a DDoS. A Lagos PoP improves handshake time on Nigerian networks. |
| **Cloudflare Tunnel** | Connects the origin without inbound ports | Replaces "firewall to Cloudflare IP ranges plus keep the list updated" (`rules/web-api.md` asks for that refresh to fail closed). The tunnel removes the problem. |
| **Caddy (reverse proxy)** | Local load balancing across containers, headers, limits, zero-downtime deploys, request IDs | Lets us run 2+ app containers and roll them one at a time. One config file is simpler than Nginx, and it does TLS automatically for any non-tunnel use. |
| **App** | Authentication, authorization, business logic | |

**Trade-offs we accept (recorded as D-21):**
- Cloudflare terminates TLS, so it sees request contents. That makes it a *processor* under NDPA, and it goes in the transfer register ([../data-map.md](../data-map.md)).
- We depend on Cloudflare's availability. The way out is to point DNS directly at a load balancer with a firewall allowlist. That path is written in the runbook, but it isn't pre-built.
- **Partner data never passes through Cloudflare.** In Phase 2 the supplier upload endpoint in Nigeria uses DNS-only (grey cloud), with TLS ending on our Nigerian host and mutual TLS. Otherwise partner payment data would be decrypted at an edge we don't control, which could break the CBN localisation rule.

## 2.3 Hostnames
| Name | Points to | Proxied through Cloudflare? |
|---|---|---|
| `app.<domain>` | Workbench (HTML) | Yes (tunnel) |
| `api.<domain>` | REST API (JSON/CSV) | Yes (tunnel) |
| `docs.<domain>` | Public API docs and status (static site) | Yes (Cloudflare Pages or similar static hosting) |
| `upload.ng.<domain>` (Phase 2) | Supplier upload, Nigerian host | **No** (DNS only, mTLS) |
| `<domain>` | Marketing page | Yes |
| *No record for:* admin, DB, Grafana, SSH | Reached only over the ZTNA network (§2.7) | n/a |

Separate `app` and `api` hosts keep cookies off API calls. API clients use `Authorization: Bearer` keys, never cookies, so CSRF can't apply to the API.

## 2.4 TLS everywhere
- **Browser → Cloudflare:** TLS 1.2 minimum, 1.3 preferred, HSTS with `includeSubDomains; preload` once stable, always-HTTPS.
- **Cloudflare → origin:** the tunnel is encrypted end to end to `cloudflared`. If we ever use a direct origin instead, the mode is **Full (strict)** with an origin certificate, never "Flexible" (web-api rule).
- **App → Postgres:** `sslmode=verify-full` with the provider's CA.
- **App → Valkey:** on the same host, private Docker network only. If Valkey moves off-host, TLS plus a password.
- **Worker → sources:** HTTPS with certificate checks. Certificate checks are never turned off.
- **Certificate expiry alert:** 14 days before, for any certificate we manage ourselves.
- **DNS:** CAA records allow only the CAs we use. DNSSEC on.

## 2.5 Load balancing, now and later
| Stage | What balances | Across | Health check |
|---|---|---|---|
| A (Phase 1) | Caddy `reverse_proxy` with `lb_policy least_conn` | 2 web containers on 1 host | `GET /healthz/ready` every 5 s. A container is removed after 2 failures. |
| B (more load or 99.9% target) | Cloudflare Load Balancing (paid add-on) or the cloud provider's load balancer | 2+ hosts, each running Caddy plus containers | Same endpoint, from the load balancer |
| D (Phase 4) | Container platform's ingress | Autoscaled pool | Same |

Two containers on one host in Stage A isn't for capacity. It gives **zero-downtime deploys** (replace one while the other serves) and survives a crash in one process. It doesn't protect against the host dying: that's what Stage B adds. The accepted gap is in [06-reliability.md](06-reliability.md).

**Sticky sessions: none.** Sessions live in Postgres (§3.5), so any container can serve any request.

## 2.6 Rate limiting at every layer (outer looser, inner stricter)
| Layer | Key | Limit (v0, tune by measurement) | Reason | On exceed |
|---|---|---|---|---|
| Cloudflare | Client IP (IPv6 by /64) | 1,200 req/min per IP on `api`, 300 on `app` | Volume and floods. Nigerian carrier-grade NAT puts many users behind one IP, so keep this loose. | Block 60 s |
| Caddy | Connection | Max header size 16 KB, body 1 MB (uploads have their own host), read timeout 30 s | Slowloris, large bodies | 413 / 408 |
| App, per API key | Key ID (token bucket) | 10 req/s, burst 30 (Phase 1) | Fairness, scraping | **429 + `Retry-After`** |
| App, per tenant | Tenant ID, monthly quota | Set by plan (Phase 3) | Cost, billing | 429 with quota message |
| App, expensive endpoints | Global concurrency | SQL console: 1 running query per user, 4 per host. Exports: 2 concurrent per tenant. | Protect the API from heavy work | 429 or queued |
| App, auth-related | Account plus IP | Handled by the IdP (login, MFA). Our invite endpoints: 10 per hour per org admin. | Guessing, abuse | IdP challenge / 429 |
| Postgres | Pool | 10 connections per container, statement timeout 5 s | The database must never be the first thing to feel a surge | 503 + `Retry-After` |

- Counters live in **Valkey** (shared between containers, atomic `INCR` or Lua token bucket).
- **If Valkey is down:** API-key limits fail *open* to a stricter in-process limit per container (reads of public data). Invite and key-creation endpoints fail *closed*. We test both.
- Every refusal is logged with its key, layer and limit. Alerts fire on changes in refusal rates, not on single refusals.
- `RateLimit-Policy` and `RateLimit` headers tell well-behaved clients where they stand.

## 2.7 Network layout and firewall (Stage A, one host)
| Direction | From | To | Port | Allowed? |
|---|---|---|---|---|
| Inbound | Internet | Host | any | **None** (the provider firewall denies all inbound, IPv4 and IPv6) |
| Inbound | ZTNA network (Tailscale or Cloudflare Access) | Host SSH | 22 | Admins only, per user, with MFA |
| Outbound | `cloudflared` | Cloudflare | 7844 (and 443) | Yes |
| Outbound | App, worker | Managed Postgres | 25060 or provider port | Yes, and Postgres's own allowlist accepts only this host |
| Outbound | Worker | Source allowlist (api.worldbank.org, data.humdata.org, …) | 443 | Yes, allowlisted in the app and, from Stage B, at an egress proxy |
| Outbound | All | OS package mirrors, container registry, IdP, log/metric endpoints, object storage | 443 | Yes |
| Outbound | App containers | Cloud metadata endpoint 169.254.169.254 | any | **Blocked** (host firewall rule for the Docker networks) |
| Container ↔ container | sql-console | anything except Caddy | any | **Blocked.** The sql-console network has no route to Postgres, Valkey, the internet or the worker. |

- **Docker caveat:** published Docker ports bypass `ufw`. We publish **no** ports to the host's public interface. Caddy listens on localhost for `cloudflared`, and containers talk on private Docker networks (security rule).
- **IPv6:** turned off on the host unless used, as the security rule says.
- **Proof:** a scheduled outside port scan of the host's public IPv4 and IPv6 must show nothing open. A test from inside the sql-console container must fail to reach Postgres, Valkey and the internet.

## 2.8 Admin access (no public admin ports)
- SSH, Grafana and database consoles are reached only through a **ZTNA** tool (Tailscale, or Cloudflare Access with WARP), with per-user identity, MFA and device approval. No VPN puts admins "on the network".
- The host has one named admin user, SSH keys only (hardware-backed where possible), and no root login.
- The managed Postgres console stays on the provider's website with MFA. Direct `psql` access to production goes through ZTNA to the host, then over TLS. It's logged and reserved for break-glass.

## 2.9 Email and domain hygiene
- **Registrar:** MFA, registrar lock, auto-renew, two administrators.
- **Transactional email** (invites, alerts to customers) goes through a reputable provider (Postmark, Amazon SES or similar) with aligned SPF/DKIM. DMARC starts at `p=none` with reports, then `quarantine`, then `reject`.
- **Domains that send no mail** get `v=spf1 -all`, `p=reject` and a null MX.
- **Subdomain takeover:** delete a DNS record before deleting the resource it points at. DNS lives in OpenTofu, so the plan shows it.
