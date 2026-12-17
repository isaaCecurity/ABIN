# 10. Hosting, cost, and the stages we grow through

The rule we follow: **grow in small stages, each designed, priced and approved before it exists** (delivery rule). We don't build Stage C infrastructure in Phase 1. We do write code that won't need rewriting when we move up: stateless servers, state off-host, infrastructure as code, containers, S3-compatible storage. **All prices are estimates from Dec 2026, unverified; check the provider's page before buying.**

## 10.1 Stage A: Phase 1 open preview (budget $50–300/month)
**Provider:** a budget cloud with managed Postgres, S3-compatible object storage, firewalls, an OpenTofu provider and an EU region. **Recommendation: DigitalOcean**. It is simpler for a small team than AWS, Azure or GCP, and unlike Hetzner it has managed Postgres. **Region:** Frankfurt or London, whichever **measures** lower latency from Lagos during setup. Record the choice as D-12.

```
Cloudflare (DNS, edge, WAF, tunnel) ──▶ prod host (2 vCPU / 4 GB, Ubuntu LTS)
                                          ├─ cloudflared, Caddy, Grafana Alloy, deploy agent
                                          ├─ web ×2, sql-console ×1, worker ×1, valkey ×1   (Docker)
                                          └─ /data/releases (local SSD)
                                        managed Postgres (1 GB, daily backup + PITR, TLS, allowlisted to host)
                                        object storage bucket(s): raw/ (versioned+locked), releases/, exports/
                                        second provider (e.g. Backblaze B2, object lock): encrypted backups
staging host (1 vCPU / 2 GB) — same shape, smaller, behind Cloudflare Access
```

| Item | Estimate (USD/month) |
|---|---|
| Production host 2 vCPU / 4 GB + weekly provider backups | ~$29 |
| Staging host 1 vCPU / 2 GB | ~$12 |
| Managed Postgres, smallest plan | ~$15 |
| Object storage (250 GB plan) | ~$5 |
| Second-provider backup storage with object lock (tens of GB) | ~$1–3 |
| Cloudflare (Free plan: DNS, CDN, WAF managed rules, Tunnel) | $0 |
| Grafana Cloud free tier, Sentry free/developer tier, Healthchecks.io free, an uptime probe free tier | $0 |
| Identity provider, free or startup tier | $0 (verify; see D-11) |
| Secrets manager, free tier | $0 (verify; see D-27) |
| Transactional email | $0–15 |
| Domain(s) | ~$2 |
| **Total** | **≈ $65–85/month** |

**What Stage A can't do:** survive the loss of the host without about 1 h of downtime, or promise 99.9%. That's accepted for a public preview (see [06 §6.1](06-reliability.md)), written into the design-partner agreements, and stated in the free terms.

**Sizing check:** with 2 vCPUs and 4 GB, the published release (< 200 MB) sits in the page cache, two web containers use about 300–500 MB each, the SQL console is capped at 512 MB, and the worker gets about 1 GB during dbt builds. A load test at 2× the stage's peak (100 req/s, after open sign-up raised the peak to 50 req/s) confirms it ([01 §1.6](01-workload-and-capacity.md)). If it doesn't pass, the first fix is a lower free-tier daily cap, not a bigger host; the second is moving to the 4 vCPU / 8 GB size (about $25 a month more).

## 10.2 Stage B: high availability (when any trigger fires)
**Triggers:**
- A paying customer needs 99.9%.
- Sustained CPU above 60%, or p95 above SLO at peak, after cache tuning.
- Phase 3 paid tiers are approaching, or free-tier traffic regularly reaches its daily cap.

