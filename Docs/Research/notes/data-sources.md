# Public data sources for ABIN: access, licences, reuse verdicts (as of 17 Dec 2026, not legal advice)


Verdict key: GREEN = commercial reuse and redistribution clearly allowed with attribution. AMBER = allowed with conditions, permission or a contract, or terms unclear. RED = no commercial redistribution, or only for research.

## CAC company data (official portal, API, KYB resellers, OpenCorporates)

### Takeaway
CAC has no documented public API or bulk/open data licence. Official access is the free single-record public search. Programmatic access comes through paid KYB vendors (Dojah, Korapay and others) for verification with consent, not for building a resellable company database. Verdict: AMBER for per-merchant verification through a vendor, RED for bulk ingestion or redistribution.

### Cited Findings
- The public search at search.cac.gov.ng is free and needs no account — [Techpoint / Business Data Guide summary](https://techpoint.africa/general/cac-public-search/); [Business Data Guide](https://businessdataguide.com/blog/jurisdictions/nigeria-company-search-guide)
- A secondary guide says CAC offers no public API and its terms do not permit automated bulk access. This comes from a single non-primary source and needs checking against CAC's own terms — [Business Data Guide](https://businessdataguide.com/blog/jurisdictions/nigeria-company-search-guide)
- Dojah offers a CAC Lookup API by RC number or company name. The basic endpoint `/api/v1/kyc/cac/basic` returns company status, RC number, type and office address. A "CAC Advance" tier costs more and returns more detail. Dojah calls these details "directly from CAC's public records" — [Dojah docs](https://docs.dojah.io/overview/business-verification/cac); [Dojah blog](https://dojah.io/blog/cac-verification-nigeria)
- Dojah separates a CAC lookup, which confirms registration only, from full KYB, which covers directors, beneficial owners and tax details — [Dojah blog](https://dojah.io/blog/cac-verification-nigeria)
- Korapay offers a CAC certificate verification endpoint that requires `verification_consent: true` — [Korapay docs](https://developers.korapay.com/docs/nigeria-certificate-incorporation)
- Pricing is mostly not public. Dojah sells pay-per-verification, subscription or enterprise plans, and its check-in page lists "KYB Basic" at 1 credit. Youverify, Prembly/IdentityPass and Smile ID use per-verification or enterprise pricing without published CAC rates — [Dojah pricing blog](https://dojah.io/blog/kyc-pricing-nigeria); [checkin.dojah.io/pricing](https://checkin.dojah.io/pricing); [G2](https://www.g2.com/products/dojah/pricing); [Youverify vs Dojah](https://youverify.co/blog/youverify-vs-dojah-kyc-provider-comparison)
- CAC and NIBSS launched a data verification service. No API details were found — [Guardian NG](https://guardian.ng/?p=2598524)
- Apify "actors" scrape the CAC public search (for example from $5 per 1,000 results). These are scrapers: DO NOT USE — [Apify regdata](https://apify.com/regdata/nigeria-cac-company-scraper); [Apify mansalabs](https://apify.com/mansalabs/cac-company-lookup)
- CAC has run a public Beneficial Ownership Register under the Beneficial Ownership Data Standard, described as fully operational in 2026 — [Open Ownership](https://openownership.org/en/news/nigeria-adopts-beneficial-ownership-data-standard-for-its-new-national-register); [AllAfrica, Feb 2026](https://allafrica.com/stories/202602090711.html)
- OpenCorporates terms: API keys are free for "Permitted Users" with share-alike keys, which require giving data or services back under an open licence. Commercial or proprietary use needs the paid non-share-alike API — [OpenCorporates terms](https://opencorporates.com/terms-of-use-2/)
- The org-id.guide entry for the NG-CAC identifier scheme exists. Use the RC number as the canonical company identifier — [org-id.guide](https://org-id.guide/list/NG-CAC)

### Inferences
- For ABIN, CAC data should only be pulled per merchant, with the merchant's consent, during onboarding or KYB through a contracted vendor. Store the verification result and RC number. Do not build or resell a CAC-derived company directory.
- Vendor contracts usually limit downstream use to verification. Check each vendor's MSA for retention and redistribution clauses before storing CAC fields in ABIN's analytics layer.
- OpenCorporates share-alike would force ABIN to open its derived data. A commercial product needs the paid licence: AMBER.

### Gaps
- CAC's own terms-of-use text for the public search could not be retrieved. Whether CAC runs an accredited-partner or bulk-data programme was not confirmed.
- No OpenCorporates page confirming Nigeria coverage or freshness was found.
- The licence terms for the CAC Beneficial Ownership Register's public data were not found.
- No published per-call naira prices for CAC lookups from any vendor.

## NBS (National Bureau of Statistics), including NADA microdata

### Takeaway
NBS publishes reports (GDP by sector, CPI by state, labour force) as PDF and Excel downloads with no documented API or open licence. NADA microdata is released "for research and statistical purposes only". Verdict: AMBER for published aggregates with attribution (terms unclear, so get written confirmation). RED for commercial use of microdata without a licence agreement.

### Cited Findings
- NBS microdata has three tiers. Public use files are "made available on-line to all interested users, for research and statistical purposes only", after an online form and agreement to terms. Licensed files are given "only ... with bona fide users", need a sponsoring institution and a Microdata Access Agreement, and are delivered by secure FTP. Enclave files have "access ... only provided on-site ... only for research purposes" with a full disclosure review of outputs — [NBS Data Privacy Policy](https://nigerianstat.gov.ng/page/data-privacy-policy)
- The page quotes Statistics Act 2007 s.27(3): data producers "have power to impose charges for data products and services" — [NBS Data Privacy Policy](https://nigerianstat.gov.ng/page/data-privacy-policy)
- The page links to an Opendata Portal, a microdata portal and other portals, but does not mention an API — [NBS Data Privacy Policy](https://nigerianstat.gov.ng/page/data-privacy-policy)
- The NADA catalogue is live at microdata.nigerianstat.gov.ng, and many entries are marked "Public use data files" — [NBS microdata catalog](https://microdata.nigerianstat.gov.ng/index.php/catalog)
- Some NBS surveys are mirrored on the World Bank Microdata Library with an external-access pointer — [WB Microdata 6384](https://microdata.worldbank.org/catalog/6384/get-microdata)

### Inferences
- Use published NBS aggregates (sector GDP, state CPI, unemployment) as context features with "Source: National Bureau of Statistics" attribution. Ingest them by manual or semi-automated download of the published files. Do not crawl the site.
- If ABIN wants commercial reuse of NBS microdata, or a data partnership, it should write to NBS. The Statistics Act lets NBS charge for data products.

### Gaps
- The text of the NBS website "Terms of Use" page and the NADA public-use terms was not retrieved, so the exact wording on commercial reuse is unknown.
- Release calendar and update frequency were not verified. From general knowledge: CPI monthly, GDP quarterly, labour force quarterly. Confirm these on the NBS release calendar.

## CBN statistics database and Statistical Bulletin

### Takeaway
CBN has an online time-series database (statistics.cbn.gov.ng) covering monetary, external, fiscal and real sectors, plus an annual and quarterly Statistical Bulletin in PDF and Excel. CBN asserts copyright over site contents and publishes no open data licence or API documentation. Verdict: AMBER, so use aggregates with attribution and ask the Statistics Department for written permission before redistributing.

### Cited Findings
- The database is "an online store of a range of time series data on all the sectors of the economy, covering Monetary, External, Fiscal and Real sectors" — [CBN Statistics Database](https://statistics.cbn.gov.ng/)
- CBN legal disclaimer: CBN holds "the copyright to www.cbn.gov.ng and the contents thereof unless otherwise expressly stated" — [CBN Legal Disclaimer](https://www.cbn.gov.ng/Legal.html)
- Bulletin explanatory notes point users to statistics.cbn.gov.ng/data-browser and name the Statistics Department as the contact — [2025 Statistical Bulletin Explanatory Notes](https://www.cbn.gov.ng/Out/2026/STD/2025%20Statistical%20Bulletin_Explanatory%20Notes_Final%20(002).pdf)
- The Statistical Bulletin is published annually and quarterly (for example 2023Q1, 2022Q2 editions) — [CBN 2023Q1 Bulletin](https://www.cbn.gov.ng/Out/2023/STD/2023Q1%20Statistical%20Bulletin_Contents%20and%20Narratives_Final.pdf)
- Exchange rates and other headline series are published on the Data & Statistics pages — [CBN Data & Statistics](https://www.cbn.gov.ng/rates)

### Inferences
- Use CBN data for macro context (FX, MPR, sectoral credit) with attribution. Displaying derived indicators is lower risk than redistributing raw series.

### Gaps
- No explicit reuse licence or API was found. Whether the disclaimer covers statistics.cbn.gov.ng is unclear.

## SMEDAN / NBS MSME surveys

### Takeaway
The latest national MSME survey is the 2020 SMEDAN/NBS survey (39.65m MSMEs). No newer census exists as of December 2026. Reports exist as PDFs on the NBS and SMEDAN sites, and no open licence was found. Verdict: AMBER, so cite the headline figures but do not redistribute the report tables or microdata without permission.

### Cited Findings
- The 2020 survey counted 39,654,385 MSMEs: 38,413,420 micro and 1,240,965 SMEs (about 3.1%) — [Guardian NG](https://guardian.ng/business-services/over-39-65m-msmes-operate-in-nigeria-says-report)
- An IFC brief gives a different split (about 39m micro, 670,447 SMEs). The Guardian split sums to the total, so the IFC figure looks erroneous — [IFC 2022](https://www.ifc.org/content/dam/ifc/doc/2023-delta/ifc-nigeria-msme-finance-market-bite-nov-2022.pdf)
- MSMEs fell from 41.5m (2017) to 39.6m (2020). Survey shares: GDP 46.31%, exports 6.21% — [Brand Spur, Dec 2026](https://brandspurng.com/2026/12/04/sme-export-gap-nigeria/)
- "Nigeria Hasn't Counted Its Small Businesses Since 2020", so no newer MSME census exists — [Brand Spur, Dec 2026](https://brandspurng.com/2026/12/04/msme-census-nigeria-2020/)
- Earlier reports are on the SMEDAN and NBS sites (2013 summary, 2017 presentation) — [SMEDAN 2013](https://www.smedan.gov.ng/images/PDF/2013-MSME-Survey-Summary-Report.pdf); [NBS 2017](https://www.nigerianstat.gov.ng/pdfuploads/SMEDAN%20REPORT%20Launch%20Presentation%202017.pdf)

### Inferences
- The 2020 data is six years old. ABIN's own partner-merchant data will be fresher than any official MSME baseline, which is part of the value proposition but also means there is no recent official benchmark.

### Gaps
- The primary 2020 report URL was not confirmed. Whether MSME survey microdata is on NADA, and under what tier, was not confirmed.

## World Bank Open Data, Indicators API, Enterprise Surveys

### Takeaway
World Bank-produced datasets, including WDI and Indicators API data, default to CC BY 4.0, which allows commercial use with attribution. Check each dataset, because some are ODbL, third-party or custom licences. Verdict: GREEN for WDI indicators. Enterprise Surveys microdata is confidential and for academic or World Bank work only: RED. Published Enterprise Surveys aggregate indicators should be checked per dataset (likely GREEN under the CC BY default, unverified).

### Cited Findings
- CC BY 4.0 is the default for datasets produced by the World Bank, and it allows reuse "for any purpose, including commercial use". Users must "give appropriate credit (attribution) and indicate if they have made any changes, including translations". CC BY 4.0 datasets carry added dispute terms (mediation, then arbitration) — [WB Data Catalog licences](https://datacatalog.worldbank.org/public-licenses)
- Other licence classes are ODbL "when required by the original provider or a data partnership" (share-alike), the Microdata Research License (research only, "prohibits redistribution or sale without written permission"), License Specified Externally, Custom License, and Data Not Available — [WB Data Catalog licences](https://datacatalog.worldbank.org/public-licenses)
- CONFLICT: the general World Bank Group terms page says non-dataset "Materials" are for non-commercial use only. It forbids "derivative work or commercial use, including without limitation reselling" without consent, and bars using APIs "to facilitate commercial uses of the Materials". It also says datasets have "additional specific terms of use". Read this as: datasets follow the catalogue licence (CC BY 4.0), while publications and other Materials are restricted — [WBG Terms of Use](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets)
- Enterprise Surveys microdata: users "must agree to abide by a strict confidentiality agreement". Data is "Strictly Confidential", to be used "only for the purpose of academic research or work for the World Bank". Users must "not ... seek to use this data to identify ... respondents". Results based on fewer than five firms are suppressed — [ES Data Access Protocol](https://www.enterprisesurveys.org/en/data-access-protocol); [ES terms](https://login.enterprisesurveys.org/en/terms)

### Inferences
- For WDI and Indicators API (Nigeria GDP, credit to private sector and similar), use the attribution "Source: World Bank, World Development Indicators (CC BY 4.0)" and note any transformations.
- For Enterprise Surveys, ABIN can cite the published country indicators (for example the share of firms naming access to finance as a constraint) but cannot ingest the microdata into a commercial product.

### Gaps
- Indicators API endpoint and rate details were not fetched. Known format from training data, which must be verified: `https://api.worldbank.org/v2/country/NGA/indicator/{code}?format=json`, no key needed. WDI is updated several times a year.
- The licence on Enterprise Surveys aggregate indicator downloads was not confirmed.

## IMF data (IFS, WEO)

### Takeaway
IMF terms let users download, derive, publish and distribute data with attribution. Commercial reuse needs permission (copyright@imf.org). Bulk automated download and LLM training need explicit permission. Verdict: AMBER.

### Cited Findings
- "Users may download, extract, copy, create derivative works, publish, distribute, and use Data", but this does not extend to confidential or unpublished data — [IMF Copyright and Terms](https://www.imf.org/en/About/copyright-and-terms)
- Commercial reuse requires permission via copyright@imf.org. If IMF data is sold as a standalone product, buyers must be told it is free from the IMF — [IMF Copyright and Terms](https://www.imf.org/en/About/copyright-and-terms)
- Attribution: "Source: International Monetary Fund, Database Name, <<link to the dataset>>". Data must not be altered in ways that affect its nature or accuracy, and material transformations must be stated — [IMF Copyright and Terms](https://www.imf.org/en/About/copyright-and-terms)
- Prohibited without explicit permission: bulk download by automated means, and use of Content to train large language models — [IMF Copyright and Terms](https://www.imf.org/en/About/copyright-and-terms)

### Inferences
- WEO (April and October) and IFS macro series are low-volume context. Fetch them manually or by permitted API calls, and request commercial permission before ABIN charges for any product that shows them.

### Gaps
- The terms page has no date. The current IMF data API (SDMX) endpoints and limits were not verified.

## UN Comtrade

### Takeaway
The free tier allows about 500 API calls a day with up to 100k records per call, under a licence agreement. Premium tiers exist. The redistribution terms could not be retrieved (the licence URL returned 404). Verdict: AMBER until the licence text is checked.

### Cited Findings
- The free individual subscription allows up to 500 calls a day with a key from the developer portal. Calls return up to 100k records — [Comtrade wiki](https://comtradewiki.azurewebsites.net/?p=78)
- An older R vignette cited 250 calls a day, and UNSD may adjust limits — [comtradr vignette](https://docs.ropensci.org/comtradr/articles/large_data.html)
- Premium individual access allows 5,000 queries a day. Institution access is unlimited. The premium trial lasts 15 business days — [UN Shop](https://shop.un.org/de/node/55); [Comtrade wiki trial](https://comtradewiki.azurewebsites.net/docs/premium-trial-subscription)
- Use is "subject to a license agreement". The wiki's re-dissemination section suggests fees for some applications — [Comtrade wiki](https://comtradewiki.azurewebsites.net/?p=78)

### Gaps
- The licence agreement text was not retrievable (comtrade.un.org/licenseagreement.html returned 404). Commercial redistribution terms are unconfirmed.

## HDX (Humanitarian Data Exchange)

### Takeaway
HDX hosts datasets under several licences chosen by each contributor. Reuse rights must be checked per dataset. Verdict: per dataset (GREEN for CC BY or Public Domain, AMBER for ODbL or CC BY-SA, RED for non-commercial).

### Cited Findings
- None. The HDX licences FAQ (data.humdata.org/faqs/licenses) returned HTTP 403.

### Gaps
- Retrieve the HDX licence list manually. From training knowledge, the options include CC BY, CC BY-SA, ODbL, ODC-BY, PDDL, CC0, Public Domain, "Other" and non-commercial variants. Unverified.

## Nigeria open data portals (data.gov.ng, nigeria.opendataforafrica.org, GRID3)

### Takeaway
data.gov.ng's status is unverified, and no recent evidence was found that it is maintained. nigeria.opendataforafrica.org (a Knoema platform) is still cited as a source in 2024-25. GRID3 Nigeria (geospatial settlements and facilities) has been handed over to the Government of Nigeria. Verdict: AMBER, because licences vary and the status is uncertain.

### Cited Findings
- data.gov.ng was set up as "an initial catalogue of open data" under the Nigerian open data policy — [Policy Vault](https://policyvault.africa/wp-content/uploads/policy/NGA758.pdf)
- Knoema dataset pages still cite nigeria.opendataforafrica.org as the source of Nigerian datasets accessed in 2024-25 — [Knoema](https://hi.knoema.com/atlas/Nigeria/topics/Open-Data/datasets)
- The Government of Nigeria took over the GRID3 data and portal — [GRID3](https://grid3.org/news/government-of-nigeria-takes-over-grid3-data-and-portal)
- The NBS runs its own Opendata portal, linked from the NBS site — [NBS](https://nigerianstat.gov.ng/page/data-privacy-policy)

### Gaps
- Live status and licences for data.gov.ng and opendataforafrica were not confirmed. The GRID3 licence was not checked. No TechCabal or Techpoint coverage of these portals was found in this pass.

## Summary verdict table

| Source | Access | Licence / terms | Attribution | Verdict |
|---|---|---|---|---|
| CAC public search | Web portal, single record | No open licence; bulk/automated access reportedly not permitted | n/a | RED for bulk |
| CAC via KYB vendor (Dojah, Korapay, Youverify, Prembly, Smile ID) | Paid REST API, consent flag | Vendor MSA; verification purpose | Per contract | AMBER (per-merchant KYB only) |
| OpenCorporates | API | Share-alike free; paid for proprietary use | Required | AMBER (paid) |
| NBS published reports | PDF/Excel download | Terms page not retrieved; Stats Act allows charges | "Source: NBS" | AMBER |
| NBS NADA microdata | Online form / licence / enclave | Research and statistical purposes only | Citation | RED commercial |
| CBN Statistics DB / Bulletin | Web data browser, Excel/PDF | CBN copyright; no open licence | "Source: CBN" | AMBER |
| SMEDAN/NBS MSME survey 2020 | PDF reports | No licence found | Cite | AMBER |
| World Bank WDI / Indicators API | REST API, no key, bulk CSV | CC BY 4.0 (default) | Credit + note changes | GREEN |
| WB Enterprise Surveys microdata | Registration + confidentiality agreement | Academic/WB work only | Citation | RED |
| IMF WEO / IFS | Download / API | Free use; commercial needs permission; no bulk scraping or LLM training | "Source: IMF, DB, link" | AMBER |
| UN Comtrade | API: 500 calls/day free | Licence agreement (text not retrieved) | Required | AMBER |
| HDX | Download / CKAN API | Per dataset | Per dataset | Varies |
| data.gov.ng / opendataforafrica / GRID3 | Portals | Varies, unverified | Per dataset | AMBER |
