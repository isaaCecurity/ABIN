# ABIN system plan: full scope, Phase 1 in build detail

## Context
ABIN has two founding documents in `Docs/Research/`: Business Plan v3 and the SME Credit Playbook. The repo has no code yet. Isaac asked for a plan for the whole system that rests on those documents and on research, not guesses.

Decisions so far (Isaac, 2026-12-17):
- **Direction:** start with the playbook's narrow entry point inside v3's broader frame. Lenders and risk teams are the first customers; v3's licensing rules and long-term vision still apply.
- **Timing:** build Phase 1 now, alongside the survey, without waiting for gate G1.
- **`sector_default_index`:** keep it in the design.
- **Team:** Isaac plus Claude build it; a data analyst is hired later.
- **Budget:** $50–300 a month.
- **Hosting:** research decided it (below).
- **Scope:** architecture for every phase, with Phase 1 in full detail.

Research notes (17 Dec 2026, six tracks, with sources) are in [Docs/Research/notes/](../Research/notes/). They cover credit-reporting law, geography codes, data-source terms, hosting and data location, disclosure control, and architecture and stack. None of it is legal advice.

---

## Progress tracker
_Last updated: 2026-12-17. Update this section, and the Status column in §7, in the same PR as the work it records._

**Status words:**
- `done`: the task's check has passed.
- `in review`: written, waiting for Isaac's approval.
- `check pending`: written, but its check hasn't been run yet.
- `in progress`
- `blocked`: says what it is waiting on.
- `not started`

**Where we are:** Phase 1, Week 0–1. The design documents are written but not yet approved. No code yet. The co-founder answered the six call questions on 2026-12-17 (D-35 to D-38): Phase 1 is now open to any analyst.

| Phase | Status | Exit gate |
|---|---|---|
| 1 Open preview | in progress: 1 of 33 tasks done (§7) | G2 not met |
| 2 Credibility and first supply | not started (designed) | G3 not met |
| 3 Paid tiers and KYB | not started (designed) | G4 not met |
| 4 Marketplace and expansion | not started (outline only) | — |

**Gate before any code (Week 1–2 cannot start until these are done):**
| Item | Owner | Status |
|---|---|---|
| Approve [decisions.md](decisions.md) and [risks.md](risks.md) (task 0.2) and review [architecture/](architecture/README.md) | Isaac | in review |
| Run the checks for tasks 0.3–0.6 | Claude | check pending |
| Settle who Phase 1 is for ([C1](open-questions.md)) | Co-founder | done: open to any analyst (D-35) |
| Update the design for open sign-up (D-35): [threat-model.md](threat-model.md), user volume in the [data-map.md](data-map.md) transfer register, capacity in [architecture/01](architecture/01-workload-and-capacity.md), and the private-preview wording in [06](architecture/06-reliability.md), [08](architecture/08-delivery.md) and [10](architecture/10-hosting-and-scaling.md) | Claude | in review: written 2026-12-17, waiting for Isaac |
| Read the co-founder's new strategy document into the plan ([Q5](open-questions.md)) | Co-founder, then Claude | open |
| Domain, repo visibility, payment card, security keys, Docker ([Q26–30](open-questions.md)) | Isaac | open |
| Find state- and LGA-level sources with usable licences: Gap 1 ([Q3](open-questions.md)) | Claude | done: [research](../Research/notes/subnational-sources.md); new task 2.8. Business activity by state is still missing (needs NBS/CBN, Q1). |
| Check the OCHA P-code format ([Q37](open-questions.md)) | Claude | done: `NGA.001.001`, with the old `NG001001` as an alias |
| Merge `docs/system-plan` into `main` | Isaac | not started |

**Gate before Phase 1 goes public:** terms of service, privacy policy and acceptable-use policy drafted and checked by a lawyer ([Q24](open-questions.md)); task 4.8. Status: not started.

**Waiting on the co-founder:** instant sign-up or a waitlist (C1), whether a supplier's own share may show (C2), whether provider data is meant to arrive in Phase 1 (C2), and whether business lookup is in scope (C5).

**Next up:** Isaac reviews the design updates and the new task 2.8; the co-founder replies to the follow-ups and sends permission requests to NBS and CBN (Q1), which are now the only way to get business activity by state. Claude runs the checks for tasks 0.3–0.6.

