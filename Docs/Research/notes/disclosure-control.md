# Statistical disclosure control for ABIN aggregated merchant/POS statistics


## Q1. Minimum cell size thresholds and the reasoning behind k

### Takeaway
Magnitude tables, where values are summed from businesses, use a frequency floor of about 3 contributors as the bare minimum. The real protection comes from dominance or p% rules. Research-output checking uses a rule-of-thumb of 10 units, and quantiles need more: a median needs at least 10 contributors, quartiles at least 20. A floor of 10 to 20 merchants per cell for ABIN is a defensible engineering choice. I found no published payments-industry standard for it.

### Cited Findings
- ESSnet/Eurostat SDC Handbook, Sec 4.2.1, minimum frequency rule: a cell is unsafe if its frequency is below n. The usual choice is n = 3, and a larger n0 is used when a coalition of n0 − 2 respondents is assumed. The handbook says the (1,k) dominance rule plus a minimum frequency rule is "inadequate". — [Handbook on SDC, ch.4](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- The Eurostat-linked output-checking guideline gives a general rule-of-thumb of 10 units, with no group disclosure and no dominance. It classes percentiles, max and min as higher-risk outputs. — [Eurostat Output checking guidelines](https://cros.ec.europa.eu/system/files/2024-02/Output-checking-guidelines.pdf) (summary from search; I could not parse the PDF text)
- ABS DataLab safe-output training gives minimum contributors per statistic: Median 10, Quartiles 20, Deciles 50, Percentiles 500. The 95th percentile needs 100 contributors. The 99th percentile and the maximum are not clearable. — [ABS DataLab Safe Outputs, Dec 2025](https://www.abs.gov.au/system/files/documents/fe68dd15e7f2602dfa4e38fb6522172c/DataLab%20Safe%20Researcher%20Virtual%20Training_Pt3_Safe%20Outputs_Dec%202025.pdf)
- Opportunity Atlas suppressed cells with fewer than 20 children and added noise inversely proportional to sample size. — [Chetty et al., NBER w25147](https://www.nber.org/papers/w25147.pdf)
- The Opportunity Insights Economic Tracker protects data in three ways. It reports changes relative to January 2020 instead of levels, withholds small-group figures, and combines data from several companies. — [NBER w27431 rev2](https://www.nber.org/system/files/working_papers/w27431/revisions/w27431.rev2.pdf) (via search summary; the PDF returned 403)
- Chetty and Friedman argue that suppressing cells below a size threshold can still reveal individual information. They propose noise scaled to the statistic's maximum sensitivity instead, which carries no formal DP guarantee. — [Chetty & Friedman, JPC](https://journalprivacyconfidentiality.org/index.php/jpc/article/download/716/688/1167); [NBER w25626](https://www.nber.org/system/files/working_papers/w25626/w25626.pdf)
- A Mastercard-related patent describes a compliance rule for anonymised aggregated merchant spending reports: a peer group of at least four participants, with no single participant carrying an outsized weight. The rest of the rule was cut off in the snippet. — [USPTO 11991245](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11991245)
- Instacart's data clean room requires at least 100 users per analysis result in its standard template. This is a different, non-payments context. — [Instacart docs](https://docs.instacart.com/data_hub/privacy_protection)
- **US policy change:** Department of Commerce order DAO 216-26 (June 2026) allows only coarsening and suppression for new Census products. It bans noise infusion and names coarsening as the preferred method. "Most of our economic indicators are protected by suppression." County Business Patterns, which used noise infusion from 2007, is "exploring alternatives". Full transition is due by 2029. — [Census Director blog, Aug 2026](https://www.census.gov/newsroom/blogs/director/2026/08/understanding-the-new-disclosure-avoidance-policy.html); [SUSB glossary](https://www.census.gov/programs-surveys/susb/about/glossary.html)

### Inferences
- The reasoning behind k follows from the attacks it blocks:
  - k ≥ 3 stops one of two contributors from subtracting itself to learn the other.
  - Larger k guards against coalitions, where k − 2 colluders can learn one victim. It also covers group disclosure, where every member shares a trait, and quantile disclosure, where the median is an actual merchant's value.
  - The ABS figures of 10 for a median and 20 for quartiles track how many observations sit between adjacent quantiles.
- Suggested ABIN defaults:
  - At least 10 distinct merchants for counts, sums and means.
  - At least 20 merchants for p25, median and p75.
  - At least 3 distinct data suppliers (processors) per cell.
  - The dominance and p% rules below on top of these floors.
- Coarsening is now the US statistical system's preferred method. This supports a design that releases fewer, coarser cells (state, or LGA cluster, by quarter) instead of fine cells protected by noise.

### Gaps
- I found no published thresholds for Visa or Mastercard SpendingPulse, Enigma, or the exact current Opportunity Insights tracker thresholds. The tracker paper was blocked (403).
- I could not retrieve ONS or UK SDC-for-outputs text on percentiles, such as the "N observations either side" rule.

## Q2. Dominance rules: (n,k), p% and pq, applied to merchants and to suppliers

### Takeaway
Order the contributions in a cell as x1 ≥ x2 ≥ … ≥ xN, with total X.
- (n,k) rule: the cell is unsafe if x1 + … + xn > (k/100)·X.
- p% rule: the cell is unsafe if X − x1 − x2 < (p/100)·x1.

The handbook recommends the p% rule. Apply it twice: once with merchants as contributors, and once with each data supplier's summed contribution as a "holding". Keep the parameters confidential.

### Cited Findings
- Formulas, ESSnet Handbook Sec 4.2.1, Table 4.2:
  - (n,k): unsafe if Σ_{i≤n} x_i > (k/100)·X (Eq 4.1).
  - p%: unsafe if X − x2 − x1 < (p/100)·x1 (Eq 4.2). The coalition generalisation is X − x_n − … − x1 < (p/100)·x1.
  - (p,q) prior-posterior rule: unsafe if X_R < (p/q)·x1, where X_R = Σ_{i>2} x_i. This is equivalent to a p% rule with p* = 100p/q.
  - The (2,k) rule and the p% rule are preferred, and the p% rule is recommended over (2,k).
  - Conversion: k = 100·100/(100+p). Examples: (2,80) ↔ p = 25; (2,95) ↔ p ≈ 5.26.
  - "It is absolutely essential" to keep concentration-rule parameters confidential.
  - Negative contributions break these rules, so use adjusted p_f = p/f.
  - [Handbook ch.4](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- Holdings: contributions from one company must be combined into a single contribution before the rules run. τ-ARGUS supports this through its holding option. — [Handbook ch.4](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- Upper protection levels (Table 4.4) give the minimum uncertainty a suppressed cell needs:
  - p%: (p/100)·x1 − (X − x1 − x2)
  - (n,k): (100/k)·Σ_{i≤n} x_i − X
  - [Handbook ch.4](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- US agency practice: one agency's (n,k) = (1, 0.6) means a respondent must be under 60% of a published total unless it gives written permission. NASS uses the p% rule with no coalitions, which automatically suppresses any cell with one or two reporters. — [FCSM SPWP22 rev](https://apps.bea.gov/icsp/fcsm/assets/docs/SPWP22_rev.pdf) (via search summary)
- Antitrust background: the 1996 DOJ/FTC "safety zone" for competitor information exchange was withdrawn by DOJ on 3 Feb 2023 and by the FTC on 14 Jul 2023. Its conditions included third-party management and data more than 3 months old. — [Baker McKenzie](https://insightplus.bakermckenzie.com/bm/antitrust-competition_1/united-states-doj-withdraws-safety-zones-for-information-exchanges); [Winston](https://www.winston.com/en/blogs-and-podcasts/competition-corner/no-more-antitrust-safety-zones-part-ii-ftc-follows-dojs-withdrawal-of-antitrust-policy-statements-in-health-care)

### Inferences
- Merchant level: run the p% rule with p = 10 to 15 on monthly POS inflow per merchant, grouping a merchant's multiple terminals or accounts across processors into one holding. As a cross-check, run (2,85), which corresponds to p ≈ 17.6.
- Supplier level (processor share): treat each processor's summed cell value as a contributor.
  - Suppress if any one supplier is more than 50 to 60% of the cell, in line with the (1,60) style.
  - Suppress if supplier p% fails, so that no processor can subtract itself and estimate a rival's volume.
  - Require at least 3 suppliers.
  - This is the market-share leak that matters commercially and competitively.
- Store contributor IDs, both merchant and supplier, at row level so that both rule passes can run in DuckDB before publication.

### Gaps
- I could not verify the 1996 Statement 6 numeric conditions, often cited as at least 5 providers and no provider over 25% weighted. Confirm against the original text before relying on them.
- I found no Nigeria-specific (CBN or NBS) SDC parameter guidance.

## Q3. Secondary (complementary) suppression in hierarchies (LGA → state)

### Takeaway
Once a cell is suppressed, the linear relations in the table (LGA cells sum to the state total) let users bound or recover it. Complementary suppressions must be chosen so the feasibility interval of each sensitive cell covers its protection level. Tools solve this as a linear or integer optimisation. For a small team, coarsening plus a conservative rule is simpler: publish only state totals, or force at least two suppressions per row and column.

### Cited Findings
- The feasibility interval of a suppressed cell is derived from the table's linear relations by linear programming. Secondary suppression must make it wide enough to meet the protection level. — [Handbook 4.2.2](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- Minimum standards:
  - PS1: no exact disclosure from subtables considered separately.
  - PS2: two suppressed singletons in one row or column (different respondents) is invalid.
  - Algorithms: Modular (Fischetti/Salazar-González) meets PS1* and PS2. Hypercube meets PS1* and PS2*. Hyper0 meets PS1 and PS2*.
  - Linked tables are handled by "backtracking", which is "not global".
  - Cost functions can be unity, number of contributors, or cell value, with a λ transform.
  - [Handbook 4.3](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- Two singletons, or the same respondent appearing in several cells, can still be disclosed even when the minimum frequency rule passes. — [Handbook 4.2.2](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)

### Inferences
- Rule for ABIN:
  1. Publish the hierarchy (LGA, state, national) × sector × quarter as one linked table set.
  2. Run primary rules, then secondary suppression with sdcTable (R) or τ-ARGUS (Modular or Hypercube) across the whole set at once.
  3. Never publish a parent total together with all but one child.
  4. Freeze each quarter's suppression pattern so later releases or revisions cannot difference against it.
- Medians and percentiles are not additive, so they don't create subtraction attacks along the hierarchy. Counts of merchants and sums published next to them do, and they still need secondary suppression.

### Gaps
- I found no native Python secondary-suppression solver of production quality. sdcTable is R and τ-ARGUS is Java/Windows; Python options were not verified.

## Q4. Percentiles (p25, median, p75) on small groups

### Takeaway
Quantiles are classed as unsafe by default because a reported median is usually one merchant's actual value. Safe practice combines:
- Higher minimum counts: median at least 10, quartiles at least 20.
- Never releasing min, max or extreme percentiles.
- Rounding or coarsening the reported value.
- Optionally, interpolated or averaged-around-the-quantile values, or DP quantiles.

### Cited Findings
- Position statistics (median, quartiles) are classed as unsafe, like max and min, while regression coefficients are safe. — [SACRO guide to output checking](https://zenodo.org/records/10282526/files/The%20SACRO%20guide%20to%20statistical%20output%20checking.pdf) (via search summary)
- ABS minimum contributors: median 10, quartiles 20, deciles 50. The 99th percentile and max are not clearable. — [ABS DataLab](https://www.abs.gov.au/system/files/documents/fe68dd15e7f2602dfa4e38fb6522172c/DataLab%20Safe%20Researcher%20Virtual%20Training_Pt3_Safe%20Outputs_Dec%202025.pdf)
- Max and min are not released because they refer to a single unit. — [Eurostat output checking guidelines](https://cros.ec.europa.eu/system/files/2024-02/Output-checking-guidelines.pdf) (via search summary)

### Inferences
These are ABIN recommendations derived from the sources above, not cited standards:
- Require at least 20 merchants and at least 3 suppliers for any p25, median or p75 cell. Also require that no single supplier contributes more than 50% of the merchants in the cell.
- Report each quantile as the average of the k = 3 to 5 merchant values nearest the quantile, or with linear interpolation. Then round to 2 significant figures, or to a fixed ₦ band such as the nearest ₦10,000 or ₦100,000 by magnitude.
- Never publish min, max or p95+. Optionally top-code or winsorise inputs at p99 before computing means.
- Prefer indexed or relative measures, for example change versus a base quarter (the Opportunity Insights approach), over levels where possible.
- Reported quantiles must not equal an actual merchant's value.

### Gaps
- I found no authoritative source specifying the "k values either side of the median" rule. The UK SDC Handbook for outputs, which has a percentiles section, was not retrieved.

## Q5. Interactive SQL/API: tracker and differencing attacks

### Takeaway
Query-set-size restriction alone is broken: the 1979 tracker attack defeats it cheaply. For a small team, the defensible order of preference is:
1. Serve only pre-computed, pre-checked views, with no free SQL.
2. If ad-hoc queries are needed, use a fixed-hierarchy query builder over pre-protected cubes with consistent suppression and rounding.
3. Only then consider formal DP (OpenDP or Tumult) with a per-user or global privacy budget.

### Cited Findings
- Denning, Denning and Schwartz (1979) show that query-set-size control is "often easily subverted (even for k near N/2)" by a "tracker". The tracker pads the target's query set into the allowed range and recovers it by differencing. "Compromise is straightforward and cheap." Schlörer showed trackers work even when the system refuses small query sets. — [Denning et al., The Tracker](https://faculty.nps.edu/dedennin/publications/TrackerThreat.pdf); [Denning, random-sample queries](https://faculty.nps.edu/dedennin/publications/RandomSampleQueries.pdf)
- Countermeasures in the literature include overlap control, random-sample queries, and query restriction combined with additive noise or masking. Duncan and Mukherjee argue that restriction plus masking beats either one alone. — [Duncan & Mukherjee, CMU](https://kilthub.cmu.edu/articles/journal_contribution/Optimal_Disclosure_Limitation_Strategy_in_Statistical_Databases_Deterring_Tracker_Attacks_Through_Additive_Noise/6471761/1)
- Collusion attacks can get around per-user query limits. This is one reason DP replaced query restriction in many settings. — [arXiv 1812.09204](https://arxiv.org/pdf/1812.09204)
- Tumult Core provides end-to-end privacy guarantees, which the Google DP building-block libraries and PipelineDP lack. OpenDP and Tumult share an architectural lineage. Tumult Analytics is now part of the OpenDP project. — [Tumult Analytics paper](https://arxiv.org/pdf/2212.04133); [GovTech SG DP guide](https://public.practice.gto.tech.gov.sg/data/content/publications/differential-privacy/chapters/tools-and-deployment/)
- A USENIX SOUPS 2024 usability study found DP tools "moderately support" practitioners' DP understanding and implementation. — [Ngong et al.](https://usenix.org/system/files/soups2024-ngong.pdf)
- US policy context: DAO 216-26 bans noise infusion for new Census products and keeps only coarsening and suppression. This means DP-noised official statistics are out of favour at the US Census as of 2026. — [Census blog](https://www.census.gov/newsroom/blogs/director/2026/08/understanding-the-new-disclosure-avoidance-policy.html)

### Inferences
These are ABIN recommendations derived from the sources above, not cited standards:
- **Phase 1:** No free SQL. The API returns only rows from a published, SDC-checked cube table. Suppressed cells return null with a flag. Filters are limited to the published dimensions (geo level, sector, quarter), so there are no arbitrary predicates and no merchant-level attributes as filters.
- **Later:** Add a custom-query builder that runs primary and secondary rules at request time. It must:
  - Persist every released cell.
  - Check new requests against previously released cells for differencing (query auditing).
  - Use deterministic rounding keyed on the cell definition, so repeated queries return the same value and averaging the noise away doesn't work.
  - Rate-limit and log per partner.
- DP, through OpenDP or Tumult, makes sense only if ABIN opens truly ad-hoc analysis. It needs:
  - A privacy unit of merchant (and supplier).
  - Clipping bounds on monthly inflow.
  - A per-partner, per-quarter ε budget.
  - Acceptance of accuracy loss on small LGAs.

### Gaps
- I found no practitioner benchmark of DP accuracy for quantiles at LGA-scale group sizes.

## Q6. Open-source tools and fit with a Python/DuckDB stack

### Takeaway
- The mature SDC tools are R (sdcMicro for microdata, sdcTable for tables) and τ-ARGUS (Java/Windows GUI and batch).
- The DP libraries are Python-native. OpenDP uses Polars LazyFrames, and Tumult Analytics uses Spark.
- For DuckDB, a pragmatic approach:
  - Implement the primary rules (frequency, p%, supplier dominance) in SQL or Python.
  - Run secondary suppression in batch through sdcTable or τ-ARGUS.
  - Bring in OpenDP (via Polars) only if DP is adopted.

### Cited Findings
- OpenDP tabular API:
  - Install with `pip install 'opendp[polars]'`; it works on Polars LazyFrames such as `scan_parquet`.
  - `dp.Context.compositor(data, privacy_unit=dp.unit_of(contributions=…), privacy_loss=dp.loss_of(epsilon=…), split_evenly_over=…)` controls all access.
  - Parquet is recommended over CSV because CSV schema inference depends on the data.
  - [OpenDP docs](https://docs.opendp.org/en/stable/getting-started/tabular-data/index.html)
- τ-ARGUS implements holdings, protection levels and the Modular and Hypercube secondary suppression algorithms. — [Handbook ch.4](https://sdctools.github.io/HandbookSDC/04-magnitude-tabular-data.html)
- A TU Delft thesis compared Google DP and OpenDP on Count and Sum only. PyDP (the Google DP Python wrapper) blocked the full comparison. — [TU Delft](https://repository.tudelft.nl/file/File_3677d3ad-5be8-4e9c-a83a-cc1f0c89283b?preview=1)

### Inferences
- DuckDB can export to Parquet, which Polars and OpenDP read directly, so OpenDP is the best DP fit for the stack.
- Tumult Analytics needs Spark, which is heavy for a $50 to $300 per month budget.
- sdcTable can run in a scheduled R container on exported cube CSVs. It is the cheapest correct secondary suppression.

### Gaps
- I did not verify current sdcTable or τ-ARGUS release status, or any Python ports (for example, sdc-related packages on PyPI).
