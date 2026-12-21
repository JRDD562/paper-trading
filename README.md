# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.80% |
| B | $19,911.42 | -0.44% | -2.24% |
| C | $19,824.70 | -0.88% | -2.68% |
| VTI | $20,359.76 | +1.80% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $290.0 | $5,142.22 |
| MSFT | long | 9.789126 | $490.34 | $459.06 | $4,493.80 |
| V | long | 7.002147 | $428.44 | $432.67 | $3,029.62 |
| VXUS | long | 38.022814 | $78.9 | $77.49 | $2,946.39 |
| LLY | long | 2.16727 | $1384.23 | $1310.98 | $2,841.25 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $459.06 | $2,808.62 |
| GOOGL | long | 11.082379 | $270.7 | $290.0 | $3,213.89 |
| V | long | 5.835123 | $428.44 | $432.67 | $2,524.68 |
| COST | long | 2.280481 | $1096.26 | $1035.0 | $2,360.30 |
| LLY | long | 1.806058 | $1384.23 | $1310.98 | $2,367.71 |
| VXUS | long | 38.022814 | $78.9 | $77.49 | $2,946.39 |
| VTI | long | 7.037496 | $355.24 | $361.63 | $2,544.97 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-21 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
