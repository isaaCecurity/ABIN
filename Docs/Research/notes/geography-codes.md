# Nigeria geography reference: codes, boundaries, licences (as of 17 Dec 2026)

Access limits: data.humdata.org (HDX), the HDX API, ciesin.columbia.edu and geo.btaa.org all returned HTTP 403 or a bot check. HDX facts below come from search-index snippets, not from the live page. Two PDFs (CBN codes, NWILO) downloaded but could not be read, because there is no PDF text tool here.

## Q1. HDX COD-AB Nigeria (cod-ab-nga): source, levels, P-codes, licence, update

### Takeaway
OCHA's COD-AB for Nigeria covers admin levels 0 to 3 (country, 37 states incl. FCT, 774 LGAs, wards). It was built from OSGOF, eHealth Africa and UN Cartographic Section data. It is listed as CC BY 3.0 IGO and was last reviewed in October 2024 (HDX metadata 9 Jan 2025). It is the best fit for a canonical code and name spine. Before relying on it, the P-code format needs checking against a downloaded file.

### Cited Findings
- HDX dataset `cod-ab-nga` covers admin levels 0-3. Sources: Office of the Surveyor General of the Federation (OSGOF), eHealth Africa, UN Cartographic Section (UNCS). ITOS vetted it with USAID funding. Feature counts: admin1 has 37 and admin2 has 774. Last reviewed October 2024. HDX metadata updated 9 Jan 2025. — [BTAA Geoportal record (search snippet)](https://geo.btaa.org/catalog/81ac1d38-f603-4a98-804d-325c658599a3); [HDX cod-ab-nga](https://data.humdata.org/dataset/cod-ab-nga)
- Admin 0-2 CODs for Nigeria were endorsed by OSGOF and the IMWG (February 2017). — [UNEP WESR catalogue, State boundaries (OCHA Nigeria)](https://wesr-search.unep.org/ckan/dataset/10a8f881-c304-4720-9585-17370cb5d194)
- Licence for the OCHA COD-AB: "Creative Commons Attribution for Intergovernmental Organisations" (CC BY 3.0 IGO, http://creativecommons.org/licenses/by/3.0/igo/legalcode). — [HDX cod-ab-nga (search snippet)](https://data.humdata.org/dataset/cod-ab-nga?force_layout=desktop)
- HDX also has an edge-matched version (COD-EM). — [HDX cod-em-nga](https://data.humdata.org/dataset/cod-em-nga)
- Other datasets on HDX share the same title but carry different licences. The geoBoundaries version of "Nigeria - Subnational Administrative Boundaries" is **ODbL** and needs geoBoundaries attribution. A U.S. Census-derived dataset is CC BY. Do not mix them up. — [HDX geoBoundaries NGA](https://data.humdata.org/dataset/geoboundaries-admin-boundaries-for-nigeria)
- Older mirrors such as "Nigeria - Administrative Boundaries (levels 0-3) and senatorial districts" exist on other catalogues. — [CSISS mirror](https://cloud.csiss.gmu.edu/uddi/dataset/nga-administrative-boundaries); [World Bank Data Catalog 0039368](https://datacatalog.worldbank.org/search/dataset/0039368)

### Inferences
- P-code format: OCHA convention is ISO2 + zero-padded numbers. From memory, Nigeria follows NG + 3-digit state (NG001 = Abia) + 3-digit LGA (NG001001), with states in alphabetical order. **Not verified**: no source here confirmed NG001001 = Aba North. Check the admin2 table before hard-coding it.
- Under CC BY 3.0 IGO, commercial use is allowed with attribution. Suggested attribution: "Administrative boundaries: OCHA / OSGOF, via HDX, CC BY 3.0 IGO". The IGO variant also has a dispute-resolution clause that gives IGO immunities priority. That clause does not limit commercial reuse.
- COD-AB boundaries are humanitarian "operational" data, not legally gazetted boundaries. Do not present them as official.

### Gaps
- The exact HDX "Dataset date", the caveats text and the admin3 (ward) feature count could not be read, because HDX returned 403 for every request.
- I could not confirm whether admin3 in COD-AB comes from GRID3/eHealth wards.

### Addendum, 17 Dec 2026 (later the same day): verified from the file
HDX was reachable through its API this time. Read from `package_show?id=cod-ab-nga` and from the downloaded `nga_admin_boundaries.xlsx` (sha256 `b9cdea7781c0dc91e98f6a7927d2014632bffef7dae43802e3adeb8c6631634c`, resource last modified 8 Dec 2026):
- **Licence:** CC BY-IGO, set by OCHA (FISS) on HDX. Sources: OSGOF, eHealth Africa, UNCS. Dataset date range 2019-04-17 to 2025-10-30; `valid_from` 2019-04-17, version 1.
- **The P-code format has changed.** The current release uses **`NGA`, `NGA.001`, `NGA.001.001`** (ISO3 plus dot-separated, zero-padded numbers). The old format (`NG001`, `NG001001`) is kept in the `adm1_srcid` and `adm2_srcid` columns. The capitals sheet still carries a third, older form (`NG01`, `NG0102`). The inference above (`NG001001` = Aba North) was right for the old format: `NGA.001.001` = `NG001001` = Aba North.
- **Counts confirmed:** 37 admin1 units (FCT is `NGA.015`, "Federal Capital Territory") and 774 admin2 units, all distinct.
- **Admin3 (wards) covers only three states:** 714 wards in Borno (310), Adamawa (226) and Yobe (178). The other 709 admin3 rows just repeat their LGA. **COD-AB is not a national ward source.** For wards elsewhere we'd need GRID3 (CC BY-SA) or the INEC list.
- **Duplicate LGA names confirmed:** Obi, Nasarawa, Bassa, Ifelodun, Irepodun and Surulere each appear in two states. Never key on the name.
- **Caveats from HDX:** Bakassi (`NG009005`) has no population in COD-PS (counted under Akpabuyo). Two Borno wards (Sagir, Wurge) aren't demarcated.
- **Consequence:** key `ref_geo` on the current `NGA.001.001` format and put the old `NG001001` in `ref_geo_alias`, because most third-party datasets still use it ([subnational-sources.md](subnational-sources.md)).

## Q2. GRID3 Nigeria: LGA and ward boundaries, settlements, health facilities, POIs; licence

### Takeaway
GRID3 NGA publishes operational wards (v4.0, Oct 2026), operational LGA and state boundaries (Dec 2020), settlement extents (v4.1, Aug 2026), settlement names, health facilities (v4.0, Oct 2026), roads, travel time, and a displacement dataset. The ward and settlement releases checked are **CC BY-SA 4.0** (share-alike), not CC BY 4.0. That matters for a commercial database. The markets and POI licences could not be confirmed.

### Cited Findings
- grid3.org Nigeria data page lists: Operational Wards v4.0 (Oct 2026); Operational LGA Boundaries (Dec 2020); Operational State Boundaries (Dec 2020); Settlement Extents v4.1 (Aug 2026); Settlement Names (Sep 2020); Health Facilities v4.0 (Oct 2026); Roads v1.0 (Oct 2025); Travel Time Friction Surface v1.0 (Oct 2025); Spatially Integrated Displacement Datasets v1.0 (Jun 2026); Population v3.0 (Aug 2025). "Coming soon": updated wards, health facilities, population. The page states no licence. Downloads are on data.grid3.org. — [GRID3 Geospatial data Nigeria](https://grid3.org/?p=9343)
- Operational Wards v3.0 is CC BY-SA 4.0 (GeoPackage). — [CIESIN news: Nigeria Operational Wards v3.0](https://ciesin.columbia.edu/news/nigeria-operational-wards-v30-now-available) (search snippet)
- Wards v1.0 Academic Commons record links CC BY-SA 4.0 legal code. — [Columbia Academic Commons](https://academiccommons.columbia.edu/doi/10.7916/2pfj-hq78)
- Settlement Extents v4.0 is CC BY-SA 4.0. — [CIESIN news: Settlement Extents v4.0](https://ciesin.columbia.edu/news/new-data-release-grid3-nigeria-settlement-extents-v40)
- Wards v2.0 release note: the data is "operational in nature and should not be considered authoritative". — [CIESIN news: Wards v2.0](https://ciesin.columbia.edu/news/new-data-release-grid3-nga-operational-wards-v20)
- WorldPop NGA population products use GRID3 ward and LGA boundaries and are CC BY 4.0. The README says these "are not official boundaries". This may be the source of the CC BY 4.0 confusion. — [WorldPop NGA population v2.0 README](https://data.worldpop.org/repo/wopr/NGA/population/v2.0/NGA_population_v2_0_README.pdf)
- GRID3 Nigeria POI collection includes health facilities, schools, industrial areas, water points and **markets**. The state "Markets" datasets on openAFRICA (e.g. Imo, Kogi, Enugu) show a blank licence field. — [openAFRICA Imo Markets](https://open.africa/dataset/imo-markets); [openAFRICA GRID3 Nigeria org](https://openafrica.net/organization/about/grid-3-nigeria); [UNSD blog on GRID3 Nigeria](https://unstats.un.org/unsd/undataforum/blog/grid3-nigeria-using-geospatial-infrastructure-in-support-of-decision-making/)
- In 2020 the Government of Nigeria (NASRDA-linked) took over operation of the GRID3 Nigeria data and portal, so licensing of older POI layers may now sit with the government. — [eHealth Africa GRID3 page](https://ehealthafrica.org/grid-3) (search snippet)

### Inferences
- CC BY-SA 4.0 allows commercial use. However, adapted material, such as a ward table merged with or edited inside ABIN's own geography, must be shared under BY-SA if distributed. Safe pattern: keep GRID3 wards as a separate, unmodified reference layer. Store only ABIN's own foreign keys to ward IDs. Do not redistribute an edited ward layer. If ABIN only uses it internally to geocode records and publishes aggregates, share-alike is unlikely to be triggered. That is not legal advice; confirm with counsel.
- GRID3 boundaries are "operational", not gazetted. They are good for analytics and should not be shown as legal boundaries.
- GRID3 health-facility v4.0 is likely the same CC BY-SA 4.0 family. Unverified.

### Gaps
- I could not read the licence for wards v4.0, health facilities v4.0 and settlement extents v4.1 on data.grid3.org.
- The licence for GRID3 markets/POI layers is unknown (blank on openAFRICA).
- I could not confirm whether GRID3 wards carry ward codes that match INEC RA codes.

## Q3. INEC, NBS, NPC, OSGOF codes: do official numeric LGA codes exist and are they reusable?

### Takeaway
Several numeric schemes exist, and they do not match each other. INEC uses SS/LL/WW/PPP for state/LGA/registration area (ward)/polling unit. LGA codes restart at 01 in each state and are ordered alphabetically. NPC census EA codes are 8 digits: SS LL EEEE. CBN has its own state and LG code list (e.g. Abia = 23, Aba North = 23.01). None of these is published under an explicit open licence. None has an official crosswalk to OCHA P-codes.

### Cited Findings
- INEC polling unit code format: State/LGA/Ward(RA)/PU, e.g. 01/02/03/004. The 2-digit state code is the state of registration, then a 2-digit LGA, a 2-digit RA/ward and a 3-digit PU. — [INEC polling units page](https://www.inecnigeria.org/polling-units/)
- INEC labels the third level "Registration Area (RA)". Examples: "ABIA 01 ABA NORTH 01 EZIAMA 01"; PU 01-08-08-004. — [INEC PVC collection centres, ward level](https://inecnigeria.org/wp-content/uploads/2023/01/PVC-Collection-centers-for-Ward-level-1.pdf); [INEC PUs for mock accreditation](https://inecnigeria.org/wp-content/uploads/2023/01/PUs-For-Mock-Accreditation-4.pdf)
- INEC LGA codes restart per state (Lagos: Agege = 01; Enugu: Aninri = 01). The 2015 directories may be out of date after the 2021 PU expansion. — [INEC PU Directory Lagos 2015](https://inecnigeria.org/wp-content/uploads/2019/02/PU_Directory_Revised_January_2015_Lagos.pdf); [INEC PU Directory Enugu 2015](https://inecnigeria.org/wp-content/uploads/2019/02/PU_Directory_Revised_January_2015_Enugu.pdf); [INEC RA/LGA analysis nationwide](https://inecnigeria.org/wp-content/uploads/2019/02/RA-LGA-ANALYSIS-NATIONWIDE.pdf)
- NPC 2006 census EA code: 8 digits (2 state, 2 LGA, 4 EA). Example: Badagry, Lagos = 36010289. Lagos = 36 in that scheme, which differs from INEC's alphabetical numbering. 662,529 EAs were demarcated. NPopC holds about 600,000 EA maps. — [NWILO UN-GGIM 2014 presentation (search snippet)](https://ggim.un.org/meetings/2014-IGSI_Beijing/documents/06_Nigeria_NWILO_FINAL_UN_PAPER_PRESENTATION.pdf)
- A 2014 UN-GGIM paper says state and LGA codes were redefined with an interval of ten to leave room for new states and LGAs. — same source (snippet)
- CBN "State and LG Codes" (2014): Abia = 23, Aba-North = 23.01. — [CBN State and LG Codes PDF](https://www.cbn.gov.ng/Out/2014/OFISD/State%20and%20LG%20Codes.pdf) (search snippet; PDF not parsed)
- NBS survey microdata use their own LGA codes. One World Bank dataset has an LGA variable range of 24-774, which is a sequential national scheme. — [World Bank Microdata catalog 433](https://microdata.worldbank.org/catalog/433/variable/V4); [NBS NADA catalog](https://nigerianstat.gov.ng/nada/index.php/catalog/70/datafile/F1/V3)
- LGA counts conflict: one source says 775 and others say 774. 774 is the constitutional count (1999 Constitution, First Schedule). — [DHS user forum](https://userforum.dhsprogram.com/pdf.php?th=1432)

### Inferences
- There is no single, openly licensed "official LGA code". ABIN should use OCHA P-codes as the primary key, because they are stable, CC BY IGO, and link to boundaries. Store INEC (SS-LL-RA), NPC/NBS and CBN codes as alias columns in a crosswalk table. INEC codes are useful for ward (RA) matching, because INEC has about 8,809 RAs nationally (figure from memory, not verified here).
- INEC, NBS and CBN documents are Nigerian government works with no stated open licence. Facts such as code numbers are generally not copyrightable, but bulk copying a compiled list carries some risk. Treat them as reference identifiers only and record the source and date.
- OSGOF is the statutory boundary authority. It does not appear to publish an open code list; its data reaches the public through the COD-AB.

### Gaps
- I could not read the CBN and NWILO PDFs (no PDF text extraction tool), so the full CBN state numbering and FCT handling are unverified.
- No published official crosswalk exists between P-codes and INEC, NPC or NBS codes.
- I found no NBS geographic classification standard document.

## Q4. ISO 3166-2:NG scope

### Takeaway
ISO 3166-2:NG covers only the first level: 36 states plus NG-FC (capital territory), 37 codes in all. It has no LGA codes.

### Cited Findings
- ISO 3166-2:NG lists 36 states and 1 capital territory. The FCT is NG-FC, "Abuja Federal Capital Territory", category "capital territory". — [Wikipedia ISO 3166-2:NG](https://en.wikipedia.org/wiki/ISO_3166-2:NG)
- Alternative FCT names: "Abuja", "FCT", "FCT-Abuja". — [Marefa ISO 3166 data module](https://www.marefa.org/%D9%88%D8%AD%D8%AF%D8%A9:ISO_3166/data/NG)
- Statoids gives LGA-level non-ISO codes such as NG.AB.AN for Aba North. These are a private scheme. — [Statoids Nigeria LGAs](https://statoids.com/yng.html)

### Inferences
- Use ISO 3166-2 (e.g. NG-LA, NG-KN, NG-FC) as the state-level public code in APIs, mapped 1:1 to P-code admin1.
- Six geopolitical zones are not in ISO, COD or any statute. They are a political convention. ABIN should keep its own zone table (NC, NE, NW, SE, SS, SW) mapping 37 states, with FCT usually placed in North Central.

### Gaps
- I did not check the iso.org OBP directly. A Wikipedia mirror is the source for the table.

## Q5. Name variants and crosswalks

### Takeaway
Spellings differ across sources: FCT naming, AMAC vs Abuja Municipal, hyphens, "Ifelodun" duplicates in Kwara and Osun, "Obi" and "Surulere" duplicates, and others. No official crosswalk exists, so ABIN must build and own an alias table.

### Cited Findings
- FCT variants: "Abuja Federal Capital Territory" (ISO), "FCT", "FCT-Abuja", "Abuja". — [Marefa ISO module](https://www.marefa.org/%D9%88%D8%AD%D8%AF%D8%A9:ISO_3166/data/NG); [NGA GeoNames NG-FC](https://geonames.nga.mil/geon-ags/rest/services/RESEARCH/GIS_OUTPUT/MapServer/0/2661303/htmlPopup?f=html)
- CBN writes "Aba-North" (hyphenated). INEC writes "ABA NORTH". — [CBN codes](https://www.cbn.gov.ng/Out/2014/OFISD/State%20and%20LG%20Codes.pdf); [INEC PVC list](https://inecnigeria.org/wp-content/uploads/2023/01/PVC-Collection-centers-for-Ward-level-1.pdf)
- The UK toponymic factfile for Nigeria (2016) covers naming conventions. — [UK PCGN Nigeria Toponymic factfile 2016](https://assets.publishing.service.gov.uk/media/5f9c1f7d8fa8f57f399e038c/Nigeria_Toponymic_factfile_updated_-2016.pdf)

### Inferences
- Known quirks, mostly from domain knowledge and unverified here: "Abuja Municipal" / "AMAC" / "Municipal Area Council"; duplicate LGA names across states (Surulere in Lagos and Oyo; Ifelodun in Kwara and Osun; Obi in Benue and Nasarawa; Irepodun in Kwara and Osun; Bassa in Kogi and Plateau; Nasarawa LGA in Kano and Nasarawa states); spelling variants (Ado-Odo/Ota vs Ado Odo-Ota; Ibadan North-East; Shomolu vs Somolu; Eti-Osa vs Eti Osa; Oshodi-Isolo; Kaura Namoda vs Kaura-Namoda). Rule: LGA names are never unique keys. Always key on (state, LGA) or the P-code.
- Recommended model: `geo_unit(pcode PK, level, parent_pcode, iso_3166_2 nullable, name_canonical)` plus `geo_alias(pcode, source{OCHA,GRID3,INEC,NBS,NPC,CBN,OSM}, code, name, valid_from, valid_to)`.

### Gaps
- I found no published crosswalk (P-code to INEC/NBS/NPC) to reuse.

## Q6. Markets and commercial clusters (Computer Village, Ariaria, Kantin Kwari): GRID3 POIs or OSM?

### Takeaway
GRID3 has state "Markets" POI layers, but their licence is unclear. OSM has named markets, but they are ODbL: a derivative database extracted from OSM must stay ODbL, while produced works such as maps and aggregates can use any licence. ABIN's curated list of commercial clusters is best built in-house, with OSM or GRID3 used only to locate points and kept as separate layers.

### Cited Findings
- OSM data licence: Open Data Commons Open Database License (ODbL), held by the OpenStreetMap Foundation. Attribution: "© OpenStreetMap contributors", making clear the data is under ODbL. "If you alter or build upon our data, you may distribute the result only under the same license." — [OSM copyright](https://www.openstreetmap.org/copyright)
- OSMF Produced Work guideline: if a published result is intended for extracting the original data, it is a database, not a Produced Work. Images and maps are usually Produced Works and may be under any licence, with separate layers from incompatible sources allowed. Derived databases must be published under ODbL (ODbL s.4.6). — [OSMF Produced Work guideline](https://osmfoundation.org/wiki/Licence/Community_Guidelines/Produced_Work_-_Guideline)
- GRID3 Nigeria markets layers exist per state; the licence field is blank. — [openAFRICA Kogi Markets](https://open.africa/dataset/kogi-markets); [CSISS Edo Markets](https://cloud.csiss.gmu.edu/uddi/dataset/edo-markets)

### Inferences
- If ABIN copies OSM market polygons into its core table and exposes them through an API, that table becomes an ODbL derivative database. Keep OSM-derived geometry in a separate "collective" table, or digitise cluster boundaries itself.
- Recommendation: create a `commercial_cluster` table owned by ABIN, with a name, aliases, a centroid, the LGA P-code and the ward. Write it from field knowledge and partner data, and record the provenance of each row.

### Gaps
- I found no official government register of markets or commercial clusters.
- I could not verify GRID3 POI licence terms on data.grid3.org.
