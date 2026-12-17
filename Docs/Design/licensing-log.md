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
| OCHA COD-AB Nigeria (HDX `cod-ab-nga`) | Admin 0–2 boundaries and P-codes (admin3 covers only Borno, Adamawa, Yobe) | CC BY-IGO, confirmed from HDX metadata set by OCHA, release of 8 Dec 2026. P-codes are `NGA.001.001`; old `NG001001` in `adm*_srcid` ([notes](../Research/notes/geography-codes.md)) | "Administrative boundaries: OCHA / OSGOF, via HDX (CC BY-IGO)" | GREEN | 2026-12-17 | Claude (research, file checked) | Read the licence file inside the download at ingest |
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
| UNFPA COD-PS Nigeria (HDX `cod-ps-nga`) | Population by state (and LGA, to confirm), 2022 projection | CC BY-IGO (HDX, set by UNFPA) | "Population: UNFPA / US Census Bureau, via HDX (CC BY-IGO)" | GREEN | 2026-12-17 | Claude (research) | Open the LGA tables |
| WorldPop Nigeria v3.0 / R2025A | Population, aggregated to LGA | CC BY 4.0 for v3.0 and v2.0 (README). **v2.1 and v1.x are CC BY-SA: don't use.** | "Population: WorldPop, University of Southampton (CC BY 4.0). Aggregated by ABIN." | GREEN (v3.0 only) | 2026-12-17 | Claude (research) | Pin the version in the adapter |
| OPHI Global MPI, Nigeria (HDX `nga-mpi`) | Multidimensional poverty, all 37 states | CC0 (HDX, set by OPHI) | "Global MPI: OPHI, University of Oxford" (courtesy, CC0) | GREEN | 2026-12-17 | Claude (research) | Check OPHI's own site terms |
| World Bank SPID | Monetary poverty by state | CC BY 4.0 (World Bank catalog) | "Source: World Bank, Subnational Poverty and Inequality Database (CC BY 4.0)" | GREEN | 2026-12-17 | Claude (research) | Note: excludes Taraba and Zamfara |
| WFP / CHC CHIRPS rainfall (HDX `nga-rainfall-subnational`) | Rainfall every 10 days by state and LGA | CC BY (HDX, set by WFP) | "Rainfall: CHIRPS (Climate Hazards Center, UCSB) and WFP, via HDX (CC BY)" | GREEN | 2026-12-17 | Claude (research) | — |
| WFP NDVI (HDX `nga-ndvi-subnational`) | Vegetation index by state/LGA | CC BY (HDX, set by WFP) | "Vegetation: WFP, via HDX (CC BY)" | GREEN | 2026-12-17 | Claude (research) | Check the file's levels |
| World Bank Real Time Prices (HDX `nigeria-real-time-prices`) | Monthly food, energy, currency prices, 73 markets | CC BY (HDX, set by the World Bank) | "Source: World Bank, Real Time Prices (CC BY 4.0). Includes ML estimates." | GREEN | 2026-12-17 | Claude (research) | Check market coverage by state |
| WFP Food Prices (HDX `wfp-food-prices-for-nigeria`) | Staple prices by market | CC BY-IGO (HDX, set by WFP) | "Food prices: WFP, via HDX (CC BY-IGO)" | GREEN (thin: 2 states in 2026) | 2026-12-17 | Claude (research) | — |
| Google Open Buildings | Building counts per LGA (aggregated by ABIN) | CC BY 4.0 or ODbL, user's choice. **Take it from Google under CC BY 4.0, not the ODbL copy on HDX.** | "Buildings: Google Open Buildings (CC BY 4.0). Aggregated by ABIN." | GREEN (from Google's source) | 2026-12-17 | Claude (research) | — |
| Meta Small Business Surveys (HDX `future-of-business-survey-aggregated-data`) | National SME conditions (2022) | CC BY (HDX, set by Meta) | "Source: Meta, Small Business Surveys (CC BY)" | GREEN (national only) | 2026-12-17 | Claude (research) | — |
| DHS subnational indicators (DHS API, HDX copy) | Health and household indicators by state | HDX copy is CC BY-ND 4.0 (no derivatives); API terms not found | "Source: The DHS Program" | AMBER: unchanged display or link out | 2026-12-17 | Claude (research) | Ask api@dhsprogram.com |
| VIIRS night-time lights (EOG, Colorado School of Mines) | Economic activity proxy per LGA | Conflicting: public domain (Earth Engine) vs CC BY-SA (an EOG product page) | Per EOG | AMBER | 2026-12-17 | Claude (research) | Read eogdata.mines.edu terms |
| HOT / OSM financial services (HDX) | Banks, ATMs, money agents per LGA | ODbL | "© OpenStreetMap contributors" | AMBER (never in core tables) | 2026-12-17 | Claude (research) | Ask counsel whether LGA counts are a produced work |
| INEC LGA and wards list (HDX, OCHA Nigeria, 2017) | Ward reference | Marked public domain by OCHA Nigeria, not by INEC | "Source: INEC, via OCHA" | AMBER (reference only) | 2026-12-17 | Claude (research) | — |
| Meta Relative Wealth Index | Wealth proxy | CC BY-NC 4.0 | n/a | RED | 2026-12-17 | Claude (research) | Do not ingest |
| Global Data Lab Subnational HDI | HDI by state | Non-commercial; written approval needed for commercial use | n/a | RED | 2026-12-17 | Claude (research) | Only with GDL approval |
| HDX (other datasets) | Varies | Per dataset | Per dataset | Check each | 2026-12-17 | Claude (research) | Add a row per dataset; see [subnational-sources.md](../Research/notes/subnational-sources.md) |
| data.gov.ng / opendataforafrica | Varies | Unverified | Per dataset | AMBER | 2026-12-17 | Claude (research) | Check live status |

"Reviewed by Claude (research)" means a desk check only. A person must re-review and initial each row before the data goes live.
