# 6. Reliability: SLOs, failure modes, backups, disaster recovery

This applies `rules/recovery.md`, `rules/operations.md` and the autoscaling and rate-limit parts of `rules/web-api.md`.

## 6.1 Service level objectives (SLOs)
An **SLO** is the target we promise ourselves. The **error budget** is how much failure the target allows. When the budget is spent, reliability work comes before features.

| SLO | Phase 1–2 target | Phase 3+ target | Measured by |
|---|---|---|---|
| API availability (non-5xx responses / all valid requests, monthly) | **99.5%** (≈ 3 h 39 min/month budget) | **99.9%** (≈ 43 min/month) | Caddy and app metrics plus an external probe |
| API latency, origin p95 / p99 | < 300 ms / < 800 ms | same | App histogram |
| Workbench page load (Lagos, mobile 4G profile, p75) | LCP < 2.5 s | same | Synthetic browser check |
| Data freshness | Each source in the release within its cadence + 7 days | same | Release manifest vs schedule |
| Data correctness | 0 releases published that fail release checks | same | Release gate log |
| Restore | Monthly restore drill passes | same | Drill record |

**Why 99.5% first:** one host (Stage A) can't honestly promise 99.9%. A host failure plus a rebuild takes about 1 hour. Phase 1 is a public preview (D-35): design partners accept that in writing, free users get no availability promise (the terms say so), and a status page tells everyone when we're down. Reaching 99.9% needs Stage B (two hosts, database standby). See [10](10-hosting-and-scaling.md).

## 6.2 Failure modes: what breaks, what users see, what we do
| Failure | User impact | Mitigation built in | Recovery |
|---|---|---|---|
| One web container crashes | None. Caddy routes to the other one. | 2 containers, health checks, restart policy | Automatic |
| The whole host dies | **Outage** (Stage A) | Disposable host built from IaC, state off-host | Rebuild from OpenTofu: **RTO 1 h** (to be measured in a drill). Stage B removes this. |
| Postgres unavailable | Published data reads **keep working** for already-verified keys (60 s cache) and cached sessions. Sign-ins, key management and new keys fail with 503. | Cached key verification, usage buffered in memory/Valkey | Managed failover (Stage B standby), else restore (§6.5) |
| Valkey unavailable | Rate limits fall back to a stricter per-process limit. Cache misses go to DuckDB, which is still fast. | Fail-open or fail-closed decided per endpoint ([02 §2.6](02-edge-and-network.md)) | Restart; nothing durable is stored there |
| Object storage unavailable | None for reads (the release is on local disk). The pipeline and exports pause. | Local release copy | Retry with backoff; alert if over 1 h |
| A bad release slips through | Wrong numbers served | Release gates, human approval on anomalies, signed manifests | **Roll back the pointer: under 5 min** |
| Source format changed | No new data (stale), no wrong data | Contract validation quarantines it | Fix the adapter; freshness alert |
| Cloudflare outage | Outage at the edge | Accepted dependency (D-21) | Runbook: DNS-only to a load balancer with an allowlist (manual, about 30–60 min) |
| IdP outage | New sign-ins fail; existing sessions and API keys keep working | Our own sessions after sign-in | Wait; status page notice |
| SQL console overloaded or hung | Console slow or failing; **API unaffected** | Separate container, CPU and memory limits, 10 s kill, concurrency caps | Automatic |
| Traffic surge or scraping | Throttled clients get a 429 | Layered rate limits, quotas, cache | Tune limits |
| Region or provider-wide loss | Outage | Backups in a second provider, IaC for a second region | DR rebuild: **RTO 8 h** (target, untested) |
| Compromise or ransomware | Potential data loss or integrity damage | Object-locked raw data, immutable backups, signed releases | Rebuild clean from IaC and a backup **older than the intrusion** |
| Nigerian site down (Phase 2) | Benchmarks stop updating; the public API keeps serving the last release | One-way push design | Restore the Nigerian site; there is no impact on public reads |

## 6.3 Timeouts, retries and backpressure (a budget per hop)
| Hop | Timeout | Retries | Notes |
|---|---|---|---|
| Cloudflare → origin | 100 s (platform default) | none | Normal requests finish far sooner. Big exports run async. |
| Caddy → web | read 30 s, write 60 s | 1 retry, only for idempotent GET on a connection error | |
| web → Postgres | connect 3 s, statement 5 s | none at this layer | A bounded pool of 10 per container; waiting for a connection times out at 2 s, then 503 |
| web → Valkey | 100 ms | none | Falls back on miss or error |
| web → sql-console | 12 s | none | The console kills at 10 s |
| web → IdP (token exchange) | 5 s | 1 with jitter | Circuit breaker: after 5 failures in 30 s, fail fast for 30 s |
| worker → sources | 60 s per request | 3 with exponential backoff + jitter, honouring `Retry-After` | |
| API clients (our docs advise) | n/a | Honour `Retry-After`, cap retries, add jitter | Retry at one layer only |

