# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.


| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.65% |
| B | $20,410.27 | +2.05% | -0.59% |
| C | $20,295.98 | +1.48% | -1.17% |
| VTI | $20,529.22 | +2.65% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $299.36 | $5,308.19 |
| MSFT | long | 9.7891 | $490.34 | $476.01 | $4,659.72 |
| V | long | 7.0021 | $428.44 | $425.12 | $2,976.75 |
| VXUS | long | 38.0228 | $78.9 | $80.76 | $3,070.72 |
| LLY | long | 2.1673 | $1384.23 | $1381.87 | $2,994.89 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $476.01 | $2,912.33 |
| GOOGL | long | 11.0824 | $270.7 | $299.36 | $3,317.62 |
| V | long | 5.8351 | $428.44 | $425.12 | $2,480.63 |
| COST | long | 2.2805 | $1096.26 | $1075.56 | $2,452.79 |
| LLY | long | 1.8061 | $1384.23 | $1381.87 | $2,495.74 |
| VXUS | long | 38.0228 | $78.9 | $80.76 | $3,070.72 |
| VTI | long | 7.0375 | $355.24 | $364.64 | $2,566.15 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-01 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
