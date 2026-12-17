# Nigerian credit reporting law and ABIN's planned sector default index


This is not legal advice. A Nigerian financial-services or data-protection lawyer must confirm every conclusion below. The full text of the Credit Reporting Act 2017 (CRA) could not be retrieved in machine-readable form: the PLAC PDF is a scanned image and judy.legal only shows the contents page. Section-level statements therefore come from secondary commentary, mostly written 2017-2018, and are flagged that way.

## 1. What does the Credit Reporting Act 2017 cover, and does aggregated, anonymised default data fall inside it?

### Takeaway
The CRA governs licensed credit bureaus that keep databases about identifiable "data subjects" and issue credit reports on them. Nothing found in the Act's summarised text deals with aggregated or statistical data, so publishing anonymised sector or LGA aggregates probably does not count as "operating a credit bureau". However, ABIN collecting loan-level records from lenders and holding them would look much like a bureau's core activity: keeping a database of credit information from credit information providers. The ingestion step carries the risk, not the publishing step.

### Cited Findings
- The CRA was assented to and commenced on 30 May 2017 as "An Act to provide for the framework for credit reporting; and other related matters". Its objectives include promoting "access to accurate, fair and reliable credit information" and protecting "the privacy of such information" (s.1). — [judy.legal CRA 2017](https://www.judy.legal/legislation/akn/ng/act/2017/cra-2017)
- Section headings from the contents page: s.2 "No operation without licence and conditions for the grant of licence"; s.7 "Permissible Purposes for accessing Credit Information"; s.9 "Confidentiality rights of Data Subject"; s.11 "Rights of Credit Information Providers"; s.12 "Responsibilities of Credit Information User"; s.20 "Offences under the Act"; s.21 "Fines and penalties"; s.27 "Interpretation". — [judy.legal CRA 2017](https://www.judy.legal/legislation/akn/ng/act/2017/cra-2017)
- Commentators describe a credit bureau as an entity licensed and regulated by the CBN that maintains a credit database and issues credit reports. — [Greychapel Legal via Legal 500, Nov 2018](https://www.legal500.com/intelligence/nigeria/consumer-protection/a-critical-evaluation-of-the-credit-reporting-act-2017-%E2%80%93-practical-issues-arising); [Simmons & Simmons, Sept 2017](https://www.simmons-simmons.com/en/publications/ck0awr5jd73rg0b94rlk8w7iq/08092017-review-of-the-credit-information-reporting-act-2017-4fr1ca)
- Section 2 requires a CBN licence to operate as a credit bureau. Incorporation alone does not satisfy this. — [Lendsqr blog](https://blog.lendsqr.com/everything-to-know-about-the-nigeria-credit-reporting-act/)
- Section 27 defines "credit information providers" broadly: banks, insurers, leasing houses, asset managers, and suppliers of goods or services on instalment terms, among others. — [Simmons & Simmons](https://www.simmons-simmons.com/en/publications/ck0awr5jd73rg0b94rlk8w7iq/08092017-review-of-the-credit-information-reporting-act-2017-4fr1ca). Section 27 defines "credit information users" to include electricity companies, telecoms firms, leasing companies, cooperatives and suppliers of goods or services on credit. "Data Subject" is used throughout the Act but is not defined in s.27; the 2013 Guidelines define it in s.2.16. — [Udofia (Fidelis Oditah & Co), Financier Worldwide, Dec 2017](https://www.financierworldwide.com/a-critical-analysis-of-credit-information-sharing-under-nigerias-credit-reporting-act-2017)
- Data subjects are individuals or entities, or their guarantors, whose credit information is held. — [Legal 500 / Greychapel](https://www.legal500.com/intelligence/nigeria/consumer-protection/a-critical-evaluation-of-the-credit-reporting-act-2017-%E2%80%93-practical-issues-arising)
- None of the commentaries reviewed mention aggregated, statistical or anonymised data. — Legal 500, Lendsqr, Simmons & Simmons, Financier Worldwide (above)

### Inferences
- The CRA's whole structure (data subjects, consent, disputes, one free report a year) is built around identifiable persons and entities. An index that publishes only aggregates is probably outside the "credit report" concept.
- "Data subject" includes entities, not only individuals. Loan-level data on SME borrowers is therefore still credit information about data subjects, even though NDPA (which covers natural persons) would not apply to it.
- Highest-risk design: ABIN receives borrower-level default records from several lenders and keeps a pooled database. This looks like a bureau's "maintain a credit database" function. It is especially risky if ABIN ever lets anyone look up an individual borrower or entity. Lower-risk design: lenders, or a licensed bureau, compute the aggregates and ABIN receives only aggregate cells.

### Gaps
- The verbatim s.27 definitions of "credit information", "credit bureau" and "credit reporting" could not be retrieved. The only copies found were a scanned PDF (PLAC) and a paywalled one (LawNigeria). A lawyer must read the gazetted text.
- No Nigerian commentary or CBN statement was found on whether aggregated or anonymised data falls outside the Act.

## 2. CBN credit bureau licensing requirements and current guidelines

### Takeaway
Licensing still appears to run under the CBN Guidelines for the Licensing, Operations and Regulation of Credit Bureaus (2008, revised and reissued 14 November 2013), now backed by the CRA 2017. No 2023-2026 replacement guideline was found. The 2013 text sets a three-stage application to the CBN Governor and caps bank ownership at 10%. The current minimum capital could not be verified from a primary source; secondary guides quote about N500 million.

### Cited Findings
- The CBN issued guidelines in 2008, then reviewed and reissued them in 2013. The CRA 2017 put them on a statutory footing. The 2013 Guidelines were issued under s.57 of the CBN Act 2007. — [Mondaq "Boosting Access to Credit" summary via search](https://www.mondaq.com/nigeria/financial-services/751208/boosting-access-to-credit-in-nigeria-a-glimpse-into-the-credit-reporting-act-2017); [CBN 2013 Guidelines PDF (Ref BSD/DIR/GEN/LAB/06/051, 14 Nov 2013)](https://www.cbn.gov.ng/out/2013/bsd/approved%20credit%20bureau%20guidelines%20as%20at%20november%202013.pdf)
- Under the 2013 Guidelines, promoters apply in writing to the CBN Governor through a three-stage process. Investment by a bank and its subsidiaries may not exceed 10% of a bureau's paid-up capital. — [search summary of CBN 2013 guidelines and exposure draft](https://www.cbn.gov.ng/Out/2013/BSD/EXPOSURE%20DRAFT%20OF%20THE%20GUIDELINE%20FOR%20THE%20LICENSING,OPERATIONS%20AND%20REGULATION%20OF%20CREDIT%20BUREAUX%20AND%20CREDIT%20BUREAUX%20RELATED%20TRANSACTIONS%20IN%20NIGERIA.pdf) (seen through search snippet; PDF text not extractable)
- A 2026 consultancy guide cites a N500 million minimum capital. A CAC registration guide says the figure has "historically been significant (e.g., N500 million or more)" and may change. — [ICA.ng 2026 guide](https://ica.ng/how-to-obtain-a-credit-bureau-license-in-nigeria-2026-guide/); [cacregister.com.ng](https://cacregister.com.ng/blog/how-to-register-credit-bureau-company-in-nigeria-cac-registration-guide) (both unverified secondary sources)
- Nigeria has three licensed private bureaus: CRC Credit Bureau, CreditRegistry Nigeria and FirstCentral. — [CreditRegistry FAQ](https://www.creditregistry.ng/faq/are-credit-bureau-activities-regulated-2/); search summary
- The CBN also runs its own Credit Risk Management System (CRMS) for banks (CRA s.4 covers CBN-operated credit reporting systems). — [CBN CRMS page](https://www.cbn.gov.ng/supervision/crms.html); [Lendsqr](https://blog.lendsqr.com/everything-to-know-about-the-nigeria-credit-reporting-act/)

### Inferences
- Getting a bureau licence (likely N500m+ capital, a fit-and-proper review, a multi-stage CBN process) is far beyond ABIN's Phase 1 budget of $50-300/month. Becoming a bureau is not a realistic path.
- The 2013 Guidelines predate both the CRA and NDPA 2023. Treat them as possibly superseded in places.

### Gaps
- The CBN PDFs (2008, 2013, exposure draft) could not be text-extracted: no poppler or pypdf in this environment. Licence categories, fees, permitted value-added services and any statistical-data clause in the 2013 Guidelines remain unverified. Running OCR or pdftotext on the PDF linked above is the next step.
- No CBN circular from 2023-2026 revising bureau guidelines was found. Absence is not proof; check the CBN circulars page.

## 3. Can a non-bureau get aggregated data from the licensed bureaus? Do bureaus sell sector-level statistics?

### Takeaway
Yes, bureaus publish some aggregate statistics. CRC's "Credit Watch" reports loan coverage and performance, but no sector, LGA or lender-type breakdown is visible on its landing page. Bureaus also sell portfolio and analytics products to members. No public evidence was found of a bureau selling sector- and LGA-level default aggregates to a non-member data company, so that would need direct negotiation.

### Cited Findings
- CRC publishes "Credit Watch 2025" (PDF, published 6 Oct 2025) with headline statistics: consumer loans are 96% of loans by number and 7% by value; average loan sizes; 89% of overdue consumer loans are 1-90 days overdue; a 63/37 male/female borrower split. The page shows no sector, state or LGA breakdown and no stated price. — [CRC Credit Watch 2025](https://www.crccreditbureau.com/publications/credit-watch-2025/); [CRC publications](https://crccreditbureau.com/publications/)
- CRC lists business products including CRC B-Score, Portfolio Monitoring Review, Batch Processing, DIVS and Credit Advisory & Consulting Service. Their contents are not described. — [CRC Credit Watch page](https://www.crccreditbureau.com/publications/credit-watch-2025/)
- Under CRA s.9(2)(b), a bureau may disclose to users only under a data exchange agreement and for a permissible purpose (on one reading, written consent is also needed). Under s.7(2), the list of permissible purposes is non-exhaustive ("includes") and s.7(2)(m) allows "such other purposes as the Bank may specify or direct". — [Financier Worldwide](https://www.financierworldwide.com/a-critical-analysis-of-credit-information-sharing-under-nigerias-credit-reporting-act-2017)
- Listed permissible purposes include credit applications, restructuring, insurance underwriting, employment checks, tenancy assessment and judgment enforcement. — [Legal 500](https://www.legal500.com/intelligence/nigeria/consumer-protection/a-critical-evaluation-of-the-credit-reporting-act-2017-%E2%80%93-practical-issues-arising); [Simmons & Simmons](https://www.simmons-simmons.com/en/publications/ck0awr5jd73rg0b94rlk8w7iq/08092017-review-of-the-credit-information-reporting-act-2017-4fr1ca)
- The CBN's Financial Stability Reports publish system-wide bank NPL ratios. One cited figure was 5.76% in June 2025, against a 5% benchmark. — [CBN FSR Dec 2025](https://www.cbn.gov.ng/Out/2026/FPRD/FSR%20DECEMBER%202025%20EDITION%20-%20FINAL%201.07.2026.pdf) (figure from search snippet)

### Inferences
- "Publishing a sector risk index" is not among the listed permissible purposes. Licensing identifiable data from a bureau for that use would be hard. Licensing de-identified aggregates is the cleaner request, since it arguably involves no "credit information" about a data subject. A bureau would want CBN comfort first.
- Partnering with a bureau (the bureau computes the index cells, ABIN publishes or adds analysis) keeps borrower-level data inside the licensed perimeter. This is the most defensible structure.
- Public CBN FSR and NBS data can provide a free macro baseline for the index while bureau or lender partnerships are negotiated.

### Gaps
- Whether FirstCentral or CreditRegistry publish or sell sector or geographic aggregates was not found.
- Bureau pricing and contract terms for aggregate data were not found.

## 4. Duties of lenders (credit information providers) under the Act. Do they restrict sharing with non-bureaus?

### Takeaway
The CRA expressly lets providers disclose to licensed bureaus without the data subject's prior consent (s.9(2)(a)). That exemption covers bureaus only. A lender sending borrower-level data to ABIN, which is not a bureau, gets no CRA cover. It would need another lawful basis (consent, contract, NDPA basis) and must respect banking confidentiality. Sharing pre-aggregated, non-identifiable figures avoids most of this.

### Cited Findings
- s.9(2)(a): providers may disclose to bureaus without the data subject's prior consent. s.9(2)(c): users may not pass information received from bureaus to third parties, or use it beyond permissible purposes, without the data subject's written consent. s.9(3) allows limited exceptions (the CBN, court orders, where required by law). — [Financier Worldwide](https://www.financierworldwide.com/a-critical-analysis-of-credit-information-sharing-under-nigerias-credit-reporting-act-2017)
- Consent is not needed when a provider reports to a bureau. Otherwise consent is purpose-specific and lapses when the purpose is met. — [Legal 500 / Greychapel](https://www.legal500.com/intelligence/nigeria/consumer-protection/a-critical-evaluation-of-the-credit-reporting-act-2017-%E2%80%93-practical-issues-arising)
- Providers must submit accurate data, correct errors and keep information confidential. Submitting incorrect or misleading data is an offence. Penalties include fines, licence suspension and personal liability for officers. — [Lendsqr](https://blog.lendsqr.com/everything-to-know-about-the-nigeria-credit-reporting-act/)
- s.12(f) requires credit information users to get a report from at least one bureau before granting credit. — search summary of [Cambridge JAL appraisal / UWE repository](https://uwe-repository.worktribe.com/OutputFile/11469753)

### Inferences
- If lenders give ABIN identifiable records, both the lender and ABIN carry confidentiality and NDPA risk. Data received from a bureau cannot be passed on to ABIN at all without written consent (s.9(2)(c)).
- Lenders' internal aggregate statistics (for example, default rate by sector and LGA) are generally the lender's own business information. Sharing them is likely outside CRA restrictions, subject to small-cell re-identification risk (see section 6).

### Gaps
- Fine amounts in s.21 and the exact wording of s.5 and s.11 (provider duties, and whether providers must report to all bureaus) were not found.
- Banking-secrecy and confidentiality rules (BOFIA 2020, CBN Consumer Protection Regulations) were not reviewed.

## 5. Do FCCPC DEON 2025 rules or NDPA 2023 add constraints on lenders sharing borrower data?

### Takeaway
Yes. DEON-regulated digital and BNPL lenders must follow the NDPA, file a DPIA, and send data to "recognised" credit bureaus when a regulator requests it. Under NDPA, sharing borrower personal data with ABIN needs a lawful basis and purpose compatibility. Properly anonymised aggregates are generally treated as outside personal-data rules, but the NDPA anonymisation standard should be confirmed by a lawyer.

### Cited Findings
- The FCCPC DEON Regulations 2025 took effect around 21-25 July 2025 (sources differ). The compliance and registration deadline was 5 January 2026. Separate DEON Consumer Lending Guidelines 2025 were issued (PDF Nov 2025). Fines are reported up to N100m for non-compliance. — [TheCable deadline](https://www.thecable.ng/fccpc-issues-january-2026-deadline-for-operators-to-comply-with-digital-lending-rules); [FCCPC DEON Guidelines PDF](https://fccpc.gov.ng/wp-content/uploads/2025/11/DEON-Consumer-Lending-Guidelines-2025.pdf); [TheCable N100m](https://www.thecable.ng/n100m-fine-for-noncompliance-fccpc-unveils-rules-for-digital-lenders-to-curb-harassment); [Mondaq DEON](https://www.mondaq.com/nigeria/fin-tech/1699126/how-the-fccpcs-2025-deon-regulation-is-reshaping-nigerias-digital-lending-landscape)
- Lenders must send borrower data to recognised credit bureaus when the FCCPC or another regulator requests it. They may not access contact lists, call logs or photos. They must comply with the NDPA, including submitting a DPIA. — [Mondaq DEON key provisions (Tope Adebayo LP)](https://webiis10.mondaq.com/nigeria/dodd-frank-consumer-protection-act/1701572/breaking-down-key-provisions-of-the-new-digital-lending-regulations); [Chambers (Alex-Adedipe)](https://chambers.com/articles/digital-lending-regulations-2025-fccpc-oversight-by-aderonke-alex-adedipe)

### Inferences
- BNPL and digital lenders operate under close FCCPC scrutiny. They will be cautious about sending borrower-level data to an unlicensed third party. Requesting aggregates only lowers the barrier to partnership.
- DEON points data flows toward "recognised credit bureaus". A bureau-partner model fits the regulator's direction.
- (Carried over from the coordinator's prior work, not re-verified here) NDPA ss.41-43 on cross-border transfers would apply if any borrower-level personal data leaves Nigeria. Aggregates sidestep this.

### Gaps
- The DEON regulation text on data sharing with third parties and on use of borrower data for analytics was not read directly.
- The NDPA definition of anonymised data and NDPC guidance (GAID 2025) on anonymisation and statistical use were not checked in this pass.

## 6. Practical options for ABIN

### Takeaway
Ranked from most to least defensible, without a licence: (A) publish public macro data (CBN FSR, NBS); (B) lenders submit only pre-computed aggregate cells under a data-contribution agreement, with minimum-cell-size rules; (C) partner with a licensed bureau that computes the index inside its perimeter; (D) consented borrower data via ABIN's own users, such as merchants consenting to share their own loan data. Avoid pooling borrower-level records from several lenders in ABIN's own database. That is the activity most likely to be characterised as unlicensed credit bureau operation.

### Cited Findings
- Bureau-to-user disclosure needs a data exchange agreement and a permissible purpose, and the CBN can add purposes (s.7(2)(m), s.9(2)(b)). — [Financier Worldwide](https://www.financierworldwide.com/a-critical-analysis-of-credit-information-sharing-under-nigerias-credit-reporting-act-2017)
- Only providers reporting to bureaus are exempt from consent. — [Legal 500](https://www.legal500.com/intelligence/nigeria/consumer-protection/a-critical-evaluation-of-the-credit-reporting-act-2017-%E2%80%93-practical-issues-arising)
- Licensing likely needs about N500m capital (unverified). — [ICA.ng](https://ica.ng/how-to-obtain-a-credit-bureau-license-in-nigeria-2026-guide/)

### Inferences (design rules for the ABIN plan)
- Data contract: lenders send counts and amounts per (sector, LGA, period, product type). Example fields: loans_count, defaults_count, amount_outstanding, amount_in_default. No borrower IDs, BVNs, names or account numbers.
- Re-identification control: suppress or merge any cell with fewer than k borrowers (for example k ≥ 10) or fewer than 3 contributing lenders. This avoids exposing one lender's book or one large borrower in a thin LGA or sector cell. The lender-count rule also reduces competition-law and commercial-confidentiality concerns.
- Contracts: each lender warrants that the aggregates are its own non-personal business data and that providing them breaches no confidentiality duty. ABIN commits never to request or accept borrower-level data.
- Before launch, get a written legal opinion from a Nigerian firm. Consider an informal enquiry to the CBN (Financial Policy and Regulation Department / Credit Risk Management) to confirm that publishing aggregates needs no bureau licence.
- Phase path: Phase 1 uses only public macro data and labels the index "experimental". Phase 2 signs aggregate-contribution MOUs with a few MFBs and BNPL lenders, or a bureau data partnership. A bureau licence is never in scope.

### Gaps
- No CBN ruling or precedent was found on aggregate-only lender data pools. No Nigerian equivalent of a statistical-exemption clause was confirmed.
- Competition-law aspects of competitors sharing default data (FCCPA 2018 information exchange) were not researched.