- **Retry at exactly one layer.** Stacked retries multiply load during an outage.
- **Backpressure:** every queue and pool has a maximum size. When it's full, we reject quickly with a 503 and `Retry-After` rather than slowing everyone down.

## 6.4 Health checks
- `GET /healthz/live`: is the process up? It never checks dependencies. Docker uses it to restart crashed processes.
- `GET /healthz/ready`: can this instance serve? It checks that a release is loaded and verified, the Postgres pool can check out a connection within 500 ms, and the process isn't draining. Caddy uses it for routing. **It deliberately does not fail on Valkey**, because Valkey failures are degradable. One slow optional dependency mustn't take every instance out of rotation (the autoscaling rule).
- **Worker health:** "the last job cycle succeeded within the expected window", reported by dead-man's-switch pings, not by a port.

## 6.5 Backups (3-2-1-1-0) and RPO/RTO
**RPO** is how much data we could lose. **RTO** is how long we can be down. Both count from the failure, not from when we start restoring.

| Store | Copies | RPO | RTO | How |
|---|---|---|---|---|
| Postgres (control plane) | 1) provider's daily backup + point-in-time recovery, 2) **nightly encrypted `pg_dump` to object storage at a second provider with object lock**, 3) weekly copy to a third location (an offline archive or a different account) | 5 min with PITR; 24 h worst case | 1 h | The database's own tools, never copying live files |
| Raw snapshots | Object-locked primary + replicated to the second provider | 0 (immutable once written) | 4 h | Bucket replication / scheduled sync with a write-only credential |
| Releases | Rebuildable from raw + git; also replicated | 0 | 1 h (re-point) or 4 h (rebuild) | Same |
| Code, IaC, docs | GitHub + a weekly mirror to a second git host | 0 | 1 h | Mirror job |
| Secrets | Secrets-manager export, encrypted, offline, two holders | 24 h | 2 h | Quarterly export, after each change of a root secret |
| Vendor settings (Cloudflare, IdP, registrar) | As code where possible (OpenTofu); the rest documented in `Docs/Ops/vendor-settings.md` | n/a | 4 h | Quarterly review |
| Restricted zone (Phase 2) | Same pattern, all copies **in Nigeria** (Lagos primary, Abuja backup) | 24 h | 8 h | Nigerian providers only |

- **The backup credential can write, but not delete or overwrite.** Object lock retention is 35 days minimum, which is longer than it usually takes to notice an intruder.
- **Restore drills:**
  - Monthly: restore a sample (yesterday's `pg_dump`) into a fresh, throwaway database, compare row counts and a checksum with a record made at backup time, and time it.
  - Yearly: a **full rebuild from the recovery kit alone** (IaC, backups and the offline secrets export) into a new account.
  - A failed drill counts as an incident.
- **Alerts** fire on a backup failure **and** on a missing backup (no success within 26 h).

## 6.6 Recovery order (it follows the dependency order)
1. Identity and access to vendor consoles (break-glass if needed).
2. Secrets (offline export, if the manager is lost).
3. Code and IaC (GitHub or the mirror).
4. Network edge (Cloudflare DNS and tunnel).
5. Postgres (restore).
6. Object storage (raw and releases).
7. Hosts (OpenTofu apply, cloud-init, deploy images by digest).
8. Verify: health checks, a smoke test (sign in, query, export), cross-tenant test.
9. Communicate.

The runbook (`Docs/Ops/runbooks/disaster-recovery.md`, to be written) holds the exact commands, with a "last tested" date per step. **It is stored outside the systems it recovers** (a printed copy and a copy in the offline kit).

## 6.7 Changing things safely
- **Rolling deploy:** replace web container 1, wait for ready, replace container 2. If the new version fails ready within 60 s, stop and keep the old one.
- **Database migrations** follow *expand → migrate → contract*: add new columns or tables first (compatible with the running code), deploy the code, then remove old things in a later release. No migration locks a table for more than a second at our size. Each migration's SQL is read in the PR, and destructive steps are named.
- **Feature flags** (a table in Postgres, cached for 30 s) put risky features behind a flag that defaults to off.
- **Data changes** go through releases and the gate. They are never edited in place.
