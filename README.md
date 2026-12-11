# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +2.12% |
| B | $19,348.38 | -3.26% | -1.14% |
| C | $19,437.97 | -2.81% | -0.69% |
| VTI | $19,576.62 | -2.12% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $264.27 | $4,685.98 |
| MSFT | long | 9.7891 | $490.34 | $438.5 | $4,292.53 |
| V | long | 7.0021 | $428.44 | $431.27 | $3,019.82 |
| VXUS | long | 38.0228 | $78.9 | $77.95 | $2,963.88 |
| LLY | long | 2.1673 | $1384.23 | $1377.85 | $2,986.17 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $438.5 | $2,682.83 |
| GOOGL | long | 11.0824 | $270.7 | $264.27 | $2,928.74 |
| V | long | 5.8351 | $428.44 | $431.27 | $2,516.51 |
| COST | long | 2.2805 | $1096.26 | $1056.99 | $2,410.45 |
| LLY | long | 1.8061 | $1384.23 | $1377.85 | $2,488.48 |
| VXUS | long | 38.0228 | $78.9 | $77.95 | $2,963.88 |
| VTI | long | 7.0375 | $355.24 | $347.72 | $2,447.08 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-11 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
