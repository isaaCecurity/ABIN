# ABIN: open legal questions for counsel

**For:** a Nigerian lawyer advising ABIN, and the founders tracking the answers.
**Date:** 2026-12-17.
**Status:** every item is open.
**Important:** the founders and Claude wrote this from desk research. **It is not legal advice.** Each item states what we found, what our system design currently assumes, and the exact question we need answered. If the design assumption is wrong, we change the design. Supporting research is in [../Research/notes/](../Research/notes/), and the risk register is [../Design/risks.md](../Design/risks.md).

## 1. What ABIN is (background for counsel)
ABIN (African Business Identity Network) is an early-stage Nigerian start-up building a data platform about Nigerian businesses. Its first customers will be lenders (commercial banks, microfinance banks, B2B buy-now-pay-later lenders) and risk and research analysts. **ABIN does not lend money and does not intend to be a credit bureau.**

The product is planned in phases:

| Phase | What ABIN holds and publishes | Personal data? |
|---|---|---|
| 1 (now) | Public statistics, mainly World Bank CC BY 4.0 data on Nigeria, cleaned into one standard format and shown by sector and state. Accounts for customer staff (name, email). | Customer staff only |
| 2 | **Aggregated** merchant activity per Local Government Area × sector × period (for example median monthly POS inflow), computed from data sent by payment companies (for example Moniepoint, OPay). It may also include aggregated loan-default figures from lenders. Only aggregates are published, after statistical disclosure control (minimum counts, dominance rules). | Suppliers send pseudonymized merchant-level records; nothing personal is published |
| 3 | Look-ups of single businesses ("KYB") with the business's consent, including CAC data obtained per business through a licensed verification vendor. Sole proprietors (CAC "BN" registrations) are treated as personal data. | Yes |
| 4 | A marketplace where data holders list datasets and share revenue. | Depends |

**System design facts relevant to the law:**
- Phase 1 hosting is planned in the EU.
- From Phase 2, partner and personal data are hosted **in Nigeria** (Lagos, with backups in Abuja).
- Cloudflare (a global network) sits in front of the public website.
- Monitoring and error-reporting services are hosted abroad.

## 2. Summary table
| # | Issue | Law / regulator | Needed by | Priority |
|---|---|---|---|---|
| L-01 | Does an aggregated sector default index, or the Phase 3 business look-ups, make ABIN a credit bureau? | Credit Reporting Act 2017; CBN | Before any lender data (Phase 2) | **Critical** |
| L-02 | Our NDPA classification and duties: registration, DPO, audit, DPIA | NDPA 2023; GAID 2025; NDPC | Before Phase 1 launch (classification); before Phase 2 (DPIA) | **High** |
| L-03 | Lawful basis and transfer basis for Phase 1 data sent abroad | NDPA ss.41–43; GAID art. 45 | Before Phase 1 launch | **High** |
| L-04 | When are aggregated or pseudonymized merchant data no longer personal data? | NDPA; GAID | Before Phase 2 | **High** |
| L-05 | Does the CBN payment-data localisation circular bind ABIN, and may aggregates leave Nigeria? | CBN circular of 15 June 2026; NITDA Cloud Guideline 2026 | Before the first supplier contract | **Critical** |
| L-06 | Can payment companies lawfully share merchant data with ABIN, and for commercial (lending) use? | NDPA; BOFIA 2020; CBN rules; suppliers' own customer terms | Before Phase 2 | **Critical** |
| L-07 | Competition law: lenders and payment companies sharing data through ABIN | FCCPA 2018; FCCPC | Before Phase 2 | Medium |
| L-08 | Reusing public data: NBS, CBN, CAC, IMF, UN Comtrade, World Bank, OCHA, GRID3, OSM | Statistics Act 2007; Copyright Act 2022; licences | Before Phase 1 launch (sources we use) | **High** |
| L-09 | Confirm FCCPC digital-lending (DEON) rules don't apply to ABIN | FCCPC DEON Regulations 2025 | Before Phase 1 launch | Medium |
| L-10 | Liability when lenders rely on ABIN data; automated decisions | Contract; NDPA s.37 | Before Phase 1 launch | **High** |
| L-11 | Consent for single-business (KYB) look-ups; sole proprietors | NDPA ss.25–27; vendor terms | Before Phase 3 | Medium (later) |
| L-12 | Founder who is a public servant | Public Service Rules; Code of Conduct Bureau | **Now** | **High** |
| L-13 | Company basics: incorporation, founder agreement, IP assignment, trademark | CAMA 2020; Copyright Act 2022; Trade Marks Act | Before Phase 1 launch | **High** |
| L-14 | Contracts we need, and who drafts them | Contract; NDPA s.29 | Before Phase 1 launch (first set) | **High** |
| L-15 | Incident and breach reporting duties | NDPA s.40; GAID art. 33; Cybercrimes (Amendment) Act 2024 | Before Phase 1 launch | Medium |
| L-16 | An AI "ask in plain English" feature, if adopted | NDPA (processors, transfers) | If and when adopted | Low |
| L-17 | Tax: company registration, VAT on digital services, paying suppliers | FIRS / accountant | Before first invoice | Medium (accountant, not lawyer) |

