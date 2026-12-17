# 4. Data platform: from a source to a published release

This is ABIN's core: the canonical schema and the standardization are the product's moat. The design follows Our World in Data's ETL pattern (immutable dated snapshots → staged steps → published tables) and Enigma's entity model. See [../Research/notes/architecture-stack.md](../../Research/notes/architecture-stack.md).

## 4.1 The pipeline
```
 fetch ──▶ snapshot ──▶ validate ──▶ transform (dbt) ──▶ protect ──▶ score ──▶ release checks ──▶ [approve] ──▶ publish
 adapter   immutable    contracts    staging→int→pub     disclosure   confidence  tests, diffs,      person for    upload, sign,
 +licence  raw files    on raw       taxonomy, geo        control      parts       anomaly gates      new sources   swap pointer
  gate     +manifest                 crosswalks          (Phase 2+)                                   or anomalies
```
Each arrow is a checkpoint. **A failure stops the run and leaves the current release untouched**: users keep the last good data, and an alert fires.

## 4.2 Stage by stage
**1. Fetch (source adapter)**
- One Python module per source, implementing `SourceAdapter.fetch(run_ctx) -> list[RawFile]` (see [11](11-code-structure.md)).
- **Licence gate first.** The adapter declares its `source_id`. The framework looks up `ref_licence.status` and **refuses to run** unless it is `GREEN` or `PERMISSION_GRANTED` with an `evidence_ref`. This check lives in the framework, not in each adapter, so it can't be forgotten.
- Outbound rules: allowlisted hosts only, no redirects, a 60 s timeout per request, at most 3 retries with jitter, a maximum download size, and a content-type check. The adapter respects the source's rate limits (for example Comtrade's 500 calls a day).
- It never scrapes. It uses only documented APIs and downloads.

**2. Snapshot (raw, immutable)**
- Files go to object storage at `raw/<source_id>/<YYYY-MM-DD>/<sha256>/…`, next to a `manifest.json` holding the URL, fetch time, sha256, byte count, licence tag, adapter version and git commit.
- The `raw/` bucket has **versioning plus object lock (retention mode)**, so nothing, including us or a stolen worker credential, can rewrite history within the retention period.
- If the content hash equals the previous snapshot, the run records "no change" and stops early, which keeps the work cheap.

**3. Validate (data contracts on raw)**
- For each source: expected columns, types, value ranges and row counts within ±X% of the last snapshot. The contract lives in YAML next to the adapter and is checked with dbt source tests or pandera.
- On failure, the snapshot is kept but marked `quarantined`, the run stops, and an alert fires. Sources change formats without warning, and this is how we find out.

**4. Transform (dbt Core + DuckDB, on the worker)**
- `staging_<source>__<table>`: rename, cast, keep source codes. One model per raw table.
- `int_*`: map to `ref_geo` (through `ref_geo_alias`) and `ref_sector`, convert units, align periods. **An unmapped code fails the build** (dbt `relationships` test).
- `pub_*`: the published shape from [../schema.md](../schema.md). These are the **only** models copied into a release.
- dbt **model contracts** (enforced column names and types) on every `pub_*` model. Changing a published column is a breaking change, which means API v2.
- The build runs in a scratch DuckDB file on the worker, never against a live release.

**5. Protect (disclosure control, from Phase 2)**
- Runs on aggregates **inside the restricted zone (Nigeria)** before anything leaves it (§4.5). It applies [../disclosure-control.md](../disclosure-control.md) and writes `suppression_log`.

**6. Score (confidence)**
- `confidence = authority × recency × agreement`, each part between 0 and 1. All three parts are stored (`conf_authority`, `conf_recency`, `conf_agreement`), so the workbench badge can explain the score.
  - **Authority:** taken from `ref_source.authority_weight`, a reviewed YAML file. Example: World Bank 0.9, synthetic 0.
  - **Recency:** `exp(-age_days / half_life_days)`. The half-life depends on the indicator's cadence: 365 days for annual series, 90 for quarterly.
  - **Agreement:** 1.0 when only one source exists. With several sources, it falls as their values diverge (based on the coefficient of variation).
- This is a first version. Revise it once real disagreement is observed. Record changes in [../decisions.md](../decisions.md).

**7. Release checks (automatic gates)**

| Check | Fails when |
|---|---|
| dbt tests | Any test fails |
| Attribution | Any `pub_*` row has a null `attribution_text` or `licence_tag` |
| Licence | Any row's licence status is not GREEN or PERMISSION_GRANTED |
| Legal hold | Any row has `default_index_status = 'LEGAL_UNCONFIRMED'` with a non-null value |
| PII scan | A `pub_*` column name or value pattern looks like personal data (phone numbers, emails, BVN-like 11-digit values) |
| Disclosure (Phase 2) | Any published cell breaks a rule (the check is re-run here on the aggregate counts) |
| Diff vs current release | Row count changes > 10%, or any indicator moves > 3 standard deviations from its own history, **unless** a person approves |

**8. Approve (a person, only when needed)**
- Needed for a new source's first release, for any anomaly gate, and for any change to disclosure parameters.
- The approver opens an auto-generated diff report (counts, changed indicators, new or removed codes). Approval is recorded with name and time in `audit_log`.

