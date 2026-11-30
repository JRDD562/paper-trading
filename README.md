# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.


| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.90% |
| B | $20,471.97 | +2.36% | +0.46% |
| C | $20,352.01 | +1.76% | -0.14% |
| VTI | $20,380.59 | +1.90% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $292.22 | $5,181.59 |
| MSFT | long | 9.7891 | $490.34 | $488.27 | $4,779.74 |
| V | long | 7.0021 | $428.44 | $429.77 | $3,009.31 |
| VXUS | long | 38.0228 | $78.9 | $80.21 | $3,049.81 |
| LLY | long | 2.1673 | $1384.23 | $1408.0 | $3,051.52 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $488.27 | $2,987.34 |
| GOOGL | long | 11.0824 | $270.7 | $292.22 | $3,238.49 |
| V | long | 5.8351 | $428.44 | $429.77 | $2,507.76 |
| COST | long | 2.2805 | $1096.26 | $1086.66 | $2,478.11 |
| LLY | long | 1.8061 | $1384.23 | $1408.0 | $2,542.93 |
| VXUS | long | 38.0228 | $78.9 | $80.21 | $3,049.81 |
| VTI | long | 7.0375 | $355.24 | $362.0 | $2,547.57 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-11-30 20:36 UTC (prices stockanalysis.com ~3:34 PM EST)

This is a simulation with play money. Nothing here is investment advice.