## 3. Issues in detail

### L-01. Credit reporting (critical)
- **What we found:** the Credit Reporting Act 2017 s.2 requires a CBN licence to operate a credit bureau. Commentary describes a bureau as keeping a database of credit information on **identifiable** borrowers and issuing reports on them. "Data subject" covers companies as well as individuals. Lenders may share credit information without consent **only with licensed bureaus** (s.9(2)(a)). Data received from a bureau may not be passed to third parties without written consent (s.9(2)(c)). Bureau licensing guidelines date from 2008/2013, and minimum capital is reportedly about ₦500m (not verified from a CBN source). We could not read the Act's full text; our notes rely on 2017–2018 law-firm commentary.
- **What our design assumes:**
  - lenders send ABIN only **pre-aggregated** figures (per LGA × sector × period: loan count, default count, amounts), never borrower identities, BVNs or account numbers;
  - a cell is published only with at least 3 lenders and at least 10 loans;
  - each lender warrants in its contract that the data is non-personal aggregate business data;
  - until counsel confirms this is lawful, the field is held as `LEGAL_UNCONFIRMED` and never served.
- **Questions for counsel:**
  1. Is receiving and publishing *aggregated* default figures "credit reporting" or "operating a credit bureau" under the Act?
  2. May lenders send such aggregates to ABIN without borrower consent, given s.9?
  3. Do Phase 3 single-business look-ups combining CAC data, payment activity and performance indicators amount to a "credit report"? Under what conditions would they not?
  4. Is partnering with a licensed bureau (CRC, FirstCentral, CreditRegistry) to compute the index the safer route? What would that contract need?
  5. Is an informal enquiry to CBN advisable?
- **Source:** [credit-reporting-law.md](../Research/notes/credit-reporting-law.md).

### L-02. NDPA classification and duties
- **What we found:**
  - GAID 2025 schedule 7 treats fintechs, and anyone processing data of over 5,000 people in six months, as "major importance". Duties: register with NDPC (s.44), appoint a DPO (s.32), file an annual compliance audit through a licensed DPCO (GAID art. 10).
  - A DPIA is required before processing for scoring, automated decisions, financial services on digital devices, and transfers abroad (s.28; GAID art. 28).
  - GAID lists reliance on foreign cloud and heavy cross-border data flows as factors in the classification.
- **What our design assumes:** Phase 1 (customer staff accounts only) is low-volume. Phases 2–3 probably make ABIN a controller of major importance. We plan a DPIA through a licensed DPCO before Phase 2.
- **Questions for counsel:**
  1. At Phase 1 scale, must ABIN register with NDPC, and at what level?
  2. When does registration become mandatory as we grow?
  3. In Phase 2, is ABIN a controller, a joint controller with each supplier, or a processor for the suppliers?
  4. Must the DPO be an employee, or can it be outsourced?
  5. Which DPCO do you recommend?