---

> **Detailed architecture:** [architecture/](architecture/README.md) (2026-12-17) expands §3 and §5. Where they differ, the architecture folder and [decisions.md](decisions.md) win.

## 1. What ABIN is, in one paragraph
ABIN is a standardized, queryable layer of data about Nigerian businesses, modelled on BigQuery for its distribution and on Enigma for its data model. It joins three layers:
1. **Entity**: who exists, from the CAC register.
2. **Macro overlays**: how each sector and state is doing, from the World Bank, CBN and NBS.
3. **Merchant activity benchmarks**: what is happening on the ground, from aggregated POS and transfer flows.

Lenders use it to check that an SME is real and to compare it with peers in the same LGA and sector. ABIN is not a lender, not a credit bureau and not a directory. The hard part, and the moat, is the canonical schema, entity resolution, and the source plus confidence attached to every number.

## 2. What the research changed
| Topic | Finding | Effect on the design |
|---|---|---|
| **Payment data location** | From **1 Jan 2027**, CBN requires payment transaction data of regulated institutions to be processed, stored and backed up in Nigeria, with no phase-in. It reaches third parties through the institution's contract. NITDA's 2026 cloud guideline puts this data at Level 3 (must stay in Nigeria). | Phase 1 holds public data only, so it can be hosted anywhere. **Any partner POS or transfer data must go to Nigerian hosting**, including its backups and logs. Only aggregated outputs may leave. Build so the system can be moved (containers, Postgres, S3-compatible storage, infrastructure as code). |
| **NDPA transfers abroad** | GAID 2025 allows transfer on adequacy, an NDPC-approved instrument, or a listed basis. There is no adequacy list and no approved standard clauses. Foreign cloud hosting is treated as a transfer. | Personal data (sole proprietors, directors) also goes to Nigerian hosting. Keep a transfer register from day one. |
| **Credit bureau law** | Credit Reporting Act 2017 s.2: a CBN licence is needed to run a bureau, meaning a database that reports on *identifiable* borrowers. Lenders may share data without consent only with licensed bureaus (s.9(2)(a)). Data received from a bureau may not be passed on (s.9). The licence is out of reach (reportedly about ₦500m capital). | **Default index design:** in Phase 1 it uses only public CBN and NBS figures, labelled experimental. Later, lenders send **only pre-aggregated cells**, never borrower IDs or BVNs. Each cell needs at least 3 lenders and at least 10 loans, and the contract says the lender contributes non-personal aggregates. A fallback is a licensed bureau computing the index itself. **A lawyer's written opinion is required before any lender data arrives.** |
| **Disclosure control** | Eurostat and the ABS use: minimum count about 10, at least 20 for quartiles, the p% dominance rule, and secondary suppression across hierarchies. With **2 suppliers**, each supplier can work out the other's figure by subtraction. Denning's tracker attack beats interactive SQL that only enforces a minimum count. | Change the playbook's thresholds. Require at least **3 suppliers**, at least 10 merchants (20 for p25/median/p75), a p% rule at p=15, and no supplier above 60% of a cell. Quantiles are averaged from the nearest 3–5 values and rounded. No min, max or p95 and above. Secondary suppression runs from LGA to state. The SQL console runs **only over published, already-suppressed tables**. |
| **Geography** | ISO 3166-2:NG covers states only. OCHA's COD-AB (from the Surveyor-General, CC BY 3.0 IGO, admin 0–3) is the best boundary and code base. GRID3 is CC BY-SA 4.0 and only "operational". INEC, NPC, CBN and NBS codes all differ, and no crosswalk exists. OSM is ODbL. | Use **OCHA P-codes as the key**, with ABIN's own readable codes and an alias table for each source's names and codes. The zone table is ABIN-owned. GRID3 is kept as a separate, unedited layer. Commercial clusters are an ABIN-owned table that records its sources. No OSM data in core tables. |
| **Data-source licences** | World Bank WDI is GREEN (CC BY 4.0). Enterprise Surveys microdata is RED. IMF is AMBER: attribution, and permission needed for commercial use. NBS and CBN are AMBER. NBS microdata is RED for commercial use. Comtrade is AMBER (licence page unreachable). CAC has no API or bulk licence. KYB vendors (Dojah, Korapay) offer CAC lookups per entity. OpenCorporates is share-alike. | Phase 1 ingests WB WDI (GREEN). IMF, NBS and CBN appear as linked or attributed context until written permission comes. CAC is checked per entity, **with consent, through a contracted KYB vendor** (Phase 3), never bulk. |
| **Stack** | DuckDB with Parquet fits the scale. dbt Core 1.x is stable, and it's the tool a future analyst will know (v2 is alpha). Splink 5 does entity resolution on DuckDB without labels. OWID's ETL pattern keeps dated raw snapshots and staged steps. DuckDB can be locked down but has no query timeout. Enigma links Legal Entity, Brand, Location and Person, and gives each match a 0–1 score. | Stack choices are in §5. Copy the OWID snapshot pattern and the Enigma 4-object model. The app enforces query timeouts. |

