# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.57% |
| B | $20,189.08 | +0.95% | -1.63% |
| C | $20,100.52 | +0.50% | -2.07% |
| VTI | $20,514.58 | +2.57% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $292.11 | $5,179.64 |
| MSFT | long | 9.789126 | $490.34 | $463.19 | $4,534.23 |
| V | long | 7.002147 | $428.44 | $446.25 | $3,124.71 |
| VXUS | long | 38.022814 | $78.9 | $78.45 | $2,982.89 |
| LLY | long | 2.16727 | $1384.23 | $1342.46 | $2,909.47 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $463.19 | $2,833.89 |
| GOOGL | long | 11.082379 | $270.7 | $292.11 | $3,237.27 |
| V | long | 5.835123 | $428.44 | $446.25 | $2,603.92 |
| COST | long | 2.280481 | $1096.26 | $1050.45 | $2,395.53 |
| LLY | long | 1.806058 | $1384.23 | $1342.46 | $2,424.56 |
| VXUS | long | 38.022814 | $78.9 | $78.45 | $2,982.89 |
| VTI | long | 7.037496 | $355.24 | $364.38 | $2,564.32 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00

Last update: 2026-12-24 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
