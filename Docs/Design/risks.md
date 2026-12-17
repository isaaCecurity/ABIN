# Risk register

Likelihood and impact use L/M/H. Treatment is one of: accept, avoid, reduce, share, transfer. Review every risk by its date, and when anything material changes. Nothing here is legal advice.

| ID | Risk | L | I | Treatment | Owner | Review by |
|---|---|---|---|---|---|---|
| R-01 | **Credit reporting law.** Pooling lenders' default data could count as running a credit bureau without a licence (Credit Reporting Act 2017 s.2). Lenders cannot share borrower data with us without consent (s.9(2)(a)). | M | H | **Avoid/reduce:** lenders send aggregates only, with at least 3 lenders and 10 loans per cell. A contract term states the data is non-personal. Get a lawyer's written opinion before any lender data arrives. Fallback: a licensed bureau computes the index. | Isaac | Before Phase 2 |
| R-02 | **Payment data held outside Nigeria.** The CBN rule from 1 Jan 2027 reaches us through our partners' contracts. | H if offshore | H | **Avoid:** host the restricted zone in Nigeria (D-13), including backups and logs. | Isaac | Before the first supplier contract |
| R-03 | **Transfers abroad under NDPA.** There is no adequacy list and no approved standard clauses, so personal data held offshore would rely on a weak legal basis. | M | H | **Avoid:** host the personal zone in Nigeria. Keep a transfer register ([data-map.md](data-map.md)). | Isaac | Phase 3 |
| R-04 | **NDPC classification.** We may be a data controller of "major importance", which brings registration, a DPO and annual audits. | M | M | **Reduce:** ask a lawyer or DPCO. Do the DPIA before Phase 2. | Isaac | Phase 2 start |
| R-05 | **Licences.** We might ingest or show AMBER or RED data (NBS, CBN, IMF, Comtrade) without permission. | M | H | **Avoid:** the licence gate in code refuses it ([licensing-log.md](licensing-log.md)). Send written permission requests. | Isaac | Monthly |
| R-06 | **Too few suppliers.** Fewer than 3 data suppliers means no Layer 3 cell can be published. | H | H | **Reduce:** start supplier talks now. Phase 1 value rests on Layers 1 and 2. | Co-founder | Monthly |
| R-07 | **Re-identification.** A merchant or supplier could be identified from published cells or through the SQL console (tracker or differencing attacks). | M | H | **Reduce:** disclosure control ([disclosure-control.md](disclosure-control.md)). The console reads suppressed tables only. Suppression patterns are frozen per period. | Isaac | Before Phase 2 publish |
| R-08 | **Founder capacity.** A founder is a public servant, so there is a conflict risk and a risk of misusing non-public information. | M | H | **Avoid:** confirm the outside-business rules in writing. That founder stays out of government data requests they could influence. | Founder concerned | Now |
| R-09 | **Free-tier cost.** Query costs could exceed the budget. | M | M | **Reduce:** quotas per key and per tenant, plus a cost alarm at the budget limit. | Isaac | Phase 3 |
| R-10 | **Bus factor.** The system is built by one person plus Claude. | H | M | **Reduce:** docs in the repo, infrastructure as code, a tested restore, a runbook. | Isaac | Quarterly |
| R-11 | **Geography mismatch.** Source LGA names and codes will not match OCHA P-codes. | H | M | **Reduce:** alias tables. Unresolved names fail the build. | Isaac | Phase 1 |
| R-12 | **Data quality.** Agencies publish inconsistent figures. | H | M | **Reduce:** show the source and a confidence score, never assert truth. Store each score's components. | Isaac | Ongoing |
| R-13 | **Cybercrime reporting.** Incidents must be reported within 72 hours (Cybercrimes Amendment Act 2024). Only the summary has been read. | L | M | **Reduce:** incident runbook. Read the Act itself. | Isaac | Phase 2 |
| R-14 | **FCCPC DEON scope.** Not applicable as long as ABIN neither lends nor takes a share of lending revenue (DEON reg 3(b)). | L | H | **Avoid:** no revenue tied to loans. Revisit if pricing changes. | Isaac | At each pricing change |