## 3. Full-scope architecture (holds Phases 1–4)

```
 Sources ──► 1 INGEST ──► 2 RAW SNAPSHOTS ──► 3 STANDARDIZE ──► 4 RESOLVE ──► 5 PUBLISH ──► 6 SERVE
 (WB, NBS,   adapters per   immutable, dated   dbt models to      entity graph   disclosure    API, workbench,
  CBN, CAC,  source; refuse Parquet + source   canonical schema;  (Splink, P3+)  control,      exports, client
  partners)  non-GREEN      manifest + hash    taxonomy + geo                   attribution   libraries
                                                crosswalks                       stamped
        └────────────── provenance + licence tag + confidence travel with every row ──────────────┘
```

**Zones, with data location attached:**
- **Public zone** (Phase 1+): public macro data and published aggregates. Any reputable region.
- **Restricted zone** (Phase 2+, **in Nigeria**): supplier submissions, lender aggregates, raw partner files. Only ingest and publish jobs can reach it. Analysts and the API never read it.
- **Personal zone** (Phase 3+, **in Nigeria**): entity records for sole proprietors and directors, consent records and KYB results. Reached only through consent-checked lookups, and every lookup is logged.
- **Control plane**: users, tenants, API keys (stored hashed), quotas, the audit log and the licensing log. Postgres.

**Main parts:**
1. **Source adapters** (Python): one module per source with a `fetch()` returning files plus a manifest (url, fetched_at, sha256, licence_id). They allowlist outbound URLs and follow no redirects.
2. **Licensing registry**: a `licences` table and `Docs/Design/licensing-log.md`. An adapter **refuses to run** unless its source has `status=GREEN`, or `PERMISSION_GRANTED` with a document reference.
3. **Transform layer**: dbt Core 1.x with dbt-duckdb, in three stages, `staging_*` (typed and renamed) → `int_*` (mapped to taxonomy and geography) → `pub_*` (published). Tests on every model: not null, accepted values, relationships, row counts, freshness.
4. **Reference data**: the sector taxonomy (12 sectors, 45 sub-sectors, ISIC Rev.4 crosswalk, MCC crosswalk later) and geography (zone → state (ISO) → LGA (OCHA P-code) → ward → cluster). Each has an alias table per source.
5. **Entity graph** (Phase 3): `legal_entity`, `brand` (trading name or merchant ID), `location`, `person` (restricted), and link tables carrying `match_probability`. Splink does the matching. Match confidence is stored separately from attribute confidence.
6. **Disclosure control**: a Python module run as a post-processing step before `pub_*`. It applies the count floor, the p% rule, supplier dominance and secondary suppression. The suppression pattern is frozen per period and the run is written to a `suppression_log`.
7. **Confidence scoring**: `confidence = f(source_authority_weight, recency_decay, cross_source_agreement)`. The parts are stored so the badge can explain itself. Weights start in a version-controlled YAML file.
8. **Serving**:
   - A read-only API (FastAPI), with every response carrying `attribution[]`, `licence[]`, `confidence` and `as_of`.
   - A web workbench.
   - CSV and Parquet export with escaping of spreadsheet formulas.
   - Python and R snippets.
   - Later, a small Python client package and a Google Sheets/Excel connector (Phase 3).
