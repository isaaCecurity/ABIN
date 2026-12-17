# Disclosure control rules

**Internal.** Do not share the exact parameters with customers or suppliers: knowing them makes attacks easier (Eurostat handbook advice). Sources and reasoning are in [../Research/notes/disclosure-control.md](../Research/notes/disclosure-control.md). These rules apply to every Layer 3 cell (and to lender aggregates) before it reaches `pub_*`. They replace the playbook's "k ≥ 15, ≥ 2 contributors".

## Definitions
- A **cell** is one (LGA or state) × (sector or sub-sector) × period.
- A **contributor** is one merchant. All of a merchant's contributions are combined into one figure ("holdings") before any rule runs.
- A **supplier** is one data partner (a payment processor or a lender). x1 is the largest contribution in the cell, x2 the second largest, and X the cell total.

## Primary rules (a cell is suppressed if any rule fails)
| Rule | Parameter (v0) | Why |
|---|---|---|
| R1 Merchant count | Counts, sums and means need n ≥ 10. Quantiles (p25, median, p75) need n ≥ 20. | Eurostat rule of thumb is 10. ABS uses 10 for medians and 20 for quartiles. |
| R2 Supplier count | ≥ 3 suppliers | With 2, each supplier can subtract its own data and recover the other's. |
| R3 p% rule (merchants) | Unsafe if X − x1 − x2 < p/100 · x1, with **p = 15** | The handbook prefers it to (n,k). It stops the second-largest merchant estimating the largest within 15%. |
| R4 Supplier dominance | Unsafe if one supplier is more than **60%** of the cell total, or if R3 fails with suppliers as the contributors | Stops a dominant supplier's figures being revealed. |
| R5 Lender cells (default index) | ≥ 3 lenders and ≥ 10 loans per cell; aggregates only | Credit Reporting Act risk R-01. |

## Making the numbers safe
- **Quantiles:** publish the mean of the 3–5 values nearest the quantile, never a single merchant's value. Never publish min, max or p95 and above.
- **Rounding:** money to 3 significant figures; counts to the nearest 5. Rounding is deterministic, so the same cell always gives the same output.
- **Small growth bases:** suppress `yoy_volume_growth_pct` if either year's cell fails R1–R4.

## Secondary suppression
- When an LGA cell is suppressed, the state total must not let it be recovered by subtraction. Suppress at least one more LGA cell in the same state, sector and period, choosing the cell with the smallest value. Repeat the same check across the sector to sub-sector hierarchy.
- Check: for every suppressed cell, the recoverable range (from parent totals minus published siblings) must be wider than ±p% of the true value. A property test in `disclosure/` enforces this (task 3.1).
- If the Python version proves too weak, run sdcTable (R) or τ-ARGUS in batch.

## Stability across releases
- Freeze each period's suppression pattern once published. If a cell is revised, the suppression pattern stays the same, so differences between releases leak nothing.
- Every run writes `suppression_log` (run id, parameters hash, cells suppressed by reason). The reasons are internal only.

## Interactive access
- The API and SQL console can see only `pub_*` cells that already passed these rules (D-10). No ad-hoc aggregation runs over restricted data.
- If customers ever ask for ad-hoc queries over restricted data, run a design review first: query auditing, deterministic noise, or differential privacy (OpenDP). Do not build it without updating [threat-model.md](threat-model.md).

## Open points
- No Nigerian (CBN or NBS) disclosure guidance was found. Ask NBS during the permission talks.
- The parameters are v0 choices. Review them with the first suppliers, and record any change in [decisions.md](decisions.md).
