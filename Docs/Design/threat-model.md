# Threat model v0 (Phase 1, with Phase 2–3 items marked)

Written before any code, per `.claude/skills/abin-engineering/rules/security.md`. Update it whenever the design changes. The architecture is in [system-plan.md §3](system-plan.md).

**Control status:** `design` means planned only, `built` means the code exists, `tested` means a failing test proves it works. Today every control is `design`.

## Assets
| # | Asset | Why it matters |
|---|---|---|
| A1 | Supplier and lender submissions (C2, Phase 2) | Commercially confidential; may be CBN payment data; losing it ends the supplier relationship |
| A2 | Personal-zone records and consent tokens (C3, Phase 3) | NDPA breach, harm to sole proprietors |
| A3 | Published benchmarks and overlays | Integrity: lenders make credit decisions on them |
| A4 | API keys, sessions, identity provider tenant | Access to all of the above; quota theft |
| A5 | Control-plane database (users, usage, audit log) | Customer staff personal data; audit evidence |
| A6 | Secrets: cloud tokens, DB passwords, IdP client secret, CI tokens | Full compromise |
| A7 | CI/CD pipeline and repository (including `.claude/` instruction files) | Code runs with secrets; can change everything |
| A8 | Budget | Runaway query, egress or compute cost |
| A9 | Licence compliance | Using RED/AMBER data costs credibility with NBS, CBN and CAC |

## Data flows and trust boundaries
```
[Public sources] --HTTPS--> (Ingest job) --> [Raw snapshots] --> (dbt) --> [published.duckdb] --> (API) --HTTPS--> [Customer: browser / script]
                                                                                 \--> (SQL console container, read-only) --/
[Supplier SFTP/portal] --HTTPS/SFTP--> (Ingest, Nigeria) --> [Restricted store, Nigeria] --> (Disclosure control) --> published   (Phase 2)
[Customer] --OIDC--> [Identity provider] ; (API) <--> [Postgres control plane]
[Developer] --git push--> [GitHub] --> (CI, secrets) --> [Hosting]
```
The trust boundaries are:
- **B1**, internet to the API and workbench.
- **B2**, the API to the SQL console container.
- **B3**, the public zone to the restricted and personal zones.
- **B4**, CI to production.
- **B5**, ABIN to vendors (IdP, cloud, KYB).
- **B6**, outbound fetches from ingest jobs.

## STRIDE by boundary
| Boundary / element | Threat (STRIDE) | Control | Test that fails if removed | Status |
|---|---|---|---|---|
| B1 API | **S** stolen or guessed API key | Keys are 32 random bytes, stored as peppered HMAC-SHA-256 (D-25); only a prefix is shown; rate limit per key and IP; revocation | Unit test: a key cannot be verified from the stored hash; brute-force test gets 429 | design |
| B1 API | **E/I** tenant A reads B's keys or saved queries (IDOR) | Tenant check on every record, server side | **Cross-tenant test (plan task 4.3)** | design |
| B1 Web | **S/T** session theft, CSRF, XSS | OIDC with PKCE and MFA; Secure/HttpOnly/SameSite cookies; CSRF tokens; CSP | Header scan in CI; CSRF test | design |
| B1 API | **D** abuse or scraping of all cells | Quotas per key and tenant; pagination caps | 429 test at quota | design |
| B1 API | **R** customer denies a query | Append-only `audit_log` and `usage_event` | DB role has no UPDATE/DELETE on `audit_log` (task 4.1) | design |
| B2 SQL console | **E/I** reaching raw or restricted data, reading files, loading extensions | Separate `published.duckdb` only; read-only; `enable_external_access=false`; autoload off; `lock_configuration=true`; own container with no secrets and no network | **Test task 4.5**: `raw`, `read_csv('/etc/passwd')` and `INSTALL httpfs` all fail | design |
| B2 SQL console | **D** expensive query | App-side timeout (DuckDB has none), memory, thread and row caps | Long-query test stopped at the timeout | design |
| B2 SQL console | **I** tracker or differencing attack on aggregates | Only suppressed, published cells exist in the file; secondary suppression; frozen patterns | Property test (task 3.1): a suppressed cell cannot be recovered | design |
| B3 zones | **I** published cell reveals one merchant or supplier | Disclosure control ([disclosure-control.md](disclosure-control.md)) | Property tests on synthetic data | design |
| B3 zones | **I** restricted data reaches the public zone | Separate stores and credentials; only the publish job writes to published | Credential scope review; the publish job's output is checked against rules | design (Phase 2) |
| B3 zones | **I** personal data leaves Nigeria | C2/C3 hosted in Nigeria, backups included | Infra-as-code check: region pinned | design (Phase 2–3) |
| Ingest B6 | **T** a poisoned or changed source file | sha256 manifest per snapshot; diff alerts on large changes; allowlisted URLs; no redirects | Reproducibility test (task 2.5) | design |
| Ingest B6 | **I** SSRF or call-home from a compromised job | Egress allowlist | Egress test | design |
| Licence gate | **T** a non-GREEN source ingested by mistake | Adapter refuses unless the licence status allows | **Test task 2.4** | design |
| B4 CI | **E** malicious dependency or action runs with secrets | Actions pinned to SHAs; lockfile; dependency audit; least-privilege tokens; no secrets on PR builds from forks | Planted-secret CI test (task 1.2) | design |
| B4 CI | **T** unreviewed change to `main` | Branch protection plus one human review (vendor console, checked by hand monthly) | Manual monthly check | design |
| A6 secrets | **I** secret in code, logs or chat | Secrets manager; secret scanning; logs redact | CI secret scan | design |
| B5 vendors | **S/I** compromise of the IdP or cloud account | MFA on all vendor consoles; named owner; exit plan per vendor | Manual quarterly review | design |
| A3 integrity | **T** wrong numbers published | dbt tests; confidence and source shown; rebuild from snapshots gives the same hashes | Rebuild-hash check (plan §8) | design |
| A8 budget | **D** cost blow-up | Cost alarm at budget; quotas | Alarm fired on purpose (task 5.4) | design |
| A7 agents | **T** prompt injection through fetched docs or source data changes code | Fetched content treated as data; agent instruction files reviewed like code | Review | design |

## Assume breach
| If compromised | It can reach | How we would know | Recovery |
|---|---|---|---|
| An API key | That tenant's quota and published data only | Usage spike alert | Revoke and reissue |
| The SQL console container | `published.duckdb` (public data only) | Container restarts, error alerts | Redeploy from image |
| The API host | Postgres control plane, published data | Failed-auth and denied-access alerts | Rotate all secrets on the host, rebuild from IaC, restore DB |
| A CI token | Production deploy | Unexpected deploys or commits | Rotate the token and every secret CI could read; audit commits |
| Ingest in Nigeria (Phase 2) | Restricted store | Integrity diffs, access logs | Rotate; notify suppliers per contract; NDPC 72h if personal data is involved |

## Accepted risks (on purpose, with reason)
- **AR-1.** Phase 1 control-plane data (customer staff emails) is hosted in the EU. The volume is small, and the basis is recorded in the [data-map.md](data-map.md) transfer register. Revisit when the personal zone starts.
- **AR-2.** Phase 1 has no WAF or CDN, only rate limits and quotas. The attack surface is small and it is invite-only. Revisit at open access (Phase 3). **Out of date:** Phase 1 sign-up is now open (D-35) and Cloudflare sits in front (D-21). This model must be re-reviewed (see the plan's progress tracker).

## What would change this model
Adding free SQL over anything other than suppressed published tables; adding any personal or partner data; opening sign-up to the public; adding new vendors; changing hosting.
