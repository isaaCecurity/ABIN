# 7. Observability: logs, metrics, traces, alerts

Rules applied: `rules/logging.md` and `rules/operations.md`.

## 7.1 Four signals, four tools
| Signal | Answers | Tool (Stage A) |
|---|---|---|
| **Logs** | What happened, to whom, when | JSON to stdout → **Grafana Alloy** agent on the host → Grafana Cloud Logs (Loki) |
| **Metrics** | How much, how fast, how often, how many errors | OpenTelemetry/Prometheus metrics → Alloy → Grafana Cloud Metrics |
| **Traces** | Where the time went in one request | OpenTelemetry SDK → Alloy → Grafana Cloud Traces (Tempo), sampling 10% (100% of errors) |
| **Errors** | Stack traces, grouped | Sentry (SaaS), or GlitchTip if we self-host later |
| *Outside view* | Is it up from Lagos? Did the job run? | External uptime probe with an African location (Better Stack, Checkly or similar) and **Healthchecks.io** dead-man's switches |

**Why Grafana Cloud:** it has a free tier, one place for all three signals, and standard open formats (OpenTelemetry, Prometheus, Loki), so we can move to self-hosting later. **Its data leaves Nigeria** (logs contain IP addresses, which are personal data). It goes in the transfer register ([../data-map.md](../data-map.md)). **From Phase 2, restricted-zone logs stay in Nigeria:** a small Loki/Prometheus on the Nigerian site, with only content-free metrics (counts, latencies) sent out.

## 7.2 Log format (one schema everywhere)
```json
{"ts":"2026-12-17T10:15:03.120Z","level":"info","service":"web","env":"production",
 "host":"web-1","request_id":"01JF…","trace_id":"…","tenant_id":"…","actor":"user:…|key:abin_live_ab12cd34",
 "action":"benchmarks.read","resource":"NG-LA-IKJ/RET-01/2026Q3","status":200,"duration_ms":14,
 "release_id":"2026-12-15.1","client_ip":"…","peer_ip":"…"}
```
- **UTC timestamps** from NTP-synced clocks. The agent adds the arrival time.
- **The same field names** in every service (`ts`, `service`, `action`, `actor`), and the raw line is kept.
- **Both `client_ip` and `peer_ip`.** The client IP is taken only from Cloudflare's header after the trusted-proxy check ([02](02-edge-and-network.md)).
- **Never logged:** passwords, tokens, API keys (only their prefix), session IDs, cookies, full request bodies, SQL console query text (that goes to `audit_log` only), or partner data values. A **redaction filter** in the logging setup removes known patterns, and a CI test **searches a real captured log** for secrets to prove it (the identity-secrets rule).
- **Log content is untrusted input.** Dashboards and tooling display it and never run it.

## 7.3 Audit log vs application logs
| | Application logs | `audit_log` (Postgres) |
|---|---|---|
| Purpose | Operations and debugging | Evidence: who did what to what |
| Contains | Requests, errors, timings | Sign-ins, key create/revoke, invites, role changes, exports, SQL console queries, release approvals and publications, admin actions, consent checks (Phase 3) |
| Write path | Asynchronous through the agent | **Synchronous, in the same transaction as the action** |
| Mutability | Append-only at the destination | Append-only: the app role has no UPDATE or DELETE; a daily hash chain links each day's rows |
| Retention | 30 days (application), 1 year (security events) | 6 years |

## 7.4 Metrics we collect
- **RED, per route** (Rate, Errors, Duration): request count, 4xx/5xx, latency histogram (p50/p95/p99), split by `app` or `api` and route template (never raw URLs).
- **USE, per host and container** (Utilization, Saturation, Errors): CPU, memory, disk, network, container restarts, OOM kills.
- **Dependencies:** Postgres pool in use and wait time, query time, Valkey latency and errors, object-storage errors, IdP errors.
- **Product and data:**
  - current `release_id` per instance (every instance must agree);
  - age of each source's last snapshot;
  - pipeline run duration and result;
  - release gate failures;
  - suppressed-cell share (Phase 2).
- **Abuse and cost:** 429s by layer and key, quota use per tenant, SQL console kills, export volume, the cloud bill estimate.

## 7.5 Alerts (each one has an owner, a severity and a first action)
| Alert | Severity | Fires when | First action |
|---|---|---|---|
| SLO burn (fast) | Page | 2% of the monthly error budget spent in 1 h | Open `runbooks/api-errors.md` |
| SLO burn (slow) | Ticket | 10% spent in 3 days | Investigate during working hours |
| External probe failing | Page | 2 consecutive failures from 2 locations | Check Cloudflare, tunnel, host |
| Instances on different releases for > 10 min | Ticket | Release IDs differ | Check release download and verify logs |
| Release verify failed | Page | Signature or hash mismatch | **Treat as a possible compromise.** Don't retry blindly; open the incident runbook. |
| Pipeline failed / quarantined | Ticket | Job failure or contract violation | Read the run report; fix the adapter |
| Job didn't run (dead-man's switch) | Ticket | No ping within its window + grace | Check the worker and scheduler |
| Data stale | Ticket | Source older than cadence + 7 days | Check the source and adapter |
| Backup failed or missing | Page | Failure, or no success within 26 h | `runbooks/backup.md` |
| Restore drill overdue | Ticket | No passed drill in 35 days | Run the drill |
| Auth anomaly | Page | Failed sign-ins or key failures per account or IP over short **and** long windows; success from a new country for an admin | `runbooks/incident.md` |
| Cross-tenant denial spike | Page | 403/404 on tenant resources above baseline for one actor | Possible probing; review the actor |
| Cost | Ticket at 80%, page at 100% | Monthly spend forecast vs ceiling | Find the driver; throttle if abuse |
| Certificate expiry | Ticket | Within 14 days | Renew / check automation |
| Host stopped patching | Ticket | No security update applied in 7 days, or reboot pending > 7 days | Patch window |

- **Test every alert once** with made-up data, including the case that must fire.
- **Don't page on noise.** Blocked scans and single 429s are counted, not paged.
- **Paging (Stage A):** to Isaac's phone through the alerting tool's app, with a second person named once there is one. One unacknowledged page escalates after 15 min.

## 7.6 The "expected reporters" list (silence is not health)
`Docs/Ops/expected-reporters.md` lists everything that should report: each host's agent, each container, each scheduled job, the backup job, the external probes, and the Nigerian site (Phase 2). Each entry has a **last-seen age** alert, because an `absent()`-style rule can miss a lost reporter while another one keeps reporting.

## 7.7 Dashboards (keep them few)
1. **Service overview:** SLOs and remaining error budget; RED for `api` and `app`; per-instance view (not just averages).
2. **Data:** release timeline, source freshness, pipeline runs, gate failures.
3. **Security:** sign-ins, failures, key events, 429s, denials, admin actions.
4. **Cost and capacity:** spend vs ceiling, CPU and memory headroom, Postgres connections, disk.

Show percentiles and per-instance series. Averages and sums hide the one bad instance.
