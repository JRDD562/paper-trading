# Paper Trading Simulation vs VTI — FINAL RESULTS

Game: $20,000 per account, started 2026-11-27, ended after the 2026-12-28 close. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover. Built for a 5-year horizon, so its 1-month result is only an early read.

| Account | Final value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.46% |
| B | $20,160.86 | +0.80% | -1.66% |
| C | $20,084.22 | +0.42% | -2.04% |
| VTI | $20,492.62 | +2.46% | - |

### Final holdings (2026-12-28 close)
**A**: cash $20,000.00.
**B**: GOOGL 17.731806 @ $290.16 ($5,145.1); MSFT 9.789126 @ $463.73 ($4,539.6); V 7.002147 @ $447.08 ($3,130.5); VXUS 38.022814 @ $78.11 ($2,969.9); LLY 2.16727 @ $1,346.24 ($2,917.6); cash $1,458.14.
**C**: MSFT 6.118204 ($2,837.2); GOOGL 11.082379 ($3,215.6); V 5.835123 ($2,608.7); COST 2.280481 ($2,401.5); LLY 1.806058 ($2,431.4); VXUS 38.022814 ($2,969.9); VTI 7.037496 ($2,561.5); cash $1,058.14.

Total fees: A $0.00 | B $0.00 | C $0.00

### Summary and lessons
- No account beat VTI; all three trailed a steadily rising market (+2.46%). Best was B, then C, then A (all-cash).
- Best trade: GOOGL (+7.2%) in B and C. Worst: MSFT (-5.4%). Neither account made any trade after the initial build; no shorts were used. Fees were zero.
- Lessons: a month with no clear overreaction favored simply being invested in the broad market; cash (A) and stock-picking concentration (B, C) both lagged an index that drifted up. Idle patience has an opportunity cost when markets trend.

Last update: 2026-12-29 15:10 UTC. All accounts finished.

This is a simulation with play money. Nothing here is investment advice.