**Changes:**
- **2+ production hosts in different provider failure domains**, each a copy of the Stage A host's web part. The **worker runs on one host only**, with a lock (one active scheduler).
- **A load balancer in front:** Cloudflare Load Balancing (a tunnel per host, health-checked), or the provider's load balancer with Cloudflare in front.
- **Postgres with a standby node** (managed high availability) and automatic failover. Connection pooling with PgBouncer (or the provider's pooler) once there are more than about 4 containers.
- **Shared Valkey** becomes a managed instance (both hosts need the same rate-limit counters).
- **Weekly patch reboots are staggered** across hosts.

**Estimated cost:** ≈ $150–220/month.

## 10.3 Stage C: Phase 2, the Nigerian restricted zone
**Trigger:** the first signed supplier or lender data agreement, **before** any partner data arrives.

- **Provider:** a Nigerian provider chosen by quote: Lagos primary, backups in a second Nigerian city (Abuja). Candidates from the research include Rack Centre, MainOne/Equinix, Galaxy Backbone, Layer3, Nobus, Kasi and local VPS providers. **Requirements to ask in the quote:**
  - S3-compatible object storage (or capacity to run MinIO);
  - managed or self-run Postgres;
  - ISO 27001 or similar certification;
  - an NDPA processor agreement (s.29);
  - support terms;
  - an exit path.
- **Shape:** 1–2 small VMs (upload service and worker), object storage, Postgres, a local Loki and Prometheus for logs, and an encrypted backup to Abuja. The same container image and OpenTofu modules with a different provider configuration (the reason for portable choices in Stage A).
- **Connectivity:** **none inbound from the public zone.** The Nigerian side pushes signed aggregate releases out with a write-only key ([04 §4.5](04-data-platform.md)). Suppliers reach the upload host directly (DNS-only, mTLS).
- **Option, if latency to the EU proves a problem for users:** also move the *public zone* to Lagos, giving one region for everything. Decide this from measured latency and Nigerian provider quality, not upfront.
- **Budget warning:** Stage B + C together may exceed **$300/month**. Get quotes early. If the budget doesn't move, the fallback is to stay on Stage A + C (single public host) until revenue arrives.

## 10.4 Stage D: Phase 3–4 scale (hundreds to 1,000+ req/s)
**Triggers:** sustained traffic above about 50% of Stage B capacity, autoscaling clearly needed, or more than about 6 hosts to manage by hand.

| Need | Answer | Not before |
|---|---|---|
| More API throughput | Add web instances (stateless). Each holds the release locally. | Measured need |
| Autoscaling | A managed container platform (managed Kubernetes or the provider's app platform) with a **maximum instance count set from the budget**, scale-out fast and scale-in slow, and an alert on "at max for 1 h" | More than about 6 hosts, or spiky load |
| Free-tier traffic | Cache public, non-tenant pages and docs at Cloudflare; strict quotas | Phase 3 |
| Big exports | A dedicated export worker pool with a queue | Export queue wait > 1 min |
| Ad-hoc analytics on raw partner data (billions of rows) | ClickHouse (self-run in Nigeria) or a bigger DuckDB host, **inside the restricted zone** | A real query need that DuckDB on one large host can't meet |
| KYB vendor calls | An async client pool, per-vendor circuit breakers, cache per consent token | Phase 3 |
| Multiple countries | Per-country config (consent text, retention, data location, breach clock) and per-country restricted zones | Phase 4 |

**Why not Kubernetes now?** It adds a control plane, networking, upgrades, RBAC and a lot to learn and secure, all for scale we won't have for a long time. Plain Docker on 1–2 hosts with a pull-based deploy agent is enough. Plan the move when the triggers fire, not before.

## 10.5 Cost guardrails (from day one)
- A **billing alert** at 50%, 80% and 100% of the monthly ceiling, set *before* creating resources. The ceiling is written in [../decisions.md](../decisions.md).
- A **cost check in infrastructure PRs** ([08 §8.4](08-delivery.md)).
- **Quotas per tenant and per key**, so a free user can't run up costs ([02 §2.6](02-edge-and-network.md)).
- **Read the bill monthly.** Remove what isn't used.
- **Exports in object storage expire after 7 days**, and old releases move to cold storage after 90 days (not deleted: they're the audit trail).
