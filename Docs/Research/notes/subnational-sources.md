# State- and LGA-level sources with usable licences (as of 17 Dec 2026, not legal advice)

Answers [open question 3](../../Design/open-questions.md) (Gap 1: Phase 1 had almost no state- or LGA-level data). Method: the HDX API (`package_search` for all 459 Nigeria datasets, then `package_show` for each candidate), sample files downloaded and inspected, and web searches for publishers' own terms. HDX was reachable this time; the earlier geography research was blocked.

**Caution on HDX licences:** HDX shows the licence chosen by whoever uploaded the dataset. Where the uploader is the publisher itself (OCHA, UNFPA, WFP, the World Bank, OPHI), that's the publisher's own statement. Even then, read the licence text in the downloaded files before the first ingest (licence gate, plan task 2.4), and a person re-reviews each row in the [licensing log](../../Design/licensing-log.md).

## Takeaway
Gap 1 is **partly closed**. With licences that allow commercial reuse, Phase 1 can show state- and LGA-level **context**:
- population;
- poverty;
- rainfall and vegetation;
- building density;
- some market prices.

It still can't show state-level **business activity**: state GDP, credit by state, MSME counts by state. Those sit only with NBS, CBN and SMEDAN, which remain AMBER until written permission arrives (Q1).

## Usable now (GREEN candidates)
| Source | Level | What | Licence | Freshness | Evidence |
|---|---|---|---|---|---|
| UNFPA / US Census Bureau COD-PS (`cod-ps-nga`) | State (CSV); LGA in the XLSX (to confirm) | Population by sex and age, 2022 projection from the 2006 census | CC BY-IGO | Updated Sep 2024 | [HDX cod-ps-nga](https://data.humdata.org/dataset/cod-ps-nga) |
| WorldPop Nigeria v3.0 (R2025A) | Grid (100 m); LGA totals in the README | Population estimates 2015–2030 | CC BY 4.0 for v3.0 and v2.0 only. **v2.1 and v1.x are CC BY-SA 4.0**: don't use those. | Aug 2025, labelled alpha | [WorldPop v3.0 README](https://data.worldpop.org/repo/wopr/NGA/population/v3.0/NGA_population_v3_0_README.pdf); [HDX](https://data.humdata.org/dataset/worldpop-population-counts-2015-2030-nga) |
| OPHI Global MPI, Nigeria (`nga-mpi`) | **All 36 states + FCT** + national | Multidimensional poverty: MPI, headcount, intensity, vulnerability, severe poverty | CC0 on HDX (uploaded by OPHI) | Based on DHS 2024 | [HDX nga-mpi](https://data.humdata.org/dataset/nga-mpi) |
| World Bank Subnational Poverty and Inequality Database (SPID) | State | Monetary poverty and inequality | CC BY 4.0 (World Bank catalog) | Catalog updated Oct 2025. Latest Nigeria estimates exclude Taraba and Zamfara (survey access) | [WB Data Catalog SPID](https://datacatalog.worldbank.org/search/dataset/0064796/subnational-poverty-and-inequality-database-spid) |
| WFP / Climate Hazards Center CHIRPS rainfall (`nga-rainfall-subnational`) | **State and LGA** | Rainfall every 10 days, with anomalies against the long-term average, from 1981 | CC BY | **Updated 15 Dec 2026** | [HDX](https://data.humdata.org/dataset/nga-rainfall-subnational) |
| WFP NDVI (`nga-ndvi-subnational`) | Subnational (likely the same shape as rainfall; to check) | Vegetation index: crop and pasture conditions | CC BY | Updated 15 Dec 2026 | [HDX](https://data.humdata.org/dataset/nga-ndvi-subnational) |
| World Bank Real Time Prices (`nigeria-real-time-prices`) | Market | Monthly food, energy and currency prices, 73 markets, 2007–2026; partly ML-estimated | CC BY | To Aug 2026 | [HDX](https://data.humdata.org/dataset/nigeria-real-time-prices); [WB Microdata 4503](https://microdata.worldbank.org/index.php/catalog/4503) |
| WFP Food Prices (`wfp-food-prices-for-nigeria`) | Market (state, LGA, coordinates) | Staple prices | CC BY-IGO | 118 markets in 15 states historically, but **in 2026 only 15 markets in 2 states** (humanitarian focus); latest Apr 2026 | [HDX](https://data.humdata.org/dataset/wfp-food-prices-for-nigeria) |
| Google Open Buildings | Building footprints (aggregate to LGA ourselves) | Building counts and density: a proxy for settlement and commercial density | Google offers **CC BY 4.0 or ODbL, user's choice**. Take it from Google under CC BY 4.0; the HDX copy is ODbL. | 2023 temporal release | [Google Open Buildings](https://sites.research.google/open-buildings/) |
| Meta Small Business Surveys, aggregated | **National only** | SME conditions: open or closed, digital revenue and similar (316 Nigeria rows, 2022) | CC BY | 2016–2023 | [HDX](https://data.humdata.org/dataset/future-of-business-survey-aggregated-data) |

## Not usable as they stand
| Source | Why | Verdict |
|---|---|---|
| DHS subnational indicators (HDX copy of the DHS API) | HDX lists **CC BY-ND 4.0**: no derivatives, so we can't transform or combine them. The DHS API's own terms weren't found. | AMBER: show unchanged or link out; ask api@dhsprogram.com |
| Meta Relative Wealth Index | **CC BY-NC 4.0** on HDX (non-commercial) | RED |
| Global Data Lab Subnational HDI | Non-commercial; commercial use needs GDL's prior written approval | RED until approval |
| VIIRS night-time lights (Colorado School of Mines EOG) | Sources conflict: Earth Engine says public domain, while an EOG product page says CC BY-SA | AMBER: check eogdata.mines.edu |
| HOT / OpenStreetMap financial services (banks, ATMs, money agents) | ODbL. Counts per LGA might be a "produced work", but that's unclear | AMBER: ask counsel; never in core tables |
| INEC LGA and wards list (HDX, OCHA Nigeria, 2017) | Marked public domain by OCHA Nigeria, not by INEC; 2017 vintage | AMBER: ward reference only |
| GRID3 wards and settlements | CC BY-SA 4.0 (earlier finding). HDX labels GRID3 health facilities v4.0 as CC BY. No wards v4.0 licence was found. | AMBER, unchanged |

## What this means for Phase 1
- The **Sector Risk Sandbox** can now have a real state layer (37 units): population, poverty (two measures), rainfall and vegetation (useful for agriculture lending), building density, and price context.
- It also gets some LGA layers: rainfall, population and buildings.
- National World Bank and Meta SME indicators sit on top.
- What's missing is anything that measures *business* activity by state. That gap is what NBS, CBN and SMEDAN permission (Q1, Q4) would fill, and later the supplier data in Phase 2.

## Geography codes: an important finding
**Almost every dataset above uses the old P-code format** (`NG001`, `NG001001`): MPI, rainfall, COD-PS and WFP. The current COD-AB release uses a new format (`NGA.001`, `NGA.001.001`); see [geography-codes.md](geography-codes.md), Q1 addendum. `ref_geo_alias` must map both formats. COD-AB ships the old code in its `adm*_srcid` columns, so the mapping comes from the file itself and nothing needs to be built by hand.

## Gaps
- Licence text inside each downloaded file was not yet read (done at ingest, task 2.4).
- COD-PS LGA-level tables were not opened. The Real Time Prices market list was not checked for state coverage.
- DHS API terms, EOG licence and OPHI's own site terms were not retrieved.
