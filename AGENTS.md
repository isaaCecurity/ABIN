# ABIN: where things live

ABIN (African Business Identity Network) is a data layer for Nigerian businesses that you query, launching in Nigeria first. Its first users are lenders and risk teams, who use it for sector and LGA benchmarks. It is not a lender and not a credit bureau.

| For | Go to |
|---|---|
| The business idea | `Docs/Research/ABIN_Business_Plan_v3.pdf`, `Docs/Research/ABIN_SME_Credit_Strategy_Playbook.pdf` |
| The approved system plan (phases, architecture, task list with checks) | [Docs/Design/system-plan.md](Docs/Design/system-plan.md) |
| Research behind the plan (law, licences, hosting, privacy, stack) | [Docs/Research/notes/](Docs/Research/notes/) |
| Design documents (decisions, risks, licensing log, data map, threat model, schema) | [Docs/Design/](Docs/Design/) |
| Detailed architecture (edge, app, data platform, security, reliability, observability, delivery, frontend and accessibility, hosting and scaling, code structure) | [Docs/Design/architecture/](Docs/Design/architecture/README.md) |
| Open questions (product, suppliers, company, technical) | [Docs/Design/open-questions.md](Docs/Design/open-questions.md) |
| Open legal questions, written as a brief for counsel | [Docs/Legal/legal-open-items.md](Docs/Legal/legal-open-items.md) |
| Engineering rules (local only, not in git) | `.claude/skills/abin-engineering/SKILL.md` |

## Rules that always apply
- Ingest only data whose licence-log row is GREEN or has written permission. No scraping.
- Partner payment data and personal data are hosted in Nigeria (CBN rule from 1 Jan 2027; NDPA).
- Published aggregates pass disclosure control (see the plan, §2).
- Every change is a pull request that a person reads, and every task names its check.
- Nothing here is legal advice. Legal points open in `Docs/Design/risks.md` need a Nigerian lawyer.
