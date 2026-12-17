# Reference architectures and small-scale open-source stack for ABIN


## 1. Enigma Technologies: entity model, resolution, confidence, provenance, card revenue, API surfaces, pricing

### Takeaway
Enigma uses a four-entity graph: Legal Entity, Brand, Operating Location and Person, joined by typed relationships. Brand, location and person IDs stay stable across releases; legal entity IDs do not. Matching returns a 0-1 confidence internally, with a caller-set threshold and "no match rather than a weak one." Card revenue is a panel-based estimate given as raw and projected values over 1, 3 and 12 month periods. The docs do not explain how the projection is made. Pricing is not public in the docs.

### Cited Findings
- The four core entities are Legal Entity (registrations, TIN, filings, verification tier, watchlist hits; it is the root node), Brand (the customer-facing name, owned by a legal entity, carries industries and card activity), Operating Location (where the business trades, open or closed) and Person. — [Enigma docs home](https://documentation.enigma.com/)
- A Brand is how a business presents itself to customers; a Legal Entity is how governments recognize it. The relationships are Brand-to-Location, Brand-to-Legal Entity and Location-to-Legal Entity. A legal entity can operate, own or license a brand; a franchisee licenses the brand and runs its own locations. — [Enigma data model](https://documentation.enigma.com/getting_started/data_model); [Entity Relationships](https://documentation.enigma.com/reference/data/relationships/)
- Brand, operating location and person IDs persist across data releases; legal entity and registered entity IDs can change. "graph-model-1" is the newer entity resolution framework; v1 is closed to new users. — [Enigma data model](https://documentation.enigma.com/getting_started/data_model) (from a search summary; not fetched directly)
- How matching works: the input is normalized (casing, spacing, parsed addresses). One search runs for each combination of name and address, with website and person added to every search. Each candidate gets a 0-1 match confidence. `match_threshold` (0-1) drops candidates below it; if it is omitted, an undocumented default applies, so set it explicitly. `top_n` defaults to 1. Scores are not returned on the entities themselves; only watchlist hits expose `match_confidence`. The returned brand and registered entity may not be linked, so check `brands[0].registered_entity_ids`. Legal name and brand name should be sent as separate `names` entries. — [KYB matching](https://documentation.enigma.com/reference/kyb-api/response/matching/)
- Provenance: results carry the evidence and the task that produced them. KYB task results have a `sources` array and a human-readable `reason`. — [Enigma docs home](https://documentation.enigma.com/); [KYB matching](https://documentation.enigma.com/reference/kyb-api/response/matching/)
- Card transactions come from "a panel of around a third of all U.S. credit and debit card transactions." Metrics are average transaction size, transaction presence, refunds, transaction count, card revenue, average daily unique customers, YoY growth and period-over-period growth. Periods are `1m`, `3m` and `12m`. Fields are `rawQuantity`, `projectedQuantity`, `periodStartDate`/`periodEndDate` and `firstObservedDate`/`lastObservedDate`. — [Card transactions (Operating Location)](https://documentation.enigma.com/reference/data/entities/operating-location/card-transactions)
- Revenue is attributed to the place where the card was swiped. Card revenue exists at both brand and location level. Enigma reports that estimates fall within ±30% of actual for 67% of brands. — [Enigma docs, via search summary](https://documentation.enigma.com/reference/data/entities/operating-location/brand---card-transactions)
- The KYB API is one call returning identity, watchlist/PEP/adverse media, verification tier (beta) and operating status (typically a 90-day freshness SLA). It is sold in packages plus add-ons, is US-only, and lives at `/v2/kyb/`. The GraphQL API traverses businesses, brands, locations and people and supports bulk resolution of the customer's own records. Console offers search, profile, relationships and list-building. — [Enigma docs home](https://documentation.enigma.com/); [KYB docs](https://documentation.enigma.com/kyb)
- Pricing: a third-party directory says self-serve credits cost $0.01 each. An AWS Marketplace listing for Business Identity Graph prices a usage unit at $10.00. Neither gives a per-KYB rate. — [APIs.io](https://apis.io/providers/enigma/); [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-si2gqckft5umi)

### Inferences
- ABIN can copy this shape directly: `legal_entity` (CAC RC/BN number as registry key), `brand` (trading name), `location`, `person`, plus typed edges (owns, operates, licenses). Give brand and location stable IDs owned by ABIN, and treat registry entity IDs as external keys that can change.
- Copy the `match_threshold` / `top_n` / "no match rather than weak match" contract, and return the confidence score to callers (Enigma does not), since trust is ABIN's selling point.
- Each POS or fintech aggregate should carry `raw` and `projected` values, the period window and first/last observed dates, as Enigma does, plus a published accuracy statement in the style of "±30% for 67%".

### Gaps
- How Enigma derives `projectedQuantity`, and how the panel is weighted, is not documented publicly.
- No published per-call KYB price or console subscription price was found.
- The internals of entity resolution (features, model type) are not documented.

## 2. BigQuery Analytics Hub (BigQuery sharing) and what a small team could replicate

### Takeaway
Analytics Hub runs on a publisher/exchange/listing/subscriber model. Subscribers get zero-copy linked datasets, pay for their own queries, and can be blocked from egress. Publishers get usage metrics by subscriber. A small team can mimic this with per-tenant read-only views, API keys and per-query logging, without running BigQuery.

### Cited Findings
- An exchange is a container of listings and is private by default. A listing references a shared resource. Subscribing creates a linked dataset in the subscriber's project "without replicating data"; subscribers can query but not modify it. — [BigQuery sharing intro](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- Egress controls: when restrictions apply, "Copy, clone, export, and snapshot APIs are unavailable" and CREATE TABLE AS SELECT / destination tables are blocked. — [same](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- Publishers see usage metrics: jobs, consumption by subscriber project/org, rows and bytes processed. — [same](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- Commercial listings can be sold via Cloud Marketplace. Exchanges and listings have no extra cost; publishers pay storage and subscribers pay query compute. Data clean rooms do not support multi-region listings. — [same](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)

### Inferences
- Replicate it like this: a "listing" is a versioned set of curated views/Parquet files; "subscription" is an API key or tenant role granted SELECT on those views only; "egress control" means row caps on API/console results and export only on paid tiers; "usage metrics" is a query log table (tenant, view, rows, bytes, ms).
- A BigQuery/Marketplace listing could be a later distribution channel (Phase 3+) for international buyers, since the subscriber pays compute.

### Gaps
- Clean room mechanics (aggregation thresholds, analysis rules) and pricing were not researched in depth. Check the BigQuery data clean rooms docs if ABIN wants privacy-preserving joins with partners.
- Google Public Datasets programme terms were not covered.

## 3. Open-source stack: fit and operational burden

### Takeaway
A minimal stack that is viable in December 2026: DuckDB (file-based, run in the pipeline and API) or MotherDuck Lite/Business for hosted sharing; SQLMesh (Linux Foundation, open source) or dbt Core (Apache 2.0; v2 is alpha) for transforms; Dagster OSS or Dagster+ Solo for orchestration; Splink 5 on DuckDB for entity resolution.

### Cited Findings
- MotherDuck: Lite starts at $0 (3 users, 10 GB storage, 10 hrs Pulse compute/month). Business is $250/org/month plus usage. Storage is $0.04/GB-month, Pulse compute $0.60/CU-hour, and Standard instances $2.40/hour. — [MotherDuck pricing](https://motherduck.com/product/pricing/)
- dbt Core v2.0 entered alpha on 2026-06-01, built on the Rust/Fusion foundations and licensed Apache 2.0. Python dbt Core stays available ("You don't have to move to v2.x today, tomorrow, or ever"). Some Fusion features need a login or paid account. — [dbt Core v2 is here](https://docs.getdbt.com/blog/dbt-core-v2-is-here)
- Fivetran and dbt Labs merged (closed 2026-06-01, per one source). Fivetran donated SQLMesh to the Linux Foundation in March 2026, and SQLMesh/SQLGlot remain open source. — [Linux Foundation press](https://www.linuxfoundation.org/press/linux-foundation-welcomes-sqlmesh-project); [The New Stack](https://thenewstack.io/fivetran-donates-sqlmesh-lf/); [datadriven.io](https://datadriven.io/blog/fivetran-and-dbt-labs-merge-what-data-engineers-should-know)
- Dagster+ Solo has been $10/month plus $0.040/credit since 2026-05-01, and Starter $100/month plus $0.035/credit. Serverless compute is $0.010/min; Hybrid has no compute charge. — [Dagster support article](https://support.dagster.io/articles/3171123463-dagster-solo-and-starter-pricing-updates-may-2026)
- With Dagster OSS, you own the infrastructure, scaling, monitoring and security. One secondary source says audit logs are not in OSS. — [Orchestra comparison](https://www.getorchestra.io/knowledge-hub/comparisons/dagster-open-source)
- Splink: Fellegi-Sunter probabilistic linkage with term-frequency adjustments and unsupervised training (no labels needed). Backends are DuckDB, Spark, PostgreSQL and SQLite. It claims about 1M records in about 1 minute on a laptop, and 100M+ on Spark. It outputs pairwise match probabilities and clusters them into an entity ID. Splink 5 is current. — [Splink docs](https://moj-analytical-services.github.io/splink/index.html)
- OWID ETL (a public example of provenance): it has immutable snapshot steps (`snapshot://<namespace>/<version>/<file>`, original format, managed with DVC). Dataset steps follow `data://<channel>/<namespace>/<version>/<name>`, where channel = curation stage (meadow, garden), and grapher steps use long format `(entity, year, variable, value)`. Versions are calendar dates. — [OWID ETL phases](https://docs.owid.io/projects/etl/architecture/design/phases/); [owid/etl repo](https://github.com/owid/etl)

### Inferences
- **Recommended Phase 1 choice (cheapest, lowest ops):**
  - DuckDB file(s) plus Parquet in object storage.
  - SQLMesh or dbt Core 1.x with dbt tests (avoid v2 alpha in production).
  - Dagster OSS on one small VM, or Dagster+ Solo at about $10 plus credits.
  - Splink on DuckDB.
  - Postgres only for app state (keys, tenants, usage).
- SQLMesh has built-in column-level lineage, virtual environments and audits. dbt has the larger ecosystem and is more familiar to a hire. For a future data analyst, dbt is the more hireable skill.
- Copy OWID's snapshot → staging → curated → published layering with date versions as ABIN's provenance backbone (raw/bronze, standardized/silver, canonical/gold, published views).
- MotherDuck Lite fits the budget for sharing or a hosted SQL console, but its data residency is US/EU. Check this against NDPA cross-border transfer rules before putting partner merchant data there.

### Gaps
- Great Expectations, Soda, Zingg, dedupe, Prefect, OpenLineage, DataHub and OpenMetadata were not researched in this pass (tool budget). Prior knowledge suggests DataHub and OpenMetadata are heavy to run (multiple services) and too much for a two-person team; dbt docs or SQLMesh lineage is likely enough at first. This is unverified here.
- DuckDB adapter support for dbt Core v2 is not confirmed in the source.
- The exact Splink license was not confirmed on the page (believed MIT; unverified).

## 4. Serving patterns: read-only API, metering, safe SQL console, clients, spreadsheets

### Takeaway
DuckDB's own security guidance gives a concrete lockdown sequence for untrusted SQL. It warns that this is defense in depth: real isolation needs a container or VM, and timeouts must be enforced in the application. Sources were not gathered for metering, client libraries or spreadsheet connectors.

### Cited Findings
- DuckDB lockdown for untrusted SQL:
  - Load the needed extensions first.
  - Set `autoload_known_extensions=false`, `autoinstall_known_extensions=false` and `allow_community_extensions=false`.
  - Use `allowed_directories` / `allowed_paths` as an allow-list (note: allowed locations stay writable).
  - Set `enable_external_access=false` (blocks file ATTACH, COPY, read_csv/read_parquet), and optionally `disabled_filesystems='LocalFileSystem'`.
  - Keep `allow_unredacted_secrets` off and set `allow_persistent_secrets=false`.
  - Cap `threads`, `memory_limit` and `max_temp_directory_size`.
  - Apply `lock_configuration=true` last.
  - Run as non-root; the CLI has `-safe` mode.
  - DuckDB has no documented query timeout setting, so implement "strict query timeouts at the application level."
  - These settings do not replace sandboxing (containers, VMs, duckdb-wasm).
  - [DuckDB 2.0 securing overview](https://duckdb.org/docs/2.0/operations_manual/securing_duckdb/overview.html)

### Inferences
- Workbench pattern: one locked-down DuckDB connection per request, inside a sandboxed worker container, attached read-only to a "published" database that holds only curated views. Run it with an app-level timeout (cancel the query via `interrupt()` from a watchdog thread), a row cap on results, and a query log row per execution for metering and audit.
- API: FastAPI, read-only, over the same published DuckDB/Parquet (or Postgres for low-latency entity lookups). API keys are stored hashed in Postgres, with per-key quotas enforced via a counter table or Redis, and usage logged to the same metering table that billing reads.
- Clients: a thin Python package (requests plus pandas/polars) and an R package wrapping the REST API. Exports as CSV/Parquet/XLSX. Google Sheets/Excel: start with CSV-URL import or Excel Power Query against an authenticated REST endpoint before building add-ins.

### Gaps
- No sources gathered on API metering products (e.g., open-source gateways), Power Query/Sheets connector patterns, or R/Python client conventions. These need a follow-up if the plan relies on specific tools.

## 5. Confidence/trust scoring for multi-source aggregated data

### Takeaway
The research field is "truth discovery" / "data fusion": estimate source reliability and true values jointly, and weight agreement by source trust instead of simple voting. Recency weighting has its own line of research on evolving values.

### Cited Findings
- Truth discovery resolves conflicts by estimating source reliability. Sources that provide true information more often get higher reliability, and truth and reliability are estimated iteratively. Most methods are weighted voting. — [Li et al., A Survey on Truth Discovery](https://arxiv.org/abs/1505.02463)
- SLiMFast frames fusion as statistical learning and estimates the probability that each source observation is correct. Most fusion approaches assume no ground truth, so they rely on EM. — [SLiMFast](https://arxiv.org/pdf/1512.06474)
- Some attributes have a single true value and others several (e.g., industry codes); fusion should treat them differently. — [Single and multi-truth fusion with LLMs](https://arxiv.org/pdf/2606.28062)
- Data fusion overview: [Dong & Srivastava, Data Fusion: Resolving Conflicts from Multiple Sources](https://arxiv.org/pdf/1503.00310)

### Inferences
- A practical v1 score per canonical attribute value: `confidence = f(source_authority_prior, recency_decay(age, attribute_half_life), agreement = weighted share of independent sources concurring, match_confidence of the entity link)`. Store each component, not just the total, so the score can be explained to customers and regulators.
- Start with hand-set authority priors (e.g., CAC registry > NBS > partner aggregate > web). Move to EM-estimated source reliability once enough overlapping observations exist.
- Keep entity-resolution confidence (Splink match probability) separate from attribute-value confidence, and multiply or combine them only at the serving layer.

### Gaps
- No industry write-up was found on how commercial data vendors (Enigma, D&B) compute published confidence scores; their method is proprietary.
- Recency-aware truth discovery methods were not fetched.
