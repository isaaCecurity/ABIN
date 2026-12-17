# 1. Workload and capacity

Architecture starts from numbers: what the system does, how often, and how much. These are **estimates**. Replace them with measured values from `usage_event` as soon as design partners are using the system. Every estimate has a "measure by" note.

## 1.1 What happens in the system (the "operations")
| Operation | Who | How often (Phase 1 → Phase 3) | Read or write | Needs to be… |
|---|---|---|---|---|
| Browse workbench (tree, KPI cards, charts) | Analyst at a lender | Tens → thousands of page views a day | Read | Fast and accessible on mobile networks |
| API lookup: overlays or benchmarks for one LGA × sector | Lender's system, often during a loan application | Hundreds → about 50,000 a day | Read | Fast (p95 < 300 ms), always available during business hours |
| SQL console query | Analyst | Tens → hundreds a day | Read (heavy) | Sandboxed; may be slow (seconds); must never hurt API latency |
| Export (CSV or Parquet) | Analyst | Tens a day | Read (big) | Streamed; large ones run as a background job |
| Self-service sign-up (D-35) | Any analyst | Tens a day at launch; bursts after any publicity | Write (small) | Bot-checked, rate-limited per IP, audited |
| Sign-in, manage keys, invite users | Users and org admins | Tens → hundreds a day | Write (small) | Correct and audited |
| Usage metering | Every API call | Same as API calls | Write (tiny, many) | Must not slow requests: **buffered and batch-inserted** |
| Ingest + transform + publish | Worker | Weekly (macro) → daily (Phase 2 partner data) | Write (batch) | Correct, reproducible, checked before anyone sees it |
| Supplier upload (Phase 2) | Payment processors | Daily or monthly files | Write (batch, Nigeria) | Validated, isolated, never exposed raw |
| KYB lookup (Phase 3) | Lender | Hundreds → thousands a day | Read through a vendor | Consent-checked, depends on vendor latency (1–3 s), cached per consent |

**Shape:** at least 99% of requests are reads of data that changes at most once a day. Writes are rare, small (accounts and keys), or batch (ingest). This is a **read-heavy, slow-changing, correctness-critical** workload. See the WhatsApp comparison in [README](README.md).

## 1.2 Data size (why one machine is enough for years)
| Dataset | Rough rows | Rough size (Parquet, compressed) |
|---|---|---|
| Geography reference (37 states, 774 LGAs, about 8–9k wards) | ~10k | < 5 MB including boundaries |
| Sector taxonomy | ~60 | KB |
| Macro overlays (World Bank national series plus future state-level series) | ~100k–500k | < 50 MB |
| LGA × sub-sector × quarter benchmarks: 774 × 45 = 34,830 cells per quarter, × 40 quarters (10 years) | ~1.4M | ~50–150 MB |
| State and national roll-ups | ~70k | small |
| Entity anchor (Phase 3): Nigeria has about 40M MSMEs (SMEDAN 2020), but only consented or verified entities are stored | 10k → a few million | < 5 GB |

**Consequence:** the entire *published* dataset fits in the RAM of a small server (4–8 GB) for the foreseeable future. DuckDB answers single-cell lookups in about a millisecond and scans in milliseconds to seconds. **We don't need a distributed warehouse** (BigQuery, Snowflake or ClickHouse clusters) for serving. We would reconsider only for ad-hoc analytics over billions of raw partner rows (see Stage D in [10-hosting-and-scaling.md](10-hosting-and-scaling.md)).

## 1.3 Traffic targets (what we design and test for)
| Stage | Tenants / users | Average API rate | Peak we design for | Measure by |
|---|---|---|---|---|
| Phase 1 (open preview, D-35) | 3–10 lender tenants + 100–1,000 free analyst accounts | ~1 request/s | **50 req/s** | `usage_event` in month 1 |
| Phase 2 | 10–30 lender tenants + up to ~3,000 free accounts | ~1–2 req/s | **50 req/s** | monthly |
| Phase 3 (paid tiers) | 100–300 / ≤ 3,000 paid users, plus free accounts | ~5–10 req/s (≈ 0.5–1M/day) | **200 req/s** | monthly |
| Phase 4 | 1,000+ | tens/s | **1,000 req/s**, by adding instances (horizontal) | quarterly |

**How the numbers come out:**
- **Peak:** about 10× the average, because traffic bunches into Nigerian business hours (08:00–18:00 WAT).
- **Average:** 50 lenders × 1,000 applications a day × 1 lookup is about 0.6 req/s. We use 10× that again for safety.
- **Free accounts (D-35):** analysts browse and query rather than call the API from loan systems, so they add workbench and console load more than API load. Their total is bounded by the free tier's daily cap (plan task 4.7), not by how many sign up, so a burst of sign-ups can't push the host past its peak. The Phase 1 peak was raised from 20 to 50 req/s to cover browsing bursts after publicity.
- **One instance:** a single FastAPI process with 2 to 4 workers serving from an in-memory cache can handle hundreds of simple lookups per second. **This is our assumption. It is verified by load testing (§1.6), not taken on faith.**

## 1.4 Latency budget (p95, a user in Lagos)
| Hop | Budget | Note |
|---|---|---|
| DNS + TLS handshake | ~0 after the first request | Cloudflare terminates TLS in Lagos. HTTP/2 and HTTP/3 reuse connections. |
| Edge → origin (Lagos → EU) | ~100–200 ms round trip | **Estimate, measure it.** This is the biggest part. In Phase 2 we can move the public zone to Lagos (see [10](10-hosting-and-scaling.md)). |
| Reverse proxy | < 2 ms | |
| Authentication (API key check) | < 2 ms | Cached result (§3.5) |
| Data lookup | < 5 ms | In-memory DuckDB or cached response |
| Serialize + compress | < 5 ms | |
| **Total target** | **p95 < 300 ms, p99 < 800 ms** | Turned into an SLO in [06-reliability.md](06-reliability.md) |

## 1.5 Design consequences (each applied later)
1. **Cache aggressively, keyed by release ID.** Published data only changes when a release changes, so a cache entry never goes stale while the release is current ([03](03-application.md)).
2. **Don't write to the database on every request.** Usage events are buffered in memory or in Valkey and batch-inserted every few seconds. Losing a few seconds of usage counts in a crash is acceptable. Audit-log writes for security actions are **not** buffered.
3. **Heavy reads go elsewhere.** The SQL console and large exports run in separate containers with their own CPU and memory limits, so they can't starve API lookups.
4. **Scale reads by copying, not by sharing.** Each app instance holds its own read-only copy of the current release. Adding instances adds capacity with no shared database bottleneck.
5. **Only the control plane is a classic database.** Postgres handles accounts, keys and audit, a small, write-light workload. A single managed instance with a standby is enough well into Phase 3.

## 1.6 How we verify these numbers
- **Load test** (k6 or Locust) against staging before the public launch and before each new stage. Scenario: 60% benchmark lookups, 10% overlays, 20% workbench pages, 5% SQL console queries, 5% exports (more browsing and console than before, because of free analyst accounts). Ramp to the stage's peak × 2. Pass if p95 stays under 300 ms at the origin and the error rate stays under 0.1%.
- **Synthetic latency check** from a Lagos location every 5 minutes (an uptime service with an African probe; if none is available, a small VM in Lagos).
- **Review this file** whenever measured traffic passes 50% of the current stage's peak.
