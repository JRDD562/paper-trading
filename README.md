# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +1.19% |
| B | $19,307.67 | -3.46% | -2.27% |
| C | $19,292.65 | -3.54% | -2.35% |
| VTI | $19,762.41 | -1.19% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $275.29 | $4,881.39 |
| MSFT | long | 9.7891 | $490.34 | $435.46 | $4,262.77 |
| V | long | 7.0021 | $428.44 | $420.35 | $2,943.35 |
| VXUS | long | 38.0228 | $78.9 | $77.81 | $2,958.56 |
| LLY | long | 2.1673 | $1384.23 | $1320.37 | $2,861.60 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $435.46 | $2,664.23 |
| GOOGL | long | 11.0824 | $270.7 | $275.29 | $3,050.87 |
| V | long | 5.8351 | $428.44 | $420.35 | $2,452.79 |
| COST | long | 2.2805 | $1096.26 | $1013.49 | $2,311.24 |
| LLY | long | 1.8061 | $1384.23 | $1320.37 | $2,384.66 |
| VXUS | long | 38.0228 | $78.9 | $77.81 | $2,958.56 |
| VTI | long | 7.0375 | $355.24 | $351.02 | $2,470.30 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-17 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