### L-03. Phase 1 transfers abroad
- **What we found:** GAID art. 45 and schedule 5 allow transfers on an adequacy decision, an NDPC-approved instrument (standard contractual clauses must be approved), or listed bases (consent with an understanding of the risks; contract with the data subject; legal claims; vital or public interest). We found no published adequacy list and no approved clause template. Commentary treats foreign cloud hosting as a transfer. GAID's consent article may also require consent before any transfer to a country without adequacy; we couldn't reconcile this with schedule 5.
- **What would go abroad in Phase 1:**
  - customer staff names and emails (EU hosting, and the identity provider's region);
  - IP addresses and request contents (Cloudflare);
  - logs and error reports (Grafana Cloud, Sentry).

  See the transfer register in [../Design/data-map.md](../Design/data-map.md).
- **Questions for counsel:**
  1. Which basis should we rely on for each of these transfers?
  2. Is "necessary for the contract with the data subject" available, given the data subject is an employee of our customer, not our customer itself?
  3. Is clear consent at sign-up workable?
  4. What must we document?
  5. Would hosting Phase 1 in Nigeria remove enough risk to be worth the higher operating effort?

### L-04. When are merchant data "anonymous"?
- **What our design assumes:**
  - suppliers send merchant records **pseudonymized** (salted hash IDs, no names, phones, BVNs or accounts);
  - ABIN publishes only cells that pass minimum-count and dominance rules ([../Design/disclosure-control.md](../Design/disclosure-control.md));
  - sole proprietors' business data is treated as personal data.
- **Questions for counsel:**
  1. Are pseudonymized merchant records still personal data in ABIN's hands, given that most Nigerian merchants are individuals or sole proprietors? (We assume yes.)
  2. What standard does NDPA/NDPC apply for data to count as anonymous, so that our published aggregates fall outside NDPA?
  3. Does NDPC have any guidance on statistical disclosure control?

### L-05. CBN payment-data localisation (critical)
- **What we found:** from a CBN circular of 15 June 2026, as described in its FAQ of 4 Nov 2026 (**we have not read the circular itself**), payment transaction data of regulated institutions must be processed, stored and backed up in Nigeria from 1 Jan 2027, with no phase-in. This covers warehouses, reporting databases, backups, DR and logs. Third parties may host the data under the regulated institution's accountability, with contract terms and audit rights. FAQ Q17 suggests a pattern of processing in Nigeria and sending only outputs abroad. NITDA's National Cloud Computing Guideline 2026 (in force 1 Jan 2027) classes payment and regulated-sector data as Level 3 (in-country).
- **What our design assumes:**
  - all supplier data, including logs and backups, stays on Nigerian infrastructure;
  - only **aggregated, disclosure-controlled** outputs leave Nigeria for the public platform;
  - supplier traffic never passes through Cloudflare, so it isn't decrypted abroad.
- **Questions for counsel:**
  1. Does the circular bind ABIN through supplier contracts?
  2. Are our aggregated outputs "payment transaction data", or may they be hosted abroad?
  3. What contract and audit terms will suppliers be required to impose on us?
  4. Does NITDA's guideline bind ABIN directly?

### L-06. Can payment companies share merchant data with ABIN? (critical)
- **The question behind the business:** ABIN's model depends on payment companies (for example Moniepoint, OPay) sending merchant activity data, and being paid for it. The founders describe the use as "for research purposes", but the paying customers are lenders using it commercially.
- **Questions for counsel:**
  1. What legal basis lets a payment company share pseudonymized merchant-level records with ABIN?
     - Do their customer terms need to allow it?
     - Must merchants be notified or consent?
  2. Do banking confidentiality rules (BOFIA 2020) or CBN rules on customer information restrict this for licensed payment and microfinance institutions?
  3. If suppliers agree to "research" use, can lenders use the outputs in credit decisions? Or must agreements say commercial use explicitly?
  4. Does paying suppliers for data raise any regulatory issue (for example "sale" of customer data)?
  5. What must the supplier data-sharing agreement contain? (We assume: purpose, data minimization, pseudonymization standard, localisation, security, breach notice, audit, deletion, payment terms, permission or no permission to reveal the supplier's own share in published figures.)

### L-07. Competition law
- **The concern:** publishing benchmarks built from competitors' data (payment companies; lenders' default rates) could count as an exchange of competitively sensitive information.
- **What our design assumes:** we publish only aggregates with at least 3 contributors and no contributor above 60% of a cell (a common safe-harbour-style practice abroad; no Nigerian guidance was found).
- **Questions for counsel:**
  1. Does FCCPA 2018 or FCCPC guidance address information exchange through a third-party aggregator?
  2. Are our thresholds adequate?
  3. Should contributors be told each other's identities, or not?

### L-08. Reusing public data
| Source | Our finding | Our plan | Question |
|---|---|---|---|
| World Bank WDI | CC BY 4.0 by default (some third-party indicators restricted) | Use with attribution and a "modified" note | Confirm commercial redistribution through a paid product is fine |
| NBS published statistics | Terms reportedly bar redistribution or sale without written agreement; Statistics Act 2007 s.27(3) lets NBS charge | Link and cite only, until written permission | Does citing and linking, or deriving our own indicators, infringe? What should the permission request say? |
| CBN statistics | CBN asserts copyright; no open licence | Link and cite only, until permission | Same |
| CAC public search | No bulk licence; automated access reportedly not permitted | No scraping; single-entity look-ups through a licensed vendor (Phase 3) | Can vendor-obtained CAC data be stored and shown to our customers? |
| IMF | Free use; commercial use needs permission; no bulk download | Ask copyright@imf.org | Wording of the request |
| UN Comtrade | Licence page unreachable | Not used yet | n/a until read |
| OCHA COD-AB boundaries | CC BY 3.0 IGO | Use as the geography key | Confirm |
| GRID3 | CC BY-SA 4.0 (share-alike) | Keep as a separate, unedited layer | Does showing it alongside our data trigger share-alike on our database? |
| OpenStreetMap | ODbL (share-alike database) | Never in core tables | Same question |

**General questions:**
1. Under the Copyright Act 2022, do raw statistics (facts) have copyright protection in Nigeria, or only their compilation and presentation?
2. Can our cleaned, standardized database be protected as ABIN's own work?

### L-09. FCCPC digital-lending rules (DEON)
- **What we found:** DEON Regulations 2025 cover unsecured digital lending to consumers. They also reach vendors or partners that take a share of lending revenue (reg 3(b)).
- **What our design assumes:** ABIN neither lends nor takes any revenue tied to loans. It is paid by subscription or per query.
- **Question for counsel:** confirm DEON doesn't apply. Would pricing per loan application or per approved loan change that?

### L-10. Liability and automated decisions
- **The situation:** lenders may use ABIN figures in credit decisions. Our figures are statistics with confidence scores, sometimes wrong or out of date.
- **Questions for counsel:**
  1. What disclaimers and limitations of liability are enforceable for B2B customers in Nigeria?
  2. Does NDPA s.37 (decisions based solely on automated processing) place any duty on ABIN as a data supplier, or only on the lender?
  3. What do our terms need to say about lenders' own obligations?

### L-11. Consent for single-business look-ups (Phase 3)
**Questions for counsel:**
1. What must a valid consent for a KYB look-up contain (NDPA ss.25–27)?
2. Who collects it, the lender or ABIN?
3. How long does it last?
4. Can it be electronic, given ABIN would receive a "consent token" from the lender?
5. Do sole proprietors need different handling?

### L-12. Founder who is a public servant
- **The situation:** Business Plan v3 notes one founder is a public servant. The plan also involves approaching government agencies (NBS, CAC, SMEDAN) as data sources.
- **Questions for counsel:**
  1. What do the Public Service Rules and Code of Conduct Bureau rules allow (shareholding, directorship, working time, declarations)?
  2. What written steps should we take now?
  3. How should that founder be separated from requests to agencies they could influence?

### L-13. Company basics
**Questions for counsel:**
1. Is ABIN incorporated? If not, which structure: a private company limited by shares?
2. A founders' agreement: shares, vesting, roles, decision rights, what happens if a founder leaves.
3. Assignment to the company of intellectual property created by the founders, including software written with AI assistance (Claude). Who owns AI-assisted code under the Copyright Act 2022?
4. Registering "ABIN" as a trade mark, plus a domain name check.

### L-14. Contracts we need
| Contract | Needed by | Notes |
|---|---|---|
| Terms of service / API terms / acceptable use | Phase 1 launch | Liability (L-10), data use limits, no resale, no re-identification attempts |
| Privacy policy | Phase 1 launch | NDPA s.27 notice items |
| Design-partner (pilot) agreement | Phase 1 launch | Free or discounted pilot, feedback, 99.5% availability target only, confidentiality |
| Supplier data-sharing agreement | Phase 2 | See L-06 |
| Lender aggregate-data agreement | Phase 2 | See L-01 |
| Processor agreements (NDPA s.29; GAID art. 34) with our vendors | Phase 1 launch | Cloud host, Cloudflare, identity provider, monitoring, email, backup storage |
| KYB vendor contract | Phase 3 | L-11 |
| Founders' agreement, IP assignment | Now | L-13 |

**Question:** which of these can start from standard templates, and which need bespoke drafting? What would the cost estimate be?

### L-15. Incident and breach reporting
- **What we found:**
  - NDPA s.40: notify NDPC within 72 hours of becoming aware of a breach likely to risk people's rights, and affected people immediately if the risk is high.
  - A law-firm summary of the Cybercrimes (Amendment) Act 2024 mentions a 72-hour reporting duty to the relevant CERT or sector security operations centre (we did not read the Act).
  - Supplier contracts will add their own deadlines.
- **Questions for counsel:**
  1. Which bodies must ABIN report to, and when?
  2. Does the Cybercrimes Act duty apply to a company of our type?
  3. What should our breach notice template contain?

### L-16. AI query assistant (if adopted)
If users can ask questions in plain English, an AI provider would process their questions, and possibly the published data, likely abroad.

**Questions for counsel:**
1. What processor and transfer terms are needed?
2. Should questions be treated as personal data?

### L-17. Tax (for an accountant)
- Company tax registration.
- VAT on SaaS and digital services sold to Nigerian businesses.
- Withholding tax when paying data suppliers.
- Invoicing in NGN versus USD.

## 4. Documents counsel may want
- [../Design/system-plan.md](../Design/system-plan.md): what we are building, by phase
- [../Design/data-map.md](../Design/data-map.md): data classes, lawful bases (draft), retention, transfer register
- [../Design/disclosure-control.md](../Design/disclosure-control.md): how published aggregates are protected
- [../Design/licensing-log.md](../Design/licensing-log.md): every data source and its licence status
- [../Design/risks.md](../Design/risks.md): risk register
- Research notes: [credit reporting](../Research/notes/credit-reporting-law.md), [hosting and transfers](../Research/notes/hosting-transfers.md), [data sources](../Research/notes/data-sources.md)

## 5. Tracking
When counsel answers an item:
- write the answer, with the date and counsel's name, under the item;
- record any resulting decision in [../Design/decisions.md](../Design/decisions.md);
- update the matching risk in [../Design/risks.md](../Design/risks.md).

**Do not paste privileged advice into public places.**
