# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.62% |
| B | $20,305.22 | +1.53% | -0.10% |
| C | $20,228.30 | +1.14% | -0.48% |
| VTI | $20,324.29 | +1.62% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $283.19 | $5,021.47 |
| MSFT | long | 9.7891 | $490.34 | $492.94 | $4,825.45 |
| V | long | 7.0021 | $428.44 | $427.43 | $2,992.93 |
| VXUS | long | 38.0228 | $78.9 | $80.0 | $3,041.83 |
| LLY | long | 2.1673 | $1384.23 | $1395.09 | $3,023.54 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $492.94 | $3,015.91 |
| GOOGL | long | 11.0824 | $270.7 | $283.19 | $3,138.42 |
| V | long | 5.8351 | $428.44 | $427.43 | $2,494.11 |
| COST | long | 2.2805 | $1096.26 | $1086.56 | $2,477.88 |
| LLY | long | 1.8061 | $1384.23 | $1395.09 | $2,519.61 |
| VXUS | long | 38.0228 | $78.9 | $80.0 | $3,041.83 |
| VTI | long | 7.0375 | $355.24 | $361.0 | $2,540.54 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-11-30 15:10 UTC (prices stockanalysis.com ~10:04 AM EST)

This is a simulation with play money. Nothing here is investment advice.