9. **Access control**: tenants (orgs), users and roles (`viewer`, `analyst`, `org_admin`, `abin_admin`), and API keys per tenant with scopes (`benchmarks:read`, `kyb:lookup`, ...). Quotas and rate limits apply per key and per tenant. Authorization is checked per record on every request (skill rule 2).
10. **Ops**: GitHub Actions CI, a secrets manager, backups with tested restores, structured logs and alerts (`rules/logging.md`), and an uptime check.

## 4. Canonical schema v0 (corrected from the playbook)
- **Money is `DECIMAL(18,2)` in NGN**, never FLOAT. IDs are UUIDv7 (`abin_entity_id`), with a human slug shown separately.
- `ref_sector` (code, parent, name, isic_codes[], mcc_codes[]).
- `ref_geo` (pcode, abin_geo_code e.g. `NG-FC-AMAC`, level, parent, iso_3166_2, name, valid_from/to).
- `ref_geo_alias` (source, source_code, source_name → pcode).
- `ref_source`, `ref_licence` (licence_tag, attribution_text, commercial_ok, share_alike, reviewed_by, reviewed_at, evidence_ref).
- `fact_macro_overlays` (geo, indicator_code, period, value, unit, source_id, licence_tag, attribution_text, confidence, as_of).
- `fact_sector_lga_benchmarks`. The playbook's fields, plus:
  - `merchant_count` replaces `active_merchant_count`;
  - `supplier_count` (≥3);
  - `suppressed BOOLEAN`, `suppression_reason`;
  - quantiles computed as the mean of the nearest values;
  - `sector_default_index` and `default_index_status` (`EXPERIMENTAL_PUBLIC` | `LENDER_AGG` | `LEGAL_UNCONFIRMED`).
  - The API hides `LEGAL_UNCONFIRMED`.
- `dim_entity_anchor` (Phase 3). The playbook's fields; `is_pii_restricted` is enforced by the access layer and by row-level filters, not just stored as a column.
- `dim_brand`, `dim_location`, `link_entity_brand` (Phase 3).
- Control plane (Postgres): `tenant`, `user`, `membership`, `api_key` (hash, scopes, quota), `usage_event`, `audit_log` (append-only), `consent_token` (Phase 3), `supplier_agreement`, `dsar_request`.

