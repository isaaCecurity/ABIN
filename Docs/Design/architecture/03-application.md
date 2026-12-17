# 3. Application: services, API, caching, identity in the app, jobs

Rules applied: `rules/app-design.md`, `rules/identity-secrets.md` and OWASP ASVS 5.0 level 2.

## 3.1 A modular monolith, in three process types
We ship **one codebase and one container image**, started in three roles:

| Process | Runs | Count (Stage A) | Talks to | Must never |
|---|---|---|---|---|
| `web` | FastAPI app serving `app.` (HTML) and `api.` (JSON/CSV), routed by host | 2 containers × 2–4 Uvicorn workers | Postgres, Valkey, local release files, `sql-console` (internal HTTP), object storage (read releases, presign exports) | Write releases; reach raw or restricted data |
| `sql-console` | Sandboxed query runner over the published release | 1 container | Nothing except receiving requests from `web` | Reach Postgres, Valkey, the internet, or anything but `published.duckdb` |
| `worker` | Scheduled pipeline (ingest → build → check → publish), export jobs, usage flush, retention purges | 1 container | Postgres, object storage (write raw and releases), allowlisted source URLs | Serve user traffic |

**Why not microservices?** Each service needs its own deploys, monitoring, network rules, versioning and failure handling. That cost is worth paying when separate *teams* must deploy separately, or when parts scale very differently. Neither is true for a two-person team at this traffic. A modular monolith gives the same clean boundaries *inside* the code ([11-code-structure.md](11-code-structure.md)), and a module can be lifted into its own service later if a real need appears.

The two splits we **do** make are for **security and resource isolation**, not for scale:
- `sql-console` runs user-written SQL, so it gets its own locked-down container with no network.
- `worker` holds write credentials for releases, so `web` doesn't need them.

## 3.2 Runtime details
- **Python 3.12, FastAPI, Uvicorn.** Request handlers are `async`. DuckDB and other blocking calls run in a bounded thread pool. Each thread gets its own DuckDB cursor, because a DuckDB connection object isn't shared across threads; the read-only database is opened once per process.
- **Process supervisor:** Docker restart policy `unless-stopped` and health checks. Inside the container, Uvicorn runs with `--workers N`, where N is 2 for a 2-vCPU host.
- **Graceful shutdown.** On `SIGTERM`, readiness goes false, so Caddy stops sending new requests. In-flight requests drain for up to 25 s, the usage buffer is flushed, then the process exits. That's what makes rolling deploys lossless.
- **Configuration** comes from environment variables, validated at start-up with `pydantic-settings`. A missing or invalid setting stops start-up, so the app fails closed. Secrets are injected at run time ([05-security.md](05-security.md)).

## 3.3 API design (v1)
**Style:** REST over HTTPS, JSON by default, read-mostly, documented by an OpenAPI 3.1 file generated from the code and published at `docs.<domain>`.

| Resource | Endpoints (examples) |
|---|---|
| Catalogue | `GET /v1/sources`, `GET /v1/licences`, `GET /v1/releases/current` |
| Reference | `GET /v1/geo?level=lga&parent=NG-LA`, `GET /v1/geo/{code}`, `GET /v1/sectors` |
| Overlays (Layer 2) | `GET /v1/overlays?geo=NG-LA&indicator=…&from=2020&to=2026` |
| Benchmarks (Layer 3) | `GET /v1/benchmarks?geo=NG-LA-IKJ&sector=RET-01&period=2026Q3` |
| Exports | `POST /v1/exports` (async job; `Idempotency-Key` header) → `GET /v1/exports/{id}` → signed download URL |
| Keys (org admin) | `GET/POST/DELETE /v1/keys` (POST needs `Idempotency-Key`) |
| Entities (Phase 3) | `GET /v1/entities/{id}` needs scope `kyb:lookup` and a valid consent token |

**Conventions:**
- **Every response carries provenance**, in this envelope:
  ```json
  {"data": [...],
   "meta": {"release_id": "2026-12-15.1", "as_of": "...",
            "attribution": ["Source: World Bank, WDI (CC BY 4.0). Modified by ABIN."],
            "licences": ["CC-BY-4.0"], "confidence": {"min": 0.71, "max": 0.93},
            "next_cursor": "..."}}
  ```
  CSV responses carry the same attribution in a header comment row and in a `Link` header to the release manifest.
