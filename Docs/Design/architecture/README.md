# ABIN architecture

**Who this is for:** Isaac and the engineers and analysts who join later. Each document explains *why* as well as *what*. Words in *italics* on first use are defined in the [glossary](glossary.md).

**Status:** v0, 2026-12-17. Everything here is `design`. Nothing is built yet. It extends [../system-plan.md](../system-plan.md) and must agree with [../decisions.md](../decisions.md), [../threat-model.md](../threat-model.md) and [../data-map.md](../data-map.md). If they disagree, fix one of them in the same PR.

## How to read this folder
| # | Document | Answers |
|---|---|---|
| 1 | [01-workload-and-capacity.md](01-workload-and-capacity.md) | What does the system actually do all day, how big is it, and what does that mean for the design? |
| 2 | [02-edge-and-network.md](02-edge-and-network.md) | What happens between a user's browser and our code: DNS, CDN, WAF, tunnel, reverse proxy, TLS, firewalls, rate limits |
| 3 | [03-application.md](03-application.md) | The services, the API design, caching, sessions and API keys, background jobs |
| 4 | [04-data-platform.md](04-data-platform.md) | How data moves from a source to a published, versioned release that the API serves |
| 5 | [05-security.md](05-security.md) | Identity, authorization, secrets, encryption, hosts, supply chain |
| 6 | [06-reliability.md](06-reliability.md) | SLOs, failure modes, timeouts, backups, disaster recovery |
| 7 | [07-observability.md](07-observability.md) | Logs, metrics, traces, alerts, and the checks that alert when something stays silent |
| 8 | [08-delivery.md](08-delivery.md) | Git, CI, building, deploying, migrations, environments, infrastructure as code |
| 9 | [09-frontend-and-accessibility.md](09-frontend-and-accessibility.md) | The workbench UI, WCAG 2.2 AA, performance on Nigerian mobile networks |
| 10 | [10-hosting-and-scaling.md](10-hosting-and-scaling.md) | Where it runs, what it costs, and the stages we grow through (and what triggers each) |
| 11 | [11-code-structure.md](11-code-structure.md) | Repo layout, modules, the rules for which module may import which, key interfaces |
| | [glossary.md](glossary.md) | Plain definitions |

## The one idea to take from WhatsApp

WhatsApp's "typing…" indicator works well because its engineers designed for **that feature's shape**:
- It is ephemeral, so it is never written to a database.
- It goes only to the people in that chat.
- It is best-effort, so a lost message doesn't matter.
- It runs over connections that are already open.

The lesson isn't "copy WhatsApp's stack". The lesson is to **work out the shape of your workload, then design for that shape.**

ABIN's shape is the opposite of a chat app. It's covered in detail in [01-workload-and-capacity.md](01-workload-and-capacity.md):

| Property | Chat app (WhatsApp) | ABIN |
|---|---|---|
| Writes | Billions of small writes per day from users | A few batch jobs a week, all from us |
| Reads | Each message read by a few people | The same published numbers read many times by many customers |
| Freshness | Milliseconds | Days to quarters (statistics are published quarterly or annually) |
| What must never go wrong | Losing a message | **Publishing a wrong number, leaking a supplier's data, or breaking a licence** |
| Real-time needs | Core of the product | Almost none (export progress at most) |
| Data size | Petabytes | The whole published dataset fits in one server's memory for years |

So ABIN's architecture rests on five ideas, and every later document applies them:

1. **Do the work at publish time, not at request time.** Compute, check and suppress everything in a batch job. A request then only *looks up* answers that are already safe. That's why the API can be fast and cheap, and why privacy rules can't be bypassed through a query.
2. **Published data is an immutable, versioned *release*.** Each release has an ID, a hash and a manifest. App servers load a release read-only. Rolling back means pointing at the previous release. Caches are keyed on the release ID, so they never go stale.
3. **Keep the moving parts few and boring.** We build a *modular monolith*, not microservices: one web/API service, one isolated SQL console service, one worker, one Postgres. Two people can't run twenty services well, and our scale doesn't need them.
4. **Stateless app servers, with state in a few known places.** State lives in Postgres (accounts, keys, audit), object storage (raw snapshots and releases) and a small cache. Any app server can be killed and replaced, which is what makes scaling out and zero-downtime deploys possible.
5. **Hard boundaries around sensitive data.** The public zone, the restricted zone (Nigeria, partner data) and the personal zone (Nigeria, Phase 3) are separate machines with separate credentials. Data flows **one way, outward, and only as aggregates**. The public side has no credential that can read the restricted side.

## Big picture (Phase 1, then Phase 2)
```
                         ┌──────────────────────── Cloudflare (edge, Lagos PoP) ────────────────────────┐
 User browser / script ─▶│ DNS · TLS 1.3 · WAF · DDoS · edge rate limits · caching of static assets     │
                         └───────────────────────────────┬──────────────────────────────────────────────┘
                                                         │ Cloudflare Tunnel (outbound-only from origin)
                    ┌──────────────── PUBLIC ZONE: app host(s), EU region in Phase 1 ────────────────┐
                    │  cloudflared ─▶ Caddy (reverse proxy, local load balancing, headers, limits)     │
                    │                   ├─▶ web/API containers ×2 (FastAPI, stateless)                 │
                    │                   │      ├─ reads: current release (DuckDB file, read-only)      │
                    │                   │      ├─ cache + rate-limit counters: Valkey                  │
                    │                   │      └─ accounts/keys/audit: managed Postgres (TLS)          │
                    │                   └─▶ sql-console container (sandboxed, published data only)     │
                    │  worker container: scheduled ingest → dbt build → checks → publish release      │
                    └──────┬──────────────────────────────────────────────────────────────┬────────────┘
                           │ write raw snapshots / releases                                │ backups (append-only)
                   Object storage (EU): raw/, releases/                       Second provider, object-locked
                           ▲
                           │ PHASE 2: one-way push of *aggregate releases only* (write-only credential)
                    ┌──────┴────────── RESTRICTED ZONE: Nigeria (Lagos), backups in Abuja ──────────────┐
                    │ supplier upload endpoint (HTTPS, mTLS/signed URLs) → validation → restricted store │
                    │ → disclosure control → aggregate release                                            │
                    └─────────────────────────────────────────────────────────────────────────────────────┘
```

## Decisions this folder adds
New decision rows D-20 to D-34 are recorded in [../decisions.md](../decisions.md). This folder also replaces D-07: the data pipeline runs on our own worker, not in GitHub Actions, because CI must hold no production credentials.

## What this folder does not cover
- Accounting and billing ledgers in detail. That's a Phase 3 design.
- Mobile apps.
- Legal advice.
- Accessibility, which the engineering skill doesn't cover. The rules here come from WCAG 2.2, written from general knowledge, not from a source checked in this repo.

Prices are estimates from December 2026. **Check them before buying.**
