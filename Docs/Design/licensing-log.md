# Licensing log

Every source ABIN uses or is considering has one row here. Ingest code reads its status, and an adapter refuses to run unless status is `GREEN` or `PERMISSION_GRANTED` (with a document reference). First pass, 17 Dec 2026, from [../Research/notes/data-sources.md](../Research/notes/data-sources.md) and [../Research/notes/geography-codes.md](../Research/notes/geography-codes.md). This is not legal advice: confirm each licence with its publisher, and have counsel review before anything goes live.

Status values:
- `GREEN`: commercial reuse is allowed, with attribution.
- `AMBER`: conditions apply, or the terms are unclear. Link out or use internally only.
- `RED`: no commercial reuse.
- `PERMISSION_GRANTED`: written permission is on file.
- `PENDING`: a request has been sent.

| Source | What we would use | Licence / terms | Attribution text | Status | Reviewed | By | Next action |
|---|---|---|---|---|---|---|---|
| World Bank WDI / Indicators API | Nigeria macro, business-environment and finance indicators | CC BY 4.0 by default. Some third-party indicators are restricted, so check each indicator's tag. | "Source: World Bank, World Development Indicators (CC BY 4.0). Modified by ABIN." | GREEN (per indicator) | 2026-12-17 | Claude (research) | Record each indicator's licence tag at ingest |
| OCHA COD-AB Nigeria (HDX `cod-ab-nga`) | Admin 0–3 boundaries and P-codes | CC BY 3.0 IGO | "Administrative boundaries: OCHA / OSGOF, via HDX (CC BY 3.0 IGO)" | GREEN (verify on download) | 2026-12-17 | Claude (research) | Confirm the licence and the P-code format from the file |
| ISO 3166-2:NG | State codes | Code list, facts | n/a | GREEN | 2026-12-17 | Claude (research) | Check against iso.org |
| GRID3 Nigeria | Wards, settlements, facilities | CC BY-SA 4.0 (share-alike). Latest releases not checked. | Per GRID3 | AMBER (separate, unedited layer only) | 2026-12-17 | Claude (research) | Check the latest licences |
| OpenStreetMap | Markets / clusters | ODbL (share-alike database) | "© OpenStreetMap contributors" | AMBER (never in core tables) | 2026-12-17 | Claude (research) | Do not use in core |
| IMF WEO / IFS | Macro context | Free use; commercial use needs permission; no bulk download | "Source: International Monetary Fund, <DB>, <link>" | AMBER | 2026-12-17 | Claude (research) | Email copyright@imf.org |
| UN Comtrade | Trade flows | Licence page unreachable; 500 calls a day free | Required | AMBER | 2026-12-17 | Claude (research) | Read the licence agreement |
| NBS published reports | GDP by sector, CPI by state, labour | No redistribution or sale without written agreement (Business Plan v3); terms page not retrieved | "Source: National Bureau of Statistics" | AMBER: link out | 2026-12-17 | Claude (research) | Written data-use request |
| NBS NADA microdata | Enterprise and labour surveys | Research and statistical use only | Citation | RED | 2026-12-17 | Claude (research) | Do not ingest |
| CBN Statistics DB / Bulletin | Credit, rates, FX, real-sector series | CBN copyright; no open licence | "Source: Central Bank of Nigeria" | AMBER: link out | 2026-12-17 | Claude (research) | Written request to the CBN Statistics Dept |
| SMEDAN/NBS MSME Survey 2020 | MSME counts by state | No licence found | Cite | AMBER | 2026-12-17 | Claude (research) | Request with NBS |
| CAC public search | Entity records | No bulk licence; automated access reportedly not allowed | n/a | RED for bulk | 2026-12-17 | Claude (research) | Ask CAC for bulk/partner access |
| CAC via KYB vendor (Dojah, Korapay, Youverify, Prembly, Smile ID) | Single-entity KYB (Phase 3) | Vendor contract, consent flag | Per contract | AMBER (single-entity only) | 2026-12-17 | Claude (research) | Compare vendors in Phase 3 |
| OpenCorporates | Entity records | Free tier is share-alike; proprietary use is paid | Required | AMBER | 2026-12-17 | Claude (research) | Only if bought |
| WB Enterprise Surveys microdata | Firm-level surveys | Confidentiality agreement; academic use only | Citation | RED | 2026-12-17 | Claude (research) | Do not ingest |
| Gigasheet Nigeria list | 40k business sample | Commercial; provenance unclear | n/a | RED | 2026-10-13 | Business Plan v3 | Competitor reference only |
| InfobelPro Nigeria | Compiled directory | Paid commercial | n/a | RED | 2026-10-13 | Business Plan v3 | Competitor reference only |
| HDX (other datasets) | Varies | Per dataset | Per dataset | Check each | 2026-12-17 | Claude (research) | Add a row per dataset |
| data.gov.ng / opendataforafrica | Varies | Unverified | Per dataset | AMBER | 2026-12-17 | Claude (research) | Check live status |

"Reviewed by Claude (research)" means a desk check only. A person must re-review and initial each row before the data goes live.