- **Filters:** only listed query parameters are accepted, validated against an allowlist of codes. Unknown parameters return a 400 error, never a silent ignore.
- **Pagination** is cursor-based (an opaque, signed cursor), with `limit` ≤ 1,000. Offset pagination isn't used, because it gets slow and inconsistent across releases.
- **Errors** use RFC 9457 `application/problem+json` with `type`, `title`, `status` and `request_id`. They never include stack traces or SQL. `401` means not authenticated, `403` not allowed, `404` hides records the caller isn't allowed to know exist, `422` is a validation failure, `429` and `503` carry `Retry-After`.
- **Conditional requests:** the `ETag` is a hash of `release_id` plus the normalized query. `If-None-Match` returns `304`. A lender's systems can poll cheaply.
- **Versioning:** `/v1` in the path. Breaking changes go to `/v2`. We keep `/v1` for at least 6 months after `/v2` and announce removal with `Deprecation` and `Sunset` headers.
- **Formats:** `Accept: application/json` (default), `text/csv` or `application/vnd.apache.parquet`. CSV escapes cells starting with `= + - @ \t \r` so spreadsheets don't run them as formulas (ASVS 1.2.10).
- **Idempotency:** GET never changes state. POSTs that create things accept an `Idempotency-Key`, and the result is stored for 24 h so a retry doesn't create duplicates.

## 3.4 Caching, three levels
| Level | What | Key | Lifetime | Invalidation |
|---|---|---|---|---|
| Cloudflare edge | **Static assets only** (hashed file names), public docs | URL | 1 year (immutable names) | New deploy, new names |
| In-process LRU (per web worker) | Serialized responses for published data | `release_id + normalized query + format` | Until the release changes, max 10k entries | Automatic: a new release means new keys |
| Valkey (shared) | Expensive aggregates and export manifests; rate-limit counters; API-key verification results (60 s) | Same | TTL | Release change or key revoke (we delete the key entry on revoke) |

**Rules:**
- **Authentication and authorization run before any cache lookup.** The cache stores *published data*, which is the same for every authorized tenant, never "tenant X's view". Per-tenant data (keys, saved queries) is never cached.
- **Authenticated API responses aren't cached at Cloudflare.** They send `Cache-Control: private, max-age=300` and `Vary: Authorization`.
- **Stampede protection:** when many requests miss the same key at once, only one computes it and the rest wait for that result (single-flight).

## 3.5 Sessions and API keys
**Browser sessions:**
- Sign-in uses the IdP (OIDC code flow with PKCE; MFA is enforced there; see [05](05-security.md)).
- On return, we create **our own server-side session**:
  - a random 256-bit ID, of which only its SHA-256 is stored in Postgres;
  - a cookie `__Host-abin_session` with `Secure; HttpOnly; SameSite=Lax; Path=/`;
  - an idle timeout of 30 min and an absolute timeout of 12 h;
  - a new ID at sign-in.
- Disabling a user deletes their sessions. Changing email or MFA, or creating keys, needs a fresh sign-in within the last 10 minutes.
- **CSRF:** every state-changing request from the workbench carries a per-session CSRF token. htmx sends it as a header, checked on the server. SameSite=Lax is a second layer.

**API keys:**
- **Format:** `abin_live_<8-char prefix>_<43 chars base64url of 32 random bytes>`, with `abin_test_…` for staging. The fixed prefix lets secret scanners (GitHub push protection, our CI) spot leaked keys.
- **Storage:** we store the prefix plus **HMAC-SHA-256(pepper, key)**. **We don't use Argon2id for API keys.** Argon2id is deliberately slow and memory-hard, which protects *low-entropy human passwords*. A 256-bit random key can't be brute-forced, so a fast keyed hash is safe, and it avoids spending about 50 ms and 19 MiB of RAM on every API call. The pepper lives in the secrets manager, not the database, so a database leak alone doesn't allow offline checking. **This corrects plan task 4.1, which said Argon2id; see D-25.**
- **Verification:** look up by prefix, compare HMACs in constant time, cache the result in Valkey for 60 s. **Revoking a key also deletes its cache entry**, so revocation takes effect at once. The worst case, if Valkey loses the delete, is 60 s.
- **Shown once** at creation, then never again. Keys have scopes, an optional expiry, last-used time and IP, and they appear in the audit log.

## 3.6 Authorization (who may do what)
- **One policy function**, `authorize(actor, action, resource)`, in `abin/auth/policy.py`. Every route calls it, and a test checks that every route is covered by enumerating them. Role → permission mapping lives in code, so a change to it is reviewed in a PR.

