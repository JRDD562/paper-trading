# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.


| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.19% |
| B | $20,513.44 | +2.57% | +0.38% |
| C | $20,365.84 | +1.83% | -0.36% |
| VTI | $20,438.01 | +2.19% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $298.5 | $5,292.94 |
| MSFT | long | 9.7891 | $490.34 | $480.86 | $4,707.20 |
| V | long | 7.0021 | $428.44 | $427.72 | $2,994.96 |
| VXUS | long | 38.0228 | $78.9 | $80.56 | $3,063.12 |
| LLY | long | 2.1673 | $1384.23 | $1409.71 | $3,055.22 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $480.86 | $2,942.00 |
| GOOGL | long | 11.0824 | $270.7 | $298.5 | $3,308.09 |
| V | long | 5.8351 | $428.44 | $427.72 | $2,495.80 |
| COST | long | 2.2805 | $1096.26 | $1076.99 | $2,456.06 |
| LLY | long | 1.8061 | $1384.23 | $1409.71 | $2,546.02 |
| VXUS | long | 38.0228 | $78.9 | $80.56 | $3,063.12 |
| VTI | long | 7.0375 | $355.24 | $363.02 | $2,554.75 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-01 15:08 UTC (prices stockanalysis.com ~10:04 AM EST)

This is a simulation with play money. Nothing here is investment advice.
