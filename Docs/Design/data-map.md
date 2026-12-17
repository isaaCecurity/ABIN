# Data map and transfer register

What ABIN holds, and for each table: why, the lawful basis, the zone, the country, how long it is kept, and who owns it. Every table in [schema.md](schema.md) maps to exactly one class and one zone. The law is in `.claude/skills/abin-engineering/rules/nigeria.md` and [../Research/notes/hosting-transfers.md](../Research/notes/hosting-transfers.md). Not legal advice.

## Data classes
| Class | What | Personal data? | Zone | Country |
|---|---|---|---|---|
| C1 Public | Public macro statistics, reference data, published aggregates | No | Public | Any (Phase 1: EU) |
| C2 Partner aggregate | Supplier and lender submissions before disclosure control | No personal data by contract, but commercially confidential and possibly CBN payment data | Restricted | **Nigeria** |
| C3 Personal | Sole-proprietor (BN) entity records, directors, consent records, KYB results | Yes (NDPA) | Personal | **Nigeria** |
| C4 Control plane | Users, tenants, API keys (hashed), usage, audit log, terms acceptances | Yes: names and emails of everyone who signs up (open sign-up, D-35) | Control | Phase 1: EU (see transfer register); move to Nigeria with C3 |

## Tables
| Table | Class | Phase | Purpose | Lawful basis (NDPA s.25) | Retention | Owner |
|---|---|---|---|---|---|---|
| `ref_geo`, `ref_geo_alias`, `ref_sector`, `ref_source`, `ref_licence` | C1 | 1 | Reference | n/a | Indefinite, versioned | Isaac |
| raw snapshots of public sources | C1 | 1 | Reproducibility | n/a | Indefinite | Isaac |
| `fact_macro_overlays` | C1 | 1 | Layer 2 | n/a | Indefinite | Isaac |
| `fact_sector_lga_benchmarks` (published) | C1 | 2 | Layer 3 | n/a | Indefinite | Isaac |
| `suppression_log` | C1 (internal) | 2 | Audit of disclosure control | n/a | Indefinite | Isaac |
| supplier submissions (raw) | C2 | 2 | Input to benchmarks | Contract with supplier | Per agreement; default 24 months | Isaac |
| lender default aggregates | C2 | 2 | Default index (R-01) | Contract with lender | Per agreement | Isaac |
| `supplier_agreement` | C2 | 2 | Terms and licence of each feed | Contract | Life of contract + 6 years | Co-founder |
| `dim_entity_anchor` (BN rows), `dim_brand`, `dim_location`, `link_entity_brand` | C3 | 3 | Layer 1 / KYB | Consent (consent token) or contract; to confirm with counsel | Until consent withdrawn or purpose ends | Isaac |
| `consent_token` | C3 | 3 | Proof of consent | Legal obligation (s.26 proof) | Life of record + 6 years | Isaac |
| `dsar_request` | C3 | 3 | Data-subject rights | Legal obligation | 6 years | Isaac |
| `tenant`, `user`, `membership` | C4 | 1 | Accounts | Contract (terms accepted at sign-up) | Account life + 12 months; free accounts unused for 24 months are deleted after an email warning | Isaac |
| `terms_acceptance` | C4 | 1 | Proof that each user accepted the terms, privacy policy and acceptable-use policy (task 4.8) | Contract / legal obligation | Account life + 6 years | Isaac |
| `api_key` (hash only) | C4 | 1 | Access | Contract | Until revoked + 12 months | Isaac |
| `usage_event` | C4 | 1 | Quotas, billing, G2 evidence | Legitimate interest / contract | 24 months | Isaac |
| `audit_log` | C4 | 1 | Security evidence | Legal obligation / legitimate interest | 6 years, append-only | Isaac |

Retention periods are first proposals. Confirm them with counsel and record each change in [decisions.md](decisions.md).

## Transfer register (NDPA ss.41–43; GAID art. 45)
| Data | From → to | Basis | Since | Notes |
|---|---|---|---|---|
| C4 control-plane personal data (names and emails of everyone who signs up) | Nigeria → EU hosting (Phase 1) | Proposed: contract with the data subject, through the terms accepted at sign-up (D-35). **Ask counsel before public launch.** | Phase 1 launch | Open sign-up (D-35) means anyone, possibly thousands of people, not a few lender staff. Move to Nigeria when C3 starts. |
| Sign-up and verification emails (email addresses) | Nigeria → transactional email provider's region | Same as C4 above, plus a processor agreement (s.29) | Phase 1 launch | Record the vendor and region when chosen |
| Identity provider (login) | Nigeria → provider's region | Same as above, plus a processor agreement (s.29) | Phase 1 launch | Record the vendor and region when D-11 is chosen |
| Edge traffic (IP addresses, request contents incl. C4) | Nigeria → Cloudflare (global edge; TLS terminated at the edge) | Same as C4 above, plus Cloudflare's DPA (s.29) | Phase 1 launch | D-21. **Partner data never routed through Cloudflare.** |
| Logs, metrics, traces (IP addresses, user IDs) from the public zone | Nigeria → Grafana Cloud region | Legitimate interest (security, operations) + DPA. **Ask counsel.** | Phase 1 launch | D-30. Restricted-zone logs stay in Nigeria. |
| Error reports (may include user IDs, request paths) | Nigeria → Sentry region | Same as logs | Phase 1 launch | Scrub request bodies and headers in the SDK config |
| C2, C3 | none, stays in Nigeria | n/a | n/a | D-13 |

## Processors (written agreement each, NDPA s.29)
Fill in as vendors are chosen: hosting (D-34/D-13), Cloudflare (D-21), identity provider (D-11), secrets manager (D-27), Grafana Cloud and Sentry (D-30), transactional email, second-provider backup storage (D-33), KYB vendor (Phase 3), payment provider (Phase 3).
