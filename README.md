# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +0.16% |
| B | $19,990.61 | -0.05% | +0.11% |
| C | $19,998.35 | -0.01% | +0.15% |
| VTI | $19,968.47 | -0.16% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $279.75 | $3,100.30 |
| MSFT | long | 9.7891 | $490.34 | $454.99 | $2,783.72 |
| V | long | 7.0021 | $428.44 | $439.16 | $2,562.55 |
| VXUS | long | 38.0228 | $78.9 | $79.99 | $3,041.44 |
| LLY | long | 2.1673 | $1384.23 | $1411.77 | $2,549.74 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $454.99 | $2,783.72 |
| GOOGL | long | 11.0824 | $270.7 | $279.75 | $3,100.30 |
| V | long | 5.8351 | $428.44 | $439.16 | $2,562.55 |
| COST | long | 2.2805 | $1096.26 | $1080.71 | $2,464.54 |
| LLY | long | 1.8061 | $1384.23 | $1411.77 | $2,549.74 |
| VXUS | long | 38.0228 | $78.9 | $79.99 | $3,041.44 |
| VTI | long | 7.0375 | $355.24 | $354.68 | $2,496.06 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-09 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
