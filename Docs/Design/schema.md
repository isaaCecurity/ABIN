# Canonical schema v0

Based on the SME Credit Playbook §3, with the corrections from [system-plan.md §4](system-plan.md) applied. Each table's class and zone are in [data-map.md](data-map.md).

## Conventions
- **IDs:** UUIDv7 (`uuid`). A human-readable slug is a separate column and is never a key.
- **Money:** `DECIMAL(18,2)` in NGN. Never FLOAT. Ratios and indices are `DOUBLE`.
- **Times:** dates are ISO-8601. Timestamps are `TIMESTAMPTZ` in UTC.
- **Periods:** strings like `2026Q3`, `2026-09` or `2026`, plus `period_start` and `period_end` dates.
- **Provenance:** every fact row carries `source_id`, `licence_tag`, `attribution_text`, `as_of` and `confidence`, and a `snapshot_id` pointing to the raw snapshot it came from.
- **Layers:** `staging_*` (typed copy of the source) → `int_*` (mapped to reference data) → `pub_*` (published, the only layer the API and SQL console can see).

## Reference tables (Phase 1)
**`ref_geo`**: one row per geographic unit.
| Column | Type | Notes |
|---|---|---|
| pcode | TEXT PK | OCHA COD-AB P-code in the current format: `NGA`, `NGA.001`, `NGA.001.001` (checked from the 8 Dec 2026 release). The old format (`NG001001`) goes in `ref_geo_alias`. |
| abin_geo_code | TEXT UNIQUE | Readable code, e.g. `NG-FC-AMAC` |
| level | TEXT | `country`, `zone`, `state`, `lga`, `ward`, `cluster` |
| parent_pcode | TEXT FK | Zone rows are ABIN-owned. Clusters belong to an LGA. |
| iso_3166_2 | TEXT NULL | States only, e.g. `NG-FC` |
| name | TEXT | Canonical name |
| valid_from / valid_to | DATE | Boundary versions |
| source_id | TEXT FK | `ocha_cod_ab` or `abin` (for zones and clusters) |

**`ref_geo_alias`**: `(source_id, source_code, source_name) → pcode`. One row per spelling or code used by each source (INEC, NPC, CBN, NBS), plus the old OCHA format (`OCHA_LEGACY`: `NG001`, `NG001001`), which most third-party datasets still use. Its rows come from COD-AB's own `adm*_srcid` columns. An unresolved name or code fails the build.

**`ref_sector`**: `code` PK (e.g. `AGR`, `AGR-02`), `parent_code`, `level` (`sector` or `subsector`), `name`, `isic_rev4[]`, `mcc[]` (Phase 2). There are 12 sectors and 45 sub-sectors, as named in the playbook. No ISIC code maps to two sub-sectors.

**`ref_source`**: `source_id` PK, `name`, `publisher`, `url`, `licence_tag` FK, `authority_weight` (0–1, used for confidence), `refresh_cadence`.

**`ref_licence`**: `licence_tag` PK, `name`, `url`, `status` (GREEN / AMBER / RED / PERMISSION_GRANTED / PENDING), `commercial_ok`, `share_alike`, `attribution_template`, `evidence_ref`, `reviewed_by`, `reviewed_at`. This mirrors [licensing-log.md](licensing-log.md).

## Facts
**`fact_macro_overlays`** (Phase 1, Layer 2)
| Column | Type |
|---|---|
| overlay_id | UUID PK |
| geo_pcode | TEXT FK |
| sector_code | TEXT FK NULL |
| indicator_code | TEXT (source code kept, e.g. WDI `FS.AST.PRVT.GD.ZS`) |
| period, period_start, period_end | TEXT, DATE, DATE |
| value | DOUBLE, or DECIMAL for money indicators (`unit` says which) |
| unit | TEXT |
| source_id, licence_tag, attribution_text, snapshot_id, as_of | provenance |
| confidence | DOUBLE 0–1 |
| conf_authority, conf_recency, conf_agreement | DOUBLE: the stored parts of the score |

**`fact_sector_lga_benchmarks`** (structure built in Phase 1 on synthetic data; real data from Phase 2, Layer 3)
| Column | Type | Notes |
|---|---|---|
| benchmark_id | TEXT PK | `{abin_geo_code}_{sector_code}_{period}` |
| geo_pcode, sector_code, period | FK, FK, TEXT | |
| merchant_count | INTEGER | Rounded when published |
| supplier_count | INTEGER | At least 3 to publish |
| median_monthly_inflow_ngn, inflow_p25_ngn, inflow_p75_ngn | DECIMAL(18,2) | Each is the mean of the nearest 3–5 values, then rounded |
| avg_ticket_size_ngn | DECIMAL(18,2) | |
| yoy_volume_growth_pct | DOUBLE | |
| merchant_90d_churn_rate | DOUBLE | |
| sector_default_index | DOUBLE 0–100 NULL | |
| default_index_status | TEXT | `EXPERIMENTAL_PUBLIC`, `LENDER_AGG` or `LEGAL_UNCONFIRMED`. The API never serves `LEGAL_UNCONFIRMED` (D-03). |
| suppressed | BOOLEAN | |
| suppression_reason | TEXT NULL | `count`, `dominance`, `supplier_dominance`, `secondary`. **Internal only**, never published. |
| confidence, conf_* | DOUBLE | |
| as_of, suppression_run_id | | |

`min`, `max` and percentiles at p95 or above are never stored in `pub_*`.

## Entity graph (Phase 3, personal zone, Nigeria)
- **`dim_entity_anchor`** (legal entity): `abin_entity_id` UUID, `registry_id` (`RC-`, `BN-`, `IT-` prefix enforced), `entity_type` (LTD, BN, PLC, IT, ...), `legal_name_clean`, `incorporation_date`, `operating_status`, `abin_sector_code`, `geo_pcode`, `is_pii_restricted` (TRUE for BN, enforced by the access layer), `confidence`, provenance.
- **`dim_brand`**: trading name or merchant ID, with supplier reference.
- **`dim_location`**: geo_pcode and cluster.
- **`dim_person`**: directors and owners. Restricted.
- **`link_entity_brand`, `link_brand_location`, `link_entity_person`**: `match_probability` (from Splink) is kept separate from attribute `confidence`.

## Control plane (Postgres)
`tenant` (with `use_type`: `research` | `commercial`, D-37; and `plan`: `free` | `design_partner` | `paid`, D-35), `app_user` (with the IdP subject), `terms_acceptance` (user_id, document, version, accepted_at; task 4.8), `membership` (role: viewer, analyst, org_admin, abin_admin), `api_key` (id, tenant_id, prefix, hmac_sha256 (peppered, D-25), scopes[], quota, expires_at, last_used_at, created_at, revoked_at), `usage_event`, `audit_log` (append-only: the app role has INSERT and SELECT only), `saved_query` (tenant_id). Phase 2–3 add `supplier_agreement`, `consent_token` and `dsar_request`.
