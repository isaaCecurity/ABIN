# Hosting options and Nigerian cross-border transfer rules for ABIN (checked 17 Dec 2026, not legal advice)


## Q1. NDPA ss.41-43 and GAID 2025 on cross-border transfers

### Takeaway
Under the NDPA, personal data can leave Nigeria on one of three grounds: an NDPC adequacy decision, an NDPC-approved Cross-Border Data Transfer Instrument (CBDTI: SCCs, BCRs, codes or certifications), or one of the listed "other lawful bases" such as consent or contract. As of December 2026 the NDPC has published no adequacy list and no approved SCC template. Storing data with a cloud provider abroad is very likely treated as a transfer, and the GAID names reliance on foreign cloud as a risk factor.

### Cited Findings
- GAID Article 45(1): Part VIII of the NDP Act (ss.41-43) is "the overarching, governing provision in all matters pertaining to cross-border transfer of personal data from Nigeria" (s.63 NDPA). Article 45(2): until the Commission issues an instrument on cross-border transfer, "the explanatory note in Schedule 5 of this GAID shall be used" to evaluate adequacy and the other grounds. — [NDPC GAID 2025 PDF](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- GAID Schedule 5 para 1 lists three grounds: (a) an adequacy decision by the Commission; (b) a CBDTI approved by the Commission; (c) other lawful bases. Para 2 sets the adequacy factors from s.42(2): enforceable rights and redress, an instrument between the NDPC and the foreign authority, public-authority access, an effective data protection law, an independent DPA, and international commitments. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- Schedule 5 para 3: "The Commission may approve CBDTI ... in the absence of an adequacy decision": codes of conduct, certifications, BCRs or **standard contractual clauses**. On this wording, SCCs need Commission approval and do not work on their own. Para 4 says CBDTIs aim at monitoring of flows, remedies and "Data Sovereignty". Para 5 says the NDPC may consider the controller's compliance audit outcome before approving one. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- Schedule 5 para 6, other lawful bases: legal claims, vital interest, public interest, consent that has not been withdrawn with the risks properly communicated, a contract with the data subject (including one under negotiation), and transfer for the sole benefit of the data subject. "Profit and personal business/organisational development considerations" do not count as a compelling legal right. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- GAID consent article: consent is required "Before personal data may be transferred to a country in respect of which the Commission has not made an adequacy decision". This sits in some tension with Schedule 5, which lists CBDTIs and contract as separate grounds. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- GAID (DCPMI designation factors) includes "Reliance on third party servers or cloud computing services for the purpose of substantial processing of personal data" and "Substantial involvement in cross-border data flows". It also includes the data-sovereignty risk where controllers "advertently or inadvertently transfer data outside Nigeria's jurisdiction". So foreign cloud use can push an organisation into the Major Importance tier. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- The Compliance Audit Return (CAR) template asks for the "Legal grounds for cross-border data transfer" and the foreign countries data goes to, with the legal basis for each. The GAID Part 4 checklist asks whether transfers are documented. — [NDPC GAID 2025](https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf)
- Commentary says s.41 requires an adequacy assessment of the recipient country and notice of the result to the NDPC before transfer. — [Legal500 overview](https://www.legal500.com/intelligence/nigeria/privacy/cross-border-data-transfers-an-overview-of-legal-requirements-and-compliance-mechanisms-in-nigeria) (search snippet only; full text not read)
- No adequacy list exists: "NDPC has not yet published a formal adequacy list under the GAID regime"; one firm says adequacy is "not currently available as a route". — [DLA Piper Privacy Matters, Jun 2025](https://privacymatters.dlapiper.com/2025/06/nigeria-ndpc-issues-gaid-key-compliance-insights/); [Kiet Law](https://www.kietlaw.com/blog/cross-border-data-transfers-from-nigeria) (search snippets)
- A May 2026 firm guide (Adeola Oyinlade & Co) gives "cloud storage architectures hosted in North America" as an example of international data movement. It recommends data-flow mapping, a Transfer Impact Assessment and DPAs with "NDPA-aligned" SCCs. It cites no NDPC-approved SCC template. DCPMIs should document their transfer methods in the annual CAR. — [Legal500 / Adeola Oyinlade, 29 May 2026](https://www.legal500.com/intelligence/nigeria/privacy/cross-border-data-transfers-under-nigerias-ndpa-a-compliance-guide)
- Commentary describes cross-border transfer as a "high-risk" activity under the GAID that requires a DPIA filed with the NDPC. Some secondary sources report the GAID effective date as 19 Sep 2025. — [DLA Piper](https://privacymatters.dlapiper.com/2025/06/nigeria-ndpc-issues-gaid-key-compliance-insights/) (snippet; the primary text was not checked for the DPIA-filing claim)

### Inferences
- If ABIN hosts personal data (sole proprietors are natural persons, so their business records are personal data) outside Nigeria, its routes are: (i) apply for NDPC approval of SCCs or another CBDTI, which is slow and uncertain; or (ii) rely on consent or contract with each data subject, which the GAID says must be informed about the risks and can be withdrawn. Both are fragile for a two-person startup. Hosting personal data in Nigeria avoids the question entirely.
- Phase 1 holds public, non-personal data only, so these sections barely apply. The question becomes live once sole-proprietor or partner-merchant records arrive.
- Remote access by a foreign sub-processor, or support staff abroad, may also count as a transfer. Neither the GAID nor the commentary settles this, so plan for it in DPAs.

### Gaps
- No NDPC-published adequacy decision, CBDTI regulation or SCC template was found as of Dec 2026. I did not check ndpc.gov.ng news pages directly for late-2026 instruments.
- How the GAID consent-before-transfer article fits with Schedule 5's CBDTI and contract routes is unresolved in the sources I read.
- No explicit NDPC statement says "hosting in a foreign cloud region = transfer". The point is inferred from commentary and the GAID factors.

## Q2. Sector localisation rules (CBN, NITDA, NCC) and whether they bind ABIN

### Takeaway
Two new instruments matter most. (1) A CBN circular of **15 June 2026** requires regulated institutions to keep the full lifecycle of Nigerian **payment transaction data** in Nigeria from **1 Jan 2027**: processing, backups, DR, data warehouses and analytics all onshore, with no phase-in. (2) NITDA's **National Cloud Computing Guideline 2026**, signed 4 Aug 2026 and effective 1 Jan 2027, sets a data classification scheme. Regulated-sector and payment data is Level 3 and must be hosted in Nigeria. Ordinary personal data and SME data is Level 2 and may go abroad subject to the NDPA. Open data is Level 1 and may sit on any compliant public cloud. Neither binds ABIN directly as a non-regulated private company. Both will reach ABIN through contracts with any lender, bank, fintech or PSP partner whose data it receives.

### Cited Findings
- CBN FAQ on the Data Localisation Circular issued June 15, 2026 (updated 4 Nov 2026): "payment transaction data" covers amounts, dates, references, payer/beneficiary details, account/wallet identifiers, channels, status and associated records. — [CBN FAQ PDF](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- Scope (CBN FAQ Q3): the requirement covers related datasets, including "reporting databases, backup repositories, replicated datasets, disaster recovery environments, archives, **data warehouses**, operational telemetry, monitoring information ... fraud monitoring information, security logs". — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- Q6: Can payment transaction data be processed outside Nigeria? "NO". Q7: backup and DR abroad: "NO". Q20: phased compliance: "NO", "The implementation date of 1 January 2027 remains in force." — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- Q5 and Q10: third parties (cloud providers, outsourced tech providers, processing companies) may host the data, but "accountability for compliance remains with the regulated financial institution". Institutions must hold "contractual safeguards, maintain audit and inspection rights". This is the clause that flows down to vendors such as ABIN. — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- Q9: the CBN is technology-neutral and allows any cloud model (public, private, hybrid, multi) if it complies. Q12: providers should comply with "the National Digital Cloud Policy and Regulations under the National Sovereign Cloud Initiative". Q17: groups should "do the processing in Nigeria and send the group only the outputs". This is a useful precedent: aggregated outputs may leave, raw data may not. — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- Q19: about 75% of Nigerian data centres are in Lagos. Best practice says a Lagos primary should not use a same-city backup, and Abuja and Kano offer government-grade colocation for backup. — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)
- KPMG: the circular names "financial institutions, payment service providers and technology partners". — [KPMG Nigeria, Oct 2026](https://kpmg.com/ng/en/insights/2026/10/data-localisation-policy.html)
- NITDA National Cloud Computing Guideline 2026: effective 1 Jan 2027. It is mandatory for Federal Public Institutions, for CSPs/SIs/data centre operators "operating within Nigeria or providing cloud ... services to entities within the scope", and for contractors handling government data. It also applies to "providers supporting regulated sectors and to organisations processing ... data designated by NITDA, ONSA, or the relevant sector regulator as being of strategic national importance". — [NITDA NCG 2026 PDF](https://nitda.gov.ng/wp-content/uploads/2026/08/NATIONAL-GUIDELINE-FOR-CLOUD-COMPUTING-IN-NIGERIA-2026_Final.pdf)
- NCG 2026 s.9.2: "all financial data generated, processed, transmitted or stored by regulated financial institutions shall be primarily hosted, processed and stored within" Nigeria. It "does not restrict cross-border transfers of metadata or operational data required by certified CSPs" if the NDPA is complied with. — [NITDA NCG 2026](https://nitda.gov.ng/wp-content/uploads/2026/08/NATIONAL-GUIDELINE-FOR-CLOUD-COMPUTING-IN-NIGERIA-2026_Final.pdf)
- NCG 2026 Schedule A classification levels:
  - **Level 4 (Classified):** in-country private or certified cloud only.
  - **Level 3 (Highly Sensitive):** covers "payment transaction records", "Critical economic data", "Proprietary industry data, sensitive financial market information". Hosting must be in a private or secure hybrid cloud within Nigeria.
  - **Level 2 (Sensitive / Private Insensitive):** personal data and "internal records of ... SMEs". It "may reside in a cloud environment within Nigeria ... or abroad subject to NDPA compliance". One table row says personal health/social data needs prior NITDA authorisation for cross-border hosting.
  - **Level 1 (Open):** public data and open government data "may be hosted in a public cloud environment that complies with national or globally recognised information security standards".
  - NITDA/ONSA "may designate specific private sector data as Level 3".
  - Source: [NITDA NCG 2026](https://nitda.gov.ng/wp-content/uploads/2026/08/NATIONAL-GUIDELINE-FOR-CLOUD-COMPUTING-IN-NIGERIA-2026_Final.pdf)
- NCG 2026 s.9.3: infrastructure "shall not be deemed sovereign solely on the basis of physical location", so NITDA certification counts. Waivers go only to CSPs as part of strategic investment. — [NITDA NCG 2026](https://nitda.gov.ng/wp-content/uploads/2026/08/NATIONAL-GUIDELINE-FOR-CLOUD-COMPUTING-IN-NIGERIA-2026_Final.pdf)
- NITDA signed three instruments on 4 Aug 2026 creating the National Sovereign Cloud Initiative. The 2019 National Cloud Computing Policy set "Cloud First" for government. — search summary citing [NITDA NCCG signed](https://nitda.gov.ng/wp-content/uploads/2026/08/NCCG-Final-signed.pdf), [National Cloud Policy 2025](https://nitda.gov.ng/wp-content/uploads/2025/10/National-Cloud-Policy-2025-Oct2-2025.pdf), [Chambers, 22 Jul 2026](https://chambers.com/articles/data-localisation-in-nigeria-separating-myth-from-reality)
- Chambers: "no single data localisation law". The NDPA "does not generally prohibit transfers abroad". Sector regulators (NCC, NHIA) issue their own rules, but the article does not detail NCC rules. — [Chambers, Jul 2026](https://chambers.com/articles/data-localisation-in-nigeria-separating-myth-from-reality)

### Inferences
- **Phase 1 (public data only):** this is Level 1. It can be hosted anywhere reputable, including the EU or South Africa, with no transfer issue.
- **Aggregated fintech/POS data:** if a partner sends ABIN row-level transactions, or aggregates fine enough to reconstruct them, ABIN is processing "payment transaction data" for a CBN-regulated entity. The partner must then contractually require Nigerian hosting for ABIN's warehouse, backups and DR from 1 Jan 2027. If partners send only aggregated outputs computed in Nigeria (the Q17 pattern), offshore hosting of those outputs is arguable. Expect partners' legal teams to demand onshore hosting anyway.
- **Consent-gated sole-proprietor records:** this is personal data, Level 2. Offshore hosting is legally possible under the NDPA but needs a transfer ground, and the main ground (consent) is fragile. Onshore hosting is the simpler route.
- Practical design: keep the Phase-1 public stack cheap and anywhere, but build it so storage and compute can move to Lagos without a rewrite (containers, Postgres, S3-compatible storage, no proprietary-only analytics). Stand up an onshore tenant before the first partner data arrives.
- CBN Q19 suggests that partner due diligence may ask for the backup in a different city (for example Abuja). Budget for this later.

### Gaps
- The CBN circular text itself (as opposed to the FAQ) was not read. Whether "payment service providers' technology partners" named in it explicitly covers analytics vendors is unconfirmed.
- No NCC rule relevant to ABIN was found. The search returned nothing specific.
- The older CBN Risk-Based Cybersecurity Framework and cloud-guidance specifics were not separately verified. The 2026 circular supersedes them in practice for payment data.
- NITDA CSP certification lists (which Nigerian providers are "certified") were not found.

## Q3. Cloud options and indicative monthly cost

### Takeaway
There is still no full hyperscaler region in Nigeria. AWS has only a **Lagos Local Zone** (EC2/EBS-class services, larger instance sizes, managed RDS apparently not offered), with Cape Town as its parent region. Nigerian VPS and cloud providers are cheap for VMs (roughly US$10-60/month) but thin on managed Postgres and object storage. EU budget providers (Hetzner, DigitalOcean) are the cheapest and simplest option for Phase 1.

### Cited Findings
- AWS launched a Lagos Local Zone in Jan 2023 (zone `af-south-1-los-1a`, parent af-south-1 Cape Town). It added a Direct Connect location in Lagos in May 2023 and a CloudFront edge location in Jun 2023. Cape Town remains AWS's only African region. — [ThisDay](https://www.thisdaylive.com/2023/01/27/aws-launches-new-aws-local-zones-location-in-lagos-nigeria/); [AWS Direct Connect Lagos](https://aws.amazon.com/about-aws/whats-new/2023/05/aws-direct-connect-location-lagos-nigeria); [AWS edge Nigeria](https://aws.amazon.com/about-aws/whats-new/2023/06/aws-edge-location-nigeria); [AWS Local Zones list](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html)
- Lagos Local Zone instance mix: one marketplace vendor says t3.xlarge plus m5/c5/r5 at xlarge and up, and that RDS is not offered there. An aggregator counts 12 instance types. Neither is an AWS primary source. — [aws-pricing.com los-1](https://aws-pricing.com/af-south-1-los-1.html); AWS Marketplace listings (search snippets)
- Nigerian VM pricing (vendor list prices, Naira, VAT excl.):
  - Lineserve builds from ₦15,400/mo (₦4,200 per vCPU, ₦5,600 per GB RAM, ₦70 per GB SSD) — [Lineserve.ng](https://www.lineserve.ng/cloud-servers)
  - OllaCloud: 2 vCPU/4 GB at ₦18,500/mo, 4/8 at ₦36,000; managed Kubernetes claimed — [OllaCloud](https://ollacloud.ollasystems.com/)
  - Suburban Cloud c1.small at ₦20,000/mo — [Suburban Cloud](https://suburbancloud.ng/)
  - AFRICLOUD 1 vCPU/1 GB at ₦28,000/mo — [Techeconomy review](https://techeconomy.ng/africloud-review-testing-its-lagos-cloud-server)
  - HostFirst Lagos 4 vCPU/16 GB at $72/mo — [HostFirst](https://www.hostfirst.com/Lagos-cloud-server-city?page=3)
  - At roughly ₦1,500-1,600 per US$ (my assumption, not verified), ₦18,500 is about $12 and ₦36,000 about $23.
- DigitalOcean Managed PostgreSQL entry tier is about $15.15/mo (1 vCPU, 1 GiB, 10 GiB), then $30.45 at 2 GiB and $60.90 at 4 GiB. HA standby doubles the price. — [cloudcompare.dev](https://cloudcompare.dev/digitalocean-managed-database-pricing); [infratally](https://infratally.com/articles/digitalocean-managed-postgres-deep-dive/) (third-party; verify on digitalocean.com)
- A Lagos-SMB cloud spend benchmark of ₦50,000-150,000/mo comes from an unnamed-provider guide, so it is weak evidence. — [raspibtech](https://www.raspibtech.com/blog/it-infrastructure-services-lagos-guide)

### Inferences
Indicative stacks (US$/month; vendor list prices where cited, otherwise unverified estimates):

| Option | Compute | Managed Postgres | Object storage + backups | Approx total | Data in Nigeria? |
|---|---|---|---|---|---|
| A. EU budget (Hetzner or DigitalOcean Frankfurt/Amsterdam) | ~$5-25 | DO ~$15-30 (Hetzner has none; self-run) | ~$5-10 | **~$30-70** | No; fine for Phase 1 open data |
| B. Hyperscaler South Africa (AWS Cape Town / Azure SA North / GCP Johannesburg) | ~$20-40 | ~$25-60 | ~$5-15 | **~$60-130** (unverified; Africa regions usually cost more than US/EU) | No; still a transfer |
| C. Nigerian VPS/cloud (OllaCloud, Lineserve, Suburban, Africloud, HostFirst) | ~$12-25 | usually self-managed Postgres on the VM | provider-dependent; S3-compatible offerings unverified | **~$30-80** + ops time | Yes |
| D. AWS Lagos Local Zone (EC2 xlarge sizes) + Cape Town for managed services | ~$150+ for an xlarge (unverified) | RDS likely not in Lagos | S3 in Cape Town (offshore) | **>$200**, and only partly onshore | Partly |
| E. Tier-III colocation / private cloud (Rack Centre, MainOne-Equinix LOS, Galaxy Backbone, Layer3, Nobus, Kasi) | quote-based | quote-based | quote-based | likely above budget for a 2-person team | Yes, and the strongest fit for CBN partner diligence |

- Recommended path: run Phase 1 on Option A, with containers, Postgres, S3-compatible storage and IaC, so the stack can move. Before the first consent-gated or partner record arrives, add an onshore Nigerian tenant (Option C, or E if a partner requires certified or sovereign infrastructure). Keep all personal and payment-derived data there, with backups also onshore and ideally in a second city. Only aggregated, non-personal outputs should flow to the public web tier.

### Gaps
- Nobus, Kasi, Layer3, Rack Centre, Galaxy Backbone and MainOne-Equinix pricing were not found. All are quote-based or unpublished.
- Exact 2026 prices for Hetzner (post-2025 increase), AWS af-south-1 RDS/EC2, Azure South Africa North and GCP africa-south1 compute/SQL were not verified in this session.
- No 2025-26 announcement of a full AWS, Azure or Google region in Lagos was found. Status of the AWS Lagos LZ service list was not confirmed from AWS primary pages.
- Which Nigerian providers offer managed Postgres or S3-compatible object storage, and which hold NITDA certification under NCG 2026, is unknown.

## Q4. Managed analytics options in budget

### Takeaway
For Phase 1 public data, BigQuery's free tier (1 TiB query and 10 GiB storage per month) or DuckDB/MotherDuck is enough and very cheap. None of these SaaS warehouses offers a Nigerian region. Once partner payment data arrives, the warehouse itself must be onshore (CBN FAQ Q3 names "data warehouses"). That points to self-hosted Postgres, DuckDB or ClickHouse on Nigerian infrastructure for any restricted data.

### Cited Findings
- BigQuery on-demand: first 1 TiB of query per month free. Johannesburg (africa-south1) is about $7.50/TiB versus $6.25/TiB in US/EU (third-party figure; an older 2024 list showed about $8.18). — [Google BigQuery pricing](https://cloud.google.com/bigquery/pricing); [mastheadata](https://mastheadata.com/bigquery/pricing)
- CBN FAQ Q3 puts "data warehouses" and "reporting databases" holding payment transaction data in scope of localisation. — [CBN FAQ](https://www.cbn.gov.ng/Out/2026/CCD/FAQ%20Data%20Localisation%20Updated%2004-11-2026.pdf)

### Inferences
- Phase 1: use DuckDB (free, embedded) or Postgres. BigQuery's free tier is an option for public data, but it adds lock-in that complicates the later move onshore.
- Phase 2+: self-host the analytical engine (DuckDB, ClickHouse open source, or Postgres with columnar extensions) on Nigerian infrastructure, next to the restricted data.

### Gaps
- MotherDuck and ClickHouse Cloud region lists were not retrieved. My unverified understanding is that MotherDuck runs in AWS us-east-1 and eu-central-1, and ClickHouse Cloud offers no Africa region. Confirm before relying on this.
- BigQuery storage pricing and the exact africa-south1 rate were not confirmed from the primary page.
