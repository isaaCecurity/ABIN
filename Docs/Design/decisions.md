# Decision log

One entry per decision. Never rewrite an accepted entry. If a decision changes, add a new entry that supersedes the old one.
Status is one of `proposed`, `accepted` or `superseded by D-nn`. Sources are listed in [system-plan.md](system-plan.md) and [../Research/notes/](../Research/notes/).

| ID | Date | Decision | Why | Status |
|---|---|---|---|---|
| D-01 | 2026-12-17 | The first customers are lenders and risk teams (SME sector and LGA benchmarks), working within Business Plan v3's licensing rules and long-term frame. | Public data alone has weak willingness to pay. Lenders feel the default and fraud pain. | accepted (Isaac) |
| D-02 | 2026-12-17 | Phase 1 build starts now and runs alongside the survey, without waiting for gate G1. | Isaac's call. | accepted (Isaac) |
| D-03 | 2026-12-17 | `sector_default_index` stays in the schema. Until a lawyer clears it, it is filled only from public CBN/NBS figures (`EXPERIMENTAL_PUBLIC`) or held as `LEGAL_UNCONFIRMED` and never served. | Credit Reporting Act 2017 risk (see R-01). | accepted (Isaac) |
| D-04 | 2026-12-17 | We build with Python 3.12 throughout. | One language for ingest, transforms, disclosure control and the API. A future data analyst will know it. | proposed |
| D-05 | 2026-12-17 | The warehouse is DuckDB with Parquet snapshots in S3-compatible storage. | Free, fast at this scale, and portable to Nigerian hosting. | proposed |
| D-06 | 2026-12-17 | Transforms use dbt Core 1.x with dbt-duckdb, in three layers: `staging_*` → `int_*` → `pub_*`. | Stable, with tests and lineage. dbt Core v2 is still alpha. | proposed |
| D-07 | 2026-12-17 | Phase 1 orchestration is scheduled GitHub Actions or cron. Move to Dagster OSS once there are more than about 5 sources. | Avoids running a scheduler too early. | proposed |
| D-08 | 2026-12-17 | The control plane (users, tenants, API keys, usage, audit) runs on managed Postgres. | Transactions and roles; the audit log is append-only by grants. | proposed |
| D-09 | 2026-12-17 | The API is FastAPI with Pydantic. The workbench is server-rendered (Jinja and htmx) and moves to a SPA only if needed. | One codebase for a two-person team, with automatic OpenAPI docs for lenders. | proposed |
| D-10 | 2026-12-17 | The SQL console runs only against a separate read-only `published.duckdb` in its own container. It is locked down: extensions off, no external access, thread and memory caps, `lock_configuration`. The app enforces a timeout and a row cap. | Users must not reach raw, restricted or personal data. Defends against tracker attacks. | proposed |
| D-11 | 2026-12-17 | Login goes through an established OIDC identity provider with MFA (code flow with PKCE). Vendor not chosen yet. | The engineering rules say not to write our own login. | proposed (vendor open) |
| D-12 | 2026-12-17 | Phase 1 hosting is a budget EU cloud: one VM or app platform, managed Postgres and object storage. Estimated $50–90 a month. Provider not chosen yet. | Phase 1 holds public data only, so nothing is transferred out of Nigeria. | proposed (provider open) |
| D-13 | 2026-12-17 | From Phase 2, the restricted zone (partner and lender data) and the personal zone are hosted in Nigeria (Lagos), with backups in another Nigerian city. | The CBN payment-data localisation rule applies from 1 Jan 2027, and NDPA ss.41–43 govern transfers abroad. | accepted in principle; provider chosen by quote |
| D-14 | 2026-12-17 | Infrastructure is defined as code (OpenTofu) from day one. | Lets the system move to Nigerian hosting in Phase 2. | proposed |
| D-15 | 2026-12-17 | Geography is keyed on OCHA COD-AB P-codes. Each source gets its own alias table. ABIN owns the zone and cluster tables. GRID3 is kept unedited, and OSM data stays out of core tables. | No official crosswalk between sources exists, and of the boundary sets, only the COD-AB licence (CC BY 3.0 IGO) is not share-alike. | proposed |
| D-16 | 2026-12-17 | Disclosure thresholds are stricter than the playbook's. Details are in [disclosure-control.md](disclosure-control.md). | With 2 suppliers, either can recover the other's data by subtraction. | proposed |
| D-17 | 2026-12-17 | CAC data comes in only one entity at a time, with consent, through a contracted KYB vendor (Phase 3). No bulk access and no scraping. | CAC offers no bulk licence. | proposed |
| D-18 | 2026-12-17 | Money is `DECIMAL(18,2)` in NGN and never FLOAT. IDs are UUIDv7. | Engineering rules; the playbook's example ID was not a UUID. | proposed |
| D-19 | 2026-12-17 | Entity resolution uses Splink (Phase 3), modelled on Enigma: Legal Entity, Brand, Location and Person. Match confidence is kept separate from attribute confidence. | Works on DuckDB and needs no labelled data. | proposed |
