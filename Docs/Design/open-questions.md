# Open questions

Questions that block or shape the plan, as of 2026-12-17. Answer in the **Answer** column, put your name and the date, then set **Status** to `answered`. Claude turns each answer into an entry in [decisions.md](decisions.md) and updates the plan.

**Who answers:**
- **You:** Isaac.
- **Co-founder.**
- **Lawyer:** see [../Legal/legal-open-items.md](../Legal/legal-open-items.md) for the detail.
- **Check:** facts Claude can research or measure.

**Status:** `open`, `asked`, `answered`, `checking`.

## When each question blocks us
| Before… | Questions |
|---|---|
| Any code is written | 5, 26–30 |
| Sign-up is built (task 4.2) | C1 follow-up: instant sign-up or a waitlist |
| Phase 1 goes public | 24 (terms of service and privacy policy) |
| Phase 1 has real value for lenders | 1–4, 8, 10, 12 |
| Any partner data arrives | 15–25 |

## A. The biggest gaps
**Gap 1: Phase 1 has almost no state- or LGA-level data.** World Bank data (the only GREEN source) is almost all national. State and LGA figures sit with NBS and CBN, which are AMBER until we have written permission. The `EXPERIMENTAL_PUBLIC` default index faces the same problem.

*Update 2026-12-17:* partly closed. Openly licensed state and LGA context exists: population, poverty, rainfall, buildings, prices (Q3). Business activity by state (state GDP, credit, MSME counts) still needs NBS and CBN permission (Q1), so Q1 is now the most important open question for Phase 1's value.

| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| 1 | Have the permission requests to NBS, CBN and CAC been sent? If not, who sends them, and by when? | Co-founder | | open |
| 2 | Does anyone on the team have a relationship at NBS, CBN or SMEDAN that could speed this up? It must not involve the founder who is a public servant (R-08). | Co-founder | | open |
| 3 | Research other state- or LGA-level sources with usable licences (HDX subnational, DHS, GRID3 counts, state open-data portals)? | Check | Found GREEN state/LGA sources for population, poverty, rainfall, vegetation, buildings and market prices. DHS is no-derivatives; Meta wealth and GDL HDI are non-commercial. No usable source for business activity by state. See [subnational-sources.md](../Research/notes/subnational-sources.md); plan task 2.8 (Claude, 2026-12-17). | answered |
| 4 | Until permission arrives, may Phase 1 show NBS and CBN figures as **links with citation only**, not as republished data? | Co-founder | | open |
| 5 | Please share the co-founder's new strategy document (mentioned in the 17 Dec voice note). | Co-founder | | open |

