# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.24% |
| B | $20,223.44 | +1.12% | -1.13% |
| C | $20,242.67 | +1.21% | -1.03% |
| VTI | $20,448.71 | +2.24% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $289.78 | $5,138.32 |
| MSFT | long | 9.7891 | $490.34 | $467.92 | $4,580.52 |
| V | long | 7.0021 | $428.44 | $427.97 | $2,996.69 |
| VXUS | long | 38.0228 | $78.9 | $81.04 | $3,081.37 |
| LLY | long | 2.1673 | $1384.23 | $1396.46 | $3,026.55 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $467.92 | $2,862.83 |
| GOOGL | long | 11.0824 | $270.7 | $289.78 | $3,211.46 |
| V | long | 5.8351 | $428.44 | $427.97 | $2,497.25 |
| COST | long | 2.2805 | $1096.26 | $1101.34 | $2,511.61 |
| LLY | long | 1.8061 | $1384.23 | $1396.46 | $2,522.15 |
| VXUS | long | 38.0228 | $78.9 | $81.04 | $3,081.37 |
| VTI | long | 7.0375 | $355.24 | $363.21 | $2,556.09 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-03 15:08 UTC (prices stockanalysis.com ~10:05 AM EST)

This is a simulation with play money. Nothing here is investment advice.
