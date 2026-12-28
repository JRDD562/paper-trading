# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.47% |
| B | $20,179.26 | +0.90% | -1.58% |
| C | $20,101.50 | +0.51% | -1.97% |
| VTI | $20,494.88 | +2.47% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $290.69 | $5,154.46 |
| MSFT | long | 9.789126 | $490.34 | $464.3 | $4,545.09 |
| V | long | 7.002147 | $428.44 | $447.14 | $3,130.94 |
| VXUS | long | 38.022814 | $78.9 | $78.08 | $2,968.82 |
| LLY | long | 2.16727 | $1384.23 | $1348.15 | $2,921.81 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $464.3 | $2,840.68 |
| GOOGL | long | 11.082379 | $270.7 | $290.69 | $3,221.54 |
| V | long | 5.835123 | $428.44 | $447.14 | $2,609.12 |
| COST | long | 2.280481 | $1096.26 | $1055.26 | $2,406.50 |
| LLY | long | 1.806058 | $1384.23 | $1348.15 | $2,434.84 |
| VXUS | long | 38.022814 | $78.9 | $78.08 | $2,968.82 |
| VTI | long | 7.037496 | $355.24 | $364.03 | $2,561.86 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00

Last update: 2026-12-28 20:35 UTC (prices stockanalysis.com ~3:33 PM EST). Game ends after today's close; final tally on next run.

This is a simulation with play money. Nothing here is investment advice.
