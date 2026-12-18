# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.07% |
| B | $19,407.96 | -2.96% | -3.03% |
| C | $19,406.51 | -2.97% | -3.04% |
| VTI | $20,013.51 | +0.07% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $277.33 | $4,917.56 |
| MSFT | long | 9.7891 | $490.34 | $444.84 | $4,354.59 |
| V | long | 7.0021 | $428.44 | $429.34 | $3,006.30 |
| VXUS | long | 38.0228 | $78.9 | $76.53 | $2,909.89 |
| LLY | long | 2.1673 | $1384.23 | $1301.0 | $2,819.62 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $444.84 | $2,721.62 |
| GOOGL | long | 11.0824 | $270.7 | $277.33 | $3,073.48 |
| V | long | 5.8351 | $428.44 | $429.34 | $2,505.25 |
| COST | long | 2.2805 | $1096.26 | $1028.25 | $2,344.90 |
| LLY | long | 1.8061 | $1384.23 | $1301.0 | $2,349.68 |
| VXUS | long | 38.0228 | $78.9 | $76.53 | $2,909.89 |
| VTI | long | 7.0375 | $355.24 | $355.48 | $2,501.69 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-18 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