**9. Publish**
- Upload `releases/<release_id>/` containing `published.duckdb`, one Parquet file per `pub_*` table, and `manifest.json` with every file's sha256, input snapshot IDs, git commit, dbt version, parameter hashes and a summary.
- **Sign the manifest.** An Ed25519 key used only by the worker produces `manifest.sig`, and `web` verifies it with the public key. A stolen *read* credential therefore can't plant a fake release.
- Finally, update `releases/current.json`. That one small write is the "switch". Web instances pick it up within about 60 s (see [03 §3.8](03-application.md)).
- **Release ID** format is `YYYY-MM-DD.N`. Releases are never edited. A fix is a new release.

## 4.3 Object storage layout and who can do what
| Prefix | Contents | worker | web | backup job | people |
|---|---|---|---|---|---|
| `raw/` | Snapshots (object-locked) | write, read | none | read | read (ZTNA, admin) |
| `releases/` | Published releases and pointer | write, read | **read only** | read | read |
| `exports/` | Customer export files, auto-deleted after 7 days | write | read (presign) | none | none |
| `incoming-aggregates/` (Phase 2) | Aggregate releases pushed from Nigeria | read | none | read | none |

Each role has its own access key with a policy limited to its prefixes. A separate key used only by the Nigerian site can **write** to `incoming-aggregates/` and do nothing else: it can't read or delete.

## 4.4 Reproducibility and lineage
- **Rebuildable:** any release can be rebuilt from its manifest (snapshot IDs, git commit, pinned dbt and package versions).
- **What we compare:** byte-identical files aren't guaranteed (Parquet writers may differ), so a rebuild is checked against a **content hash**: a sorted-row hash per table, stored in the manifest. This is the "rebuild gives the same hashes" check in the plan.
- **Lineage per value:** every `pub_*` row keeps `source_id` and `snapshot_id`. The API's `meta` and the workbench's lineage badge show the chain: source → snapshot → transform version → release.
- **Lineage per model:** `dbt docs` generates model-level lineage on every build, and it's published internally.

## 4.5 Phase 2: the restricted zone in Nigeria
```
 Supplier ──HTTPS+mTLS──▶ upload service (Lagos) ──▶ restricted object store (Lagos; backups → Abuja)
                                                       │
                               validate data contract ◀┘  (quarantine + report back to supplier on failure)
                                        │
                          aggregate per LGA × sector × period, per supplier
                                        │
                          disclosure control (merchant + supplier rules, secondary suppression)
                                        │
                          signed aggregate release ──(write-only key)──▶ public `incoming-aggregates/`
```
- **The restricted zone's own hosts** sit with a Nigerian provider. They run an upload service, a worker, object storage (the provider's S3-compatible service, or MinIO run by us), and Postgres for supplier agreements and submission metadata. They share **no credentials** with the public zone.
- **Uploads:**
  - each supplier gets its own client certificate (mTLS) plus a short-lived signed upload URL;
  - Parquet or CSV against a published **supplier data contract** (columns, types, merchant pseudonym, MCC, LGA, period, amounts in kobo as integers);
  - a maximum file size, virus scan, and generated storage names (ASVS ch. 5).
- **Merchant identifiers** arrive already pseudonymized by the supplier with a salted hash. ABIN never receives names, phone numbers, BVNs or account numbers in Phase 2.
- **Only aggregates leave Nigeria.** The public worker **re-checks** every incoming cell's `merchant_count` and `supplier_count` against the thresholds before including it. Defence in depth: if the Nigerian side has a bug, the public side still refuses.
- **Data residency proof:** OpenTofu pins the region, the backup destination is a second Nigerian city, and logs from the restricted zone stay in Nigeria too. A log line containing a merchant pseudonym is still partner data.

## 4.6 Phase 3: entity graph in the personal zone (Nigeria)
- `dim_entity_anchor`, `dim_brand`, `dim_location`, `dim_person` and link tables live in a Postgres instance in the Nigerian site, encrypted at rest. Field-level encryption covers director and owner names and identifiers, with the key held in the secrets manager.
- **Entity resolution with Splink** (blocking on normalized name plus LGA, then probabilistic matching). The results go into link tables with `match_probability`, kept separate from attribute `confidence`.
- **Access:** only through `GET /v1/entities/{id}` on the Nigerian API host, which needs scope `kyb:lookup` plus a valid **consent token** (who consented, for which purpose, which requester, and when it expires). Every lookup is audited, and results are cached per consent token only.
- CAC data comes **only one entity at a time through a contracted KYB vendor** (D-17), triggered by a consented lookup.

## 4.7 Orchestration growth path
- **Stage A:** periodic jobs in the `worker` queue (§3.7), each source's schedule in config, a dead-man's-switch ping per job.
- **Move to Dagster OSS** (self-hosted, or Dagster+ Solo if affordable) when any of these is true: more than about 5 sources; dependencies across sources; the analyst needs a UI to rerun or backfill; partitions such as "rebuild 2024Q1 only". Dagster's asset model maps cleanly onto snapshots, dbt models and releases.
