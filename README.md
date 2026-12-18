# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.26% |
| B | $19,638.67 | -1.81% | -3.06% |
| C | $19,615.12 | -1.92% | -3.18% |
| VTI | $20,251.10 | +1.26% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $282.91 | $5,016.51 |
| MSFT | long | 9.7891 | $490.34 | $453.11 | $4,435.55 |
| V | long | 7.0021 | $428.44 | $428.93 | $3,003.43 |
| VXUS | long | 38.0228 | $78.9 | $77.11 | $2,931.94 |
| LLY | long | 2.1673 | $1384.23 | $1315.59 | $2,851.24 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $453.11 | $2,772.22 |
| GOOGL | long | 11.0824 | $270.7 | $282.91 | $3,135.32 |
| V | long | 5.8351 | $428.44 | $428.93 | $2,502.86 |
| COST | long | 2.2805 | $1096.26 | $1037.22 | $2,365.36 |
| LLY | long | 1.8061 | $1384.23 | $1315.59 | $2,376.03 |
| VXUS | long | 38.0228 | $78.9 | $77.11 | $2,931.94 |
| VTI | long | 7.0375 | $355.24 | $359.7 | $2,531.39 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-18 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
