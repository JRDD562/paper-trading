# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.43% |
| B | $19,997.66 | -0.01% | -1.44% |
| C | $19,923.26 | -0.38% | -1.81% |
| VTI | $20,286.00 | +1.43% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $289.81 | $5,138.85 |
| MSFT | long | 9.789126 | $490.34 | $458.7 | $4,490.27 |
| V | long | 7.002147 | $428.44 | $441.45 | $3,091.10 |
| VXUS | long | 38.022814 | $78.9 | $77.64 | $2,952.09 |
| LLY | long | 2.16727 | $1384.23 | $1322.96 | $2,867.21 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $458.7 | $2,806.42 |
| GOOGL | long | 11.082379 | $270.7 | $289.81 | $3,211.78 |
| V | long | 5.835123 | $428.44 | $441.45 | $2,575.92 |
| COST | long | 2.280481 | $1096.26 | $1049.7 | $2,393.82 |
| LLY | long | 1.806058 | $1384.23 | $1322.96 | $2,389.34 |
| VXUS | long | 38.022814 | $78.9 | $77.64 | $2,952.09 |
| VTI | long | 7.037496 | $355.24 | $360.32 | $2,535.75 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-23 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
