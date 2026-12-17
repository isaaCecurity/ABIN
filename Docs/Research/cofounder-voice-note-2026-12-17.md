# Co-founder voice note: analysis (2026-12-17)

**Source:** a voice note from the co-founder (who owns the idea) to Isaac, sent on 17 Dec 2026 after they finished a new strategy document. This file is an analysis of that note, written to prepare for a call. It is not a decision record: decisions go in [../Design/decisions.md](../Design/decisions.md) after the call.

**Transcription note:** "on eBay, prompt, make queries" almost certainly means "on **ABIN**, prompt, make queries".

## What the co-founder said
1. **Start lean, not with the full BigQuery vision.** Get into the market with the smallest useful version.
2. **Roll out in two steps.**
   - **Traction first:** a tool that needs the fewest permissions, which analysts and researchers can start using straight away ("on the go") and give feedback on. The survey of analysts is still running.
   - **Then narrow down:** public data spans too many industries (health, agriculture, education, real estate, economy), and starting that wide won't build domain expertise. Their research picked **SME credit and merchant intelligence**. It scored best on pain, willingness to pay and low regulatory burden. Enigma started in the same niche.
3. **Long-term goal: ABIN becomes how private data holders earn money from their data.** About 8 in 10 SMEs use Moniepoint or OPay, and those companies hold data that analysts cannot reach. ABIN would anonymize it, make it available for research, and **pay the providers** for it.
4. **Use case.** A lender walks into an LGA, sees a hotel, queries ABIN, and sees how hotels in that area are performing. This is how Enigma and Dun & Bradstreet are used in the US.

## Where it matches the current plan
- Lean first, then the SME credit and merchant niche: this is D-01, the playbook wedge.
- Few permissions to start: Phase 1 uses only World Bank CC BY data.
- Partnering with fintechs: Phase 2 brings in suppliers; Phase 4 adds a marketplace with revenue share.
- "On the go": the frontend is already designed for mobile networks ([architecture/09](../Design/architecture/09-frontend-and-accessibility.md)).

## Six points to settle on the call

**1. Who Phase 1 is for, and how open it is.**
- The plan has an invite-only private preview for lenders acting as design partners. The voice note describes analysts using it freely to build traction, which means public sign-up or a waitlist.
- If Phase 1 is open, it needs self-service sign-up, a free tier with quotas, protection against bot sign-ups and scraping, and cost caps. That is Phase 3 work brought forward, about 1–2 weeks more.
- Also confirm whether the first tool is **SME-focused** (sector and LGA business data) or broad across all industries. Recommendation: SME-focused public data, so one product serves both steps.

**2. Moniepoint and OPay concentration versus the disclosure rules.**
- This is the biggest risk the note exposes. [../Design/disclosure-control.md](../Design/disclosure-control.md) requires at least 3 suppliers per published cell, and no single supplier above 60% of a cell. If two providers hold about 80% of the market, many LGA × sector cells would be suppressed.
- Options:
  - Each provider agrees in writing that its own share may be revealed. Merchant-level protection still applies, because that is the legal requirement.
  - Publish at a coarser level, such as state instead of LGA.
  - Both.
- This also belongs in supplier negotiations.

**3. "We don't know where it's coming from" versus provenance.**
- Showing the source and a confidence score on every number is part of the moat.
- Both goals can be met without naming the provider, for example: "Aggregated from 3 licensed payment providers, confidence 0.86". Confirm this is what was meant.

**4. "For research purposes" versus lenders' commercial use.**
- If providers or merchants agree only to research use, lenders using the data in underwriting is a different, commercial purpose. Supplier contracts and the NDPA lawful basis must cover it explicitly.
- Moniepoint and OPay are CBN-regulated, so the CBN rule that payment data stays in Nigeria applies to anything they send. The design already covers this (D-13).

**5. "Insight about the hotel" versus "hotels in the region".**
- Hotels in the region: peer benchmarks, Phases 1–2, no personal data.
- One specific hotel's performance: business-level data. That needs consent, belongs to Phase 3, and edges toward credit reporting.
- Dun & Bradstreet is partly a credit bureau, and under the Credit Reporting Act 2017 that needs a CBN licence (risk R-01). Use it as inspiration only, not as a model to copy without a lawyer.

**6. "Prompt": does the co-founder want questions in plain English?**
- "Prompt, make queries" suggests users type questions in plain English, not SQL. That would be a new feature: an AI assistant that turns a question into a query, run only against the published release that has already passed disclosure control.
- The architecture can take it: it would sit in front of the SQL sandbox ([architecture/03 §3.9](../Design/architecture/03-application.md)). It also brings an AI vendor (an NDPA processor), cost per question, and accuracy risk.
- Decide whether it belongs in Phase 1 or later.

**Also ask: paying providers, and when?** The design has a revenue share only in Phase 4. If suppliers expect payment from the first deal, a simple payout ledger moves into Phase 2. That ledger must be append-only and use decimal amounts (engineering rules).

## Reply draft for the co-founder
> Here's what I understood: we start lean. First, a low-permission tool on public data that analysts can use straight away and give feedback on, focused on SMEs rather than every industry. Then we go deeper into SME credit and merchant intelligence for lenders, as Enigma did. Long term, we become the layer where data holders like Moniepoint and OPay share anonymized, aggregated data and get paid for it, so a lender can see how businesses such as hotels are performing in a given LGA.
>
> For our call, I'd like to settle six things:
> 1. Is the first version open to any analyst, or invite-only?
> 2. Since Moniepoint and OPay dominate, will they agree to their own share showing in published figures?
> 3. Do we name data sources or not?
> 4. Do provider agreements cover lenders using the data commercially, not just research?
> 5. Is looking up one specific business in scope, and when?
> 6. Do you want people to ask questions in plain English?
>
> Also, please send me the document you just finished so I can add it to the plan.

## After the call
- Record each answer as a decision in [../Design/decisions.md](../Design/decisions.md).
- Update [../Design/system-plan.md](../Design/system-plan.md), [../Design/disclosure-control.md](../Design/disclosure-control.md) and the architecture where the answers change them.
- Add the co-founder's new strategy document to `Docs/Research/` and check the plan against it.