## 5. Stack and hosting decisions (recorded in `Docs/Design/decisions.md`)
| Concern | Choice | Why |
|---|---|---|
| Language | Python 3.12 | One language across ingest, dbt, disclosure control and API; the analyst hire knows it. |
| Warehouse | DuckDB file plus Parquet in S3-compatible storage | Free, fast at this scale, runs anywhere including in Nigeria later. |
| Transforms | dbt Core 1.x with dbt-duckdb | Stable, tests and lineage built in, standard for analysts. |
| Orchestration | Scheduled GitHub Actions or cron in Phase 1 → Dagster OSS when there are more than about 5 sources | Avoids running a scheduler too early. |
| Control plane database | Managed Postgres | Users, keys, audit log. |
| API | FastAPI with Pydantic | Typed, automatic OpenAPI docs for lenders. |
| Workbench UI | Server-rendered first (FastAPI with Jinja and htmx), plus a chart library | One codebase, no SPA build for a two-person team. Moves to a React SPA only if needed. |
| SQL console | DuckDB opened read-only on a **separate published-only database file**, locked down per DuckDB guidance (no extensions, no external access, memory and thread caps, `lock_configuration`), app-enforced timeout and row cap, in its own container | Can't reach raw, restricted or personal data. |
| Login | An established identity provider with MFA (choice recorded in the ADR, e.g. a managed OIDC provider's free tier) | Skill: don't write your own login. |
| Entity resolution | Splink 5 (Phase 3) | Runs on DuckDB, no labels needed. |
| Phase 1 hosting | A budget EU cloud: one VM or app platform plus managed Postgres plus object storage. **Estimate about $50–90 a month.** | Public data only, so no transfer issue. |
| Phase 2+ hosting | **A Nigerian provider (Lagos) for restricted and personal zones, with backups in a second Nigerian city (Abuja)**; the public zone may stay on the EU host | CBN payment-data localisation from 1 Jan 2027; NDPA transfers. Provider is chosen by quote in Phase 2. |
| Infrastructure as code | OpenTofu or Terraform for whichever cloud is chosen | Lets the system be moved in Phase 2. |

## 6. Phases: system scope by phase
| Phase | Product | System additions | Exit gate (v3, adjusted) |
|---|---|---|---|
| **1 Open preview** (now, about 14 weeks) | **Sector Risk Sandbox**: 36+FCT macro overlays and a Nigeria Business Environment Snapshot. Open to any analyst on a capped free tier (D-35); lenders join as design partners | Everything in §7 | G2: 2+ GREEN datasets live; signed-up users returning within 30 days; query logs show which fields matter; 3 lender LOIs (playbook) |
| **2 Credibility and first supply** | LGA×sector merchant benchmarks from **3+ suppliers**; "State of African Business Data" report | Nigerian hosting for the restricted zone; supplier submission portal or SFTP with schema validation; full disclosure control; supplier agreements; the lawyer's opinion on the default index; DPIA (data protection impact assessment); NDPC registration check | G3: at least one supplier piloting (need 3 for publication); 3 LOIs; report out |
| **3 Paid tiers and KYB** | Paid commercial tiers (D-37; the free tier starts in Phase 1); KYB lookup for one entity, if in scope (C5) | Metering and billing (through a payment provider, not card data); consent tokens; CAC lookups through a contracted KYB vendor; entity graph with Splink; personal zone; data-subject rights workflow (access, correction, erasure); Python client and Sheets connector | G4: first paid pilot; free-tier cost per user under the cap |
| **4 Marketplace and expansion** | Supplier listings with revenue share; government data; agriculture | Listing model (Analytics Hub pattern: subscriber views, no-export flags, usage by subscriber); revenue-share ledger (append-only, decimal); per-country settings (consent text, retention, location, breach clock) for the next country | Reviewed then |

## 7. Phase 1 build: tasks, each with its check
Each task is one or more small PRs. "Check" is what proves it is done (skill rule 5), and a task is `done` only once its check passes. Status words are defined in the [progress tracker](#progress-tracker). Weeks are estimates for Isaac plus Claude.

### Week 0–1: foundations (docs first, in `Docs/Design/`)
| # | Task | Check | Status |
|---|---|---|---|
| 0.1 | Move the research notes into `Docs/Research/notes/`. Add `AGENTS.md` and `CLAUDE.md` pointers (the repo's routing file). | The files exist and the links resolve. | done |
| 0.2 | `decisions.md`: ADRs for §5. `risks.md`: a register (risk, likelihood, impact, treatment, owner, review date) with §2's legal items, the founder's public-servant status, free-tier cost, and supplier count below 3. | Isaac reads and approves both PRs. | in review |
| 0.3 | `licensing-log.md`: one row per source from §2 with status. | Every source in the schema has a row; no source without one. | check pending |
| 0.4 | `data-map.md`: data classes (public, partner-aggregate, personal, control-plane) × lawful basis × zone × country × retention × owner. Also the transfer register. | Every table in §4 maps to exactly one class and zone. | check pending |
| 0.5 | `threat-model.md`: STRIDE over §3. Assets: API keys, published data, future restricted zone, SQL console. Includes the tracker attack. | Every data class has at least one threat and one control; accepted risks are written down. | check pending |
| 0.6 | `schema.md` (§4) and `disclosure-control.md` (rules and parameters; keep the parameters themselves out of public docs). | Reviewed against the disclosure research notes. | check pending |

### Week 1–2: repo and delivery
| # | Task | Check | Status |
|---|---|---|---|
| 1.1 | Monorepo layout: `ingest/`, `transform/` (dbt), `disclosure/`, `api/`, `web/`, `infra/`, `tests/`, `Docs/`. Python project with uv or pip-tools, lockfile, ruff, mypy, pytest. | `pytest` and the lint step run green in CI on an empty skeleton. | not started |
| 1.2 | CI per `rules/delivery.md`: tests, lint, dependency audit, secret scan, actions pinned to SHAs, branch protection on `main`, one human review. | A test PR with a planted fake secret fails CI. | not started |
| 1.3 | Secrets manager plus `.env.example`; no secrets in the repo. | Secret scan is clean, and the app fails closed when a secret is missing. | not started |

### Week 2–4: reference data and first ingest
| # | Task | Check | Status |
|---|---|---|---|
| 2.1 | Geography: ingest OCHA COD-AB Nigeria (admin 0–2; admin3 covers only 3 states), build `ref_geo` keyed on the current P-code format (`NGA.001.001`, checked 2026-12-17), the ABIN codes, the zone table and ISO state codes. | Exactly 37 state-level units and 774 LGAs; every LGA has one parent state; the test fails if the count changes. | not started |
| 2.2 | Geo alias tables: the old OCHA codes (`NG001001`, from COD-AB's `adm*_srcid`), the World Bank (national), CBN state names and NBS state names. | Every state name and code in each source resolves, including every old-format code in the rainfall and MPI files; unresolved ones fail the build. | not started |
| 2.3 | Sector taxonomy v0: 12 sectors and 45 sub-sectors with an ISIC Rev.4 crosswalk (MCC crosswalk stubbed for Phase 2). | Every sub-sector maps to at least one ISIC code; no ISIC code maps to two sub-sectors. | not started |
| 2.4 | Ingest framework: an adapter interface, raw snapshots (`raw/<source>/<date>/` with a manifest and sha256), and the licence gate. | **Test: an adapter for a source with no GREEN row raises and writes nothing** (seen failing first). | not started |
| 2.5 | World Bank WDI adapter (Indicators API): Nigeria business-environment, finance and macro indicators. | The snapshot is reproducible: a re-run for the same date gives the same hash or flags the change. | not started |
| 2.6 | dbt staging → int → `pub_macro_overlays`, with tests, attribution text from `ref_licence`. | `dbt build` passes; every `pub_` row has non-null attribution and licence. | not started |
| 2.7 | Confidence scoring v0 (authority × recency, plus agreement when there are 2+ sources) with stored components. | Unit tests on the formula; the score is between 0 and 1. | not started |
| 2.8 | State and LGA overlays (closes most of Gap 1; [research](../Research/notes/subnational-sources.md)): adapters for OPHI MPI (states), CHIRPS rainfall (states and LGAs), COD-PS population (states) and WorldPop v3.0 (LGAs). One adapter per PR, each with its licensing-log row. | Each lands in `pub_macro_overlays` with attribution; 37 states present for each state series; the WorldPop adapter refuses any version other than v3.0. | not started |

### Week 4–6: disclosure control and benchmark structure (ready for Phase 2)
| # | Task | Check | Status |
|---|---|---|---|
| 3.1 | `disclosure/` module: count floor, p% rule, supplier dominance, quantiles from the nearest-values mean, rounding, secondary suppression LGA→state, frozen pattern per period, `suppression_log`. | Property tests on synthetic data: no published cell breaks any rule, and no suppressed LGA cell can be recovered as state total minus the other LGAs. | not started |
| 3.2 | `fact_sector_lga_benchmarks` model filled with **synthetic** supplier data only (clearly labelled). The default index comes from public CBN/NBS figures only, if permission allows; otherwise it is `LEGAL_UNCONFIRMED` and hidden. | The API never returns `LEGAL_UNCONFIRMED`, and a test proves it. | not started |

### Week 5–9: access, API and workbench
| # | Task | Check | Status |
|---|---|---|---|
| 4.1 | Control plane in Postgres: tenant, user, membership, api_key (peppered HMAC-SHA-256 per D-25, prefix shown), usage_event, audit_log (append-only, with no UPDATE or DELETE grants). | Migration tests; the app's database role is checked to have no UPDATE or DELETE on `audit_log`. | not started |
| 4.2 | Login through the identity provider (OIDC code flow with PKCE, MFA required), sessions per `rules/app-design.md`. Self-service sign-up (D-35): verified email, bot check, sign-up rate limit per IP; each new user gets a `research` tenant (D-37). Instant or waitlist: C1 follow-up. | The ASVS L2 items for 6, 7 and 10 are ticked in the PR; tests confirm that an unverified email cannot create an API key and that a scripted sign-up without the bot check fails. | blocked: C1 follow-up |
| 4.3 | API v1: `/geo`, `/sectors`, `/overlays`, `/benchmarks`, `/sources`, with attribution in every response, pagination, rate limit and quota per key, and an audit entry on every call. | **Test: tenant A's key cannot list or use tenant B's keys or saved queries** (seen failing first); a 429 is returned at the quota. | not started |
| 4.4 | Workbench: a schema/geo tree with licence tags and as_of; KPI cards with a confidence and lineage badge; a citation footer on every view; CSV export (formula-escaped); Python and R snippets; API key page. | Manual walk-through with one design partner; the export test confirms `=cmd` cells are escaped. | not started |
| 4.5 | SQL console in its own container: read-only on `published.duckdb`, lockdown settings, 10 s timeout, 10k row cap, queries logged. | **Test: queries against `raw`, `read_csv('/etc/passwd')` and `INSTALL httpfs` all fail**; a long query is stopped at the timeout. | not started |
| 4.6 | Security headers, CSRF, CORS allowlist, no-store on private responses (`rules/web-api.md`). | A header scan in CI. | not started |
| 4.7 | Free tier (D-35, R-09): default quotas for each new account (API calls, SQL console queries, export rows), a total daily cap across all free accounts, and the cost alarm. A tenant's use type (`research` or `commercial`) decides which datasets it can reach (D-37). | A new account gets a 429 at its quota; once the daily cap is reached, free accounts are refused but paid and design-partner tenants are not; a `research`-only dataset is refused to a `commercial` tenant. | not started |
| 4.8 | Terms of service, privacy policy and acceptable-use policy (no scraping, no attempts to re-identify anyone) shown at sign-up. The version each user accepted is stored. The text comes from the co-founder and a lawyer (Q24). | Sign-up cannot finish without accepting the current version; a new version prompts existing users to accept it again. | blocked: Q24 |

### Week 8–12: deploy and run
| # | Task | Check | Status |
|---|---|---|---|
| 5.1 | Infrastructure as code for Phase 1 hosting (EU budget cloud), TLS, firewall, SSH by key only or no public SSH. | `tofu plan` is clean from a fresh checkout; an outside port scan shows only 443. | not started |
| 5.2 | Staging and production environments; deploy only from a merged PR. | One change traced from commit to production. | not started |
| 5.3 | Backups of Postgres, raw snapshots and published files. | **A restore into a fresh environment works** and is timed (skill rule 6). | not started |
| 5.4 | Logging and alerts: failed logins, denied access, quota spikes, ingest failures, the cost alarm at budget. | Each alert is fired once on purpose. | not started |
| 5.5 | Weekly scheduled ingest refresh plus a freshness alert. | Missing one refresh triggers the alert. | not started |
| 5.6 | Onboard 3–5 design-partner lenders; capture query logs for G2. | Usage dashboard from `usage_event`. | not started |

### In parallel, not code (owner Isaac or a co-founder)
| Item | Tracked in | Status |
|---|---|---|
| Written permission requests to NBS, CBN, CAC, IMF (copyright@imf.org) and UN Comtrade. | [Q1](open-questions.md) | not started |
| A lawyer's opinion on: the Credit Reporting Act and the default index; whether ABIN is an NDPC "major importance" controller; DPCO engagement; the founder's public-servant rules. | [Q22](open-questions.md), [legal brief](../Legal/legal-open-items.md) | not started |
| Quotes from 2–3 Nigerian hosting providers for Phase 2. | — | not started |
| Supplier talks: the 3-supplier floor means Layer 3 benchmarks need three processors before anything is published. | [Q15](open-questions.md) | unknown: ask the co-founder |

## 8. Verification (end of Phase 1)
- `pytest` and `dbt build` pass in CI. The four security tests marked in bold above were each seen to fail before their fix.
- A full rebuild from raw snapshots gives the same `pub_*` hashes.
- Restore drill done and timed.
- An outside port scan and a header scan are clean.
- A design partner signs in with MFA, explores the overlays, exports a CSV with attribution, and calls the API with their key. A second tenant cannot see their keys.
- A stranger signs up, accepts the terms, gets free-tier quotas, and is stopped at them.
- Licensing log: every live dataset is GREEN or has permission on file.
- **Not verified by this plan:** legal points (credit reporting, NDPC registration, IMF and Comtrade commercial terms, the CAC partner programme), Nigerian hosting prices, and the latest GRID3 ward licence. (The OCHA P-code format was checked on 2026-12-17.) All are tracked in `risks.md`.