The six call questions are in the [voice-note analysis](../Research/cofounder-voice-note-2026-12-17.md#six-points-to-settle-on-the-call). Record their answers here too.

| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| C1 | Is Phase 1 open to any analyst (public sign-up or waitlist), or invite-only for lenders? Is it SME-focused or broad? | Co-founder | Open to any analyst, to get enough feedback (co-founder, 2026-12-17). → D-35. **Still open:** instant sign-up or a waitlist we approve in batches? SME-focused or broad? | answered (follow-up asked) |
| C2 | Will suppliers agree to their own share showing in published figures? This is the Moniepoint/OPay concentration problem. | Co-founder | Reply: integrating private data holders is part of the starting phase, and possible long term with negotiation, provided it doesn't breach the NDPA 2023 (co-founder, 2026-12-17). **Not yet answered:** whether a supplier's own share may show (that's a business-confidentiality question, not an NDPA one). Also asked: does "starting phase" mean provider data arrives in Phase 1? If so, Nigerian hosting and a lawyer's opinion come first (D-13). | asked again |
| C3 | Do we name data sources, or describe them only as "N licensed payment providers"? | Co-founder | Name them, for the confidence score (co-founder, 2026-12-17). → D-36, with payment providers named only where their agreement allows it. | answered |
| C4 | Do provider agreements cover lenders' **commercial** use, not only research? | Co-founder / Lawyer | Lenders pay for data they use commercially (co-founder, 2026-12-17). → D-37. **Still open:** supplier agreements must also grant us the right to sell to lenders for commercial use. That goes into supplier talks and the lawyer's brief. | partly answered |
| C5 | Is looking up one specific business (KYB) in scope, and from which phase? | Co-founder | Co-founder asked for more detail (2026-12-17); explanation sent. | asked |
| C6 | Should users be able to ask questions in plain English (an AI query assistant)? If so, from which phase? | Co-founder | English → SQL → result is wanted, but first find out why tools like BigQuery keep SQL (co-founder, 2026-12-17). Comparison sent. → D-38 (proposed): decide after the SQL console ships. | answered in principle |

## B. Customers and product
| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| 6 | How many survey responses so far (G1 asks for 500)? How many interviews have been done? | Co-founder | | open |
| 7 | How many lenders have agreed to be design partners? What types: MFB, BNPL, commercial bank? | Co-founder | | open |
| 8 | What are the top 5 questions a credit officer would ask ABIN? | Co-founder | | open |
| 9 | How do lenders want to use it: Excel download, our website, or through an API into their loan software? If the API, which loan systems? | Co-founder | | open |
| 10 | Who defines the 45 sub-sectors (only the 12 sectors exist so far)? | Co-founder | | open |
| 11 | Which commercial clusters matter first, and how many? | Co-founder | | open |
| 12 | Pricing: what will lenders pay, when, and how (subscription, per lookup, annual)? In NGN or USD? | Co-founder | | open |
| 13 | How many years of history do lenders need? | Co-founder | | open |
| 14 | How fresh must the data be (quarterly macro? monthly merchant figures?) | Co-founder | | open |

## C. Data suppliers
| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| 15 | Which payment companies have been approached? Which are realistic for the first deal? | Co-founder | | open |
| 16 | What could a supplier actually give: fields, merchant categories (MCC or their own), location format, frequency? | Co-founder | | open |
| 17 | What do we pay suppliers (cash, revenue share, give-to-get), and starting when? This decides whether a payout ledger is needed in Phase 2. | Co-founder | | open |
| 18 | Would a supplier accept its own share being visible in a cell? (Same issue as C2.) | Co-founder | | open |
| 19 | Is any lender willing to share aggregated default figures, given the credit-reporting risk? | Co-founder | | open |

## D. Company and legal (details in [../Legal/legal-open-items.md](../Legal/legal-open-items.md))
| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| 20 | Is ABIN incorporated at CAC? What is the legal entity, who are the directors, and who signs contracts? | Co-founder | | open |
| 21 | Which founder is the public servant? Have their outside-business rules been checked in writing? | Co-founder | | open |
| 22 | Is a Nigerian lawyer engaged? | Co-founder | | open |
| 23 | Is a licensed DPCO lined up for the impact assessment (DPIA) before Phase 2? | Co-founder | | open |
| 24 | Who drafts the terms of service, privacy policy, design-partner agreement and supplier data agreement? | Co-founder / Lawyer | | open |
| 25 | Are the company's accounts (cloud, domain, GitHub, Cloudflare, email) in the company's name, each with two admins? | You / Co-founder | | open |

## E. Technical decisions for Isaac
| # | Question | Who | Answer | Status |
|---|---|---|---|---|
| 26 | Domain name: which one, is it registered, in whose name? `.ng` or `.com`? | You | | open |
| 27 | GitHub repo private (branch protection on a private repo needs a paid plan, about $4 per user a month) or public? Recommendation: private. | You | | open |
| 28 | Whose card pays for cloud and tools: the company's or a personal one? | You | | open |
| 29 | Buy hardware security keys (2 per person, about $50–60 each) before creating cloud accounts? | You | | open |
| 30 | OK to install Docker Desktop with WSL2 on your Windows machine? | You | | open |
| 31 | Do you want to review every PR closely and learn (recommended, and the rule says a person reads every change), or move faster with lighter reviews? | You | | open |
| 32 | How many hours a week can you give? The 12-week Phase 1 estimate assumes about 20 or more. | You | | open |
| 33 | Phase 1 alerts go to you alone. OK? What support hours do we promise design partners? | You | | open |
| 34 | Is there a hard date (investor meeting, demo, grant)? | You / Co-founder | | open |

## F. Facts to check
| # | Item | Who | Result | Status |
|---|---|---|---|---|
| 35 | Prices for every vendor in [architecture/10](architecture/10-hosting-and-scaling.md) | Check | | open |
| 36 | Measured latency from Lagos to Frankfurt and to London | Check (needs an account) | | open |
| 37 | OCHA P-code format; latest GRID3 licences | Check | P-codes are `NGA.001.001` in the 8 Dec 2026 release, with the old `NG001001` kept in `adm*_srcid`; 37 states and 774 LGAs confirmed; wards cover only 3 states ([geography-codes.md](../Research/notes/geography-codes.md) addendum). GRID3 wards v4.0 licence still not found (Claude, 2026-12-17). | answered (GRID3 part open) |
| 38 | The CBN payment-data localisation circular itself (we read only the FAQ) | Check | | open |
| 39 | Full text of the Credit Reporting Act 2017 and the Cybercrimes (Amendment) Act 2024 (we read summaries) | Check | | open |
| 40 | Shortlist for the identity provider (D-11) and secrets manager (D-27): price, DPA, data region, accessible login page | Check | | open |
