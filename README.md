# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.79% |
| B | $20,345.63 | +1.73% | +0.94% |
| C | $20,265.73 | +1.33% | +0.54% |
| VTI | $20,157.08 | +0.79% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $285.75 | $5,066.86 |
| MSFT | long | 9.7891 | $490.34 | $476.81 | $4,667.55 |
| V | long | 7.0021 | $428.44 | $437.31 | $3,062.11 |
| VXUS | long | 38.0228 | $78.9 | $80.3 | $3,053.23 |
| LLY | long | 2.1673 | $1384.23 | $1428.47 | $3,095.88 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $476.81 | $2,917.22 |
| GOOGL | long | 11.0824 | $270.7 | $285.75 | $3,166.79 |
| V | long | 5.8351 | $428.44 | $437.31 | $2,551.76 |
| COST | long | 2.2805 | $1096.26 | $1086.26 | $2,477.20 |
| LLY | long | 1.8061 | $1384.23 | $1428.47 | $2,579.90 |
| VXUS | long | 38.0228 | $78.9 | $80.3 | $3,053.23 |
| VTI | long | 7.0375 | $355.24 | $358.03 | $2,519.63 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-08 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