| Role | Can |
|---|---|
| `viewer` | Read workbench and published data |
| `analyst` | viewer + SQL console + exports + own API keys |
| `org_admin` | analyst + invite or remove users in own org + manage org keys |
| `abin_admin` | ABIN staff: tenants, plans. **Separate admin accounts**, with hardware-key MFA. |

- **Tenant isolation in two layers:**
  1. Every repository function for tenant-owned tables takes `tenant_id` from the authenticated context, never from the request.
  2. **Postgres Row-Level Security** on those tables uses `current_setting('abin.tenant_id')`, set per transaction. If a code path forgets the filter, the database still returns nothing.
- **Cross-tenant tests** (plan task 4.3): tenant A's key or session tries B's keys, saved queries, exports and users, and every attempt returns 404. Each test was seen to fail first.

## 3.7 Background work (`worker`)
- **Queue: Postgres-based** (`SELECT … FOR UPDATE SKIP LOCKED`), through a maintained library such as Procrastinate. It needs no extra component, and jobs commit in the same transaction as the rows they relate to. We'd move to a dedicated broker only if we pass hundreds of jobs per second.
- **Jobs:**

| Job | Trigger | Timeout | Retries | Idempotent how |
|---|---|---|---|---|
| `pipeline.run(source)` | Schedule (weekly per source; daily in Phase 2) or manual | 2 h | 2, with backoff | Snapshot keyed by `source + fetch date + content hash` |
| `release.build_and_publish` | After pipeline success | 1 h | 0: a failure needs a person | Release ID is unique; publishing is a pointer swap |
| `exports.run(id)` | `POST /v1/exports` | 10 min | 1 | Export ID |
| `usage.flush` | Every 5 s from web (buffer) + a sweeper job | 30 s | Yes | Event IDs, `ON CONFLICT DO NOTHING` |
| `retention.purge(class)` | Daily | 30 min | 0 (alert) | Verifies, writes evidence, checks legal holds (compliance rule) |

- **Dead-man's switch:** every scheduled job pings an outside check (Healthchecks.io or similar) on success. A missing ping alerts. "No alerts" doesn't mean healthy ([07](07-observability.md)).

## 3.8 Loading releases in `web` (zero-downtime data updates)
1. Every 60 s, each web worker reads `releases/current.json` (a pointer) from object storage, using a cached ETag.
2. If the release ID changed, it downloads the release to local disk (`/data/releases/<id>/`), **checks the SHA-256 of every file against the signed manifest**, and opens it read-only.
3. It atomically swaps the in-memory reference. In-flight requests finish on the old release, which is closed after 60 s and deleted after 24 h.
4. If download or verification fails, it keeps serving the old release, raises an alert, and retries with backoff.

**Rollback** means rewriting the pointer to the previous release ID. Every instance follows within about 60 s.

## 3.9 SQL console design
- `web` receives the query, checks the role (`analyst`), the concurrency limit and the size (≤ 10 KB). It then parses it with **sqlglot**: **exactly one `SELECT` or `WITH … SELECT`**, with no `ATTACH`, `INSTALL`, `LOAD`, `COPY`, `PRAGMA`, `SET` or table functions that read files. The parser is a first filter, not the boundary.
- It forwards the query to `sql-console` over the internal Docker network, together with `request_id` and `user_id`.
- `sql-console` runs it in a **pre-forked worker process** that holds a read-only connection to `published.duckdb`, with:
  - `enable_external_access=false` and `autoload_known_extensions=false`;
  - `threads=1`, `memory_limit=512MB` and a capped temp directory;
  - `lock_configuration=true`.

  The query is wrapped as `SELECT * FROM (<query>) LIMIT 10001`. A watchdog **kills the process after 10 s**, because DuckDB has no statement timeout, and a fresh process replaces it.
- The container has no network except the link to `web`, a read-only root filesystem, a non-root user, all Linux capabilities dropped, a seccomp default profile, and CPU and memory limits.
- **Audit:** the query text and its hash, the user, the duration, the row count and the result status go to `audit_log` in Postgres (restricted access), **not** into general logs.

## 3.10 Real-time features: what we use and why
ABIN has almost no real-time needs, so **we don't run WebSockets**. Each long-lived connection costs memory and complicates deploys and load balancing.
- **Export progress:** the page polls `GET /v1/exports/{id}` every 2 s with htmx while the job runs, then stops.
- If a real need for server push appears later (for example a supplier upload status board), we'd use **Server-Sent Events** first: plain HTTP, and it works through Cloudflare.
