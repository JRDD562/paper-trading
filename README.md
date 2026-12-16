# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +4.10% |
| B | $18,834.62 | -5.83% | -1.88% |
| C | $18,873.15 | -5.63% | -1.67% |
| VTI | $19,179.15 | -4.10% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $260.71 | $4,622.86 |
| MSFT | long | 9.7891 | $490.34 | $420.43 | $4,115.64 |
| V | long | 7.0021 | $428.44 | $414.48 | $2,902.25 |
| VXUS | long | 38.0228 | $78.9 | $76.38 | $2,904.18 |
| LLY | long | 2.1673 | $1384.23 | $1333.33 | $2,889.69 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $420.43 | $2,572.28 |
| GOOGL | long | 11.0824 | $270.7 | $260.71 | $2,889.29 |
| V | long | 5.8351 | $428.44 | $414.48 | $2,418.54 |
| COST | long | 2.2805 | $1096.26 | $1001.28 | $2,283.40 |
| LLY | long | 1.8061 | $1384.23 | $1333.33 | $2,408.07 |
| VXUS | long | 38.0228 | $78.9 | $76.38 | $2,904.18 |
| VTI | long | 7.0375 | $355.24 | $340.66 | $2,397.39 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-16 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
