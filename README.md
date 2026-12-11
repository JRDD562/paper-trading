# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +1.77% |
| B | $19,444.99 | -2.78% | -1.01% |
| C | $19,506.07 | -2.47% | -0.70% |
| VTI | $19,646.44 | -1.77% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $268.64 | $4,763.47 |
| MSFT | long | 9.7891 | $490.34 | $440.76 | $4,314.66 |
| V | long | 7.0021 | $428.44 | $429.95 | $3,010.57 |
| VXUS | long | 38.0228 | $78.9 | $78.31 | $2,977.57 |
| LLY | long | 2.1673 | $1384.23 | $1374.41 | $2,978.72 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $440.76 | $2,696.66 |
| GOOGL | long | 11.0824 | $270.7 | $268.64 | $2,977.17 |
| V | long | 5.8351 | $428.44 | $429.95 | $2,508.81 |
| COST | long | 2.2805 | $1096.26 | $1055.83 | $2,407.80 |
| LLY | long | 1.8061 | $1384.23 | $1374.41 | $2,482.26 |
| VXUS | long | 38.0228 | $78.9 | $78.31 | $2,977.57 |
| VTI | long | 7.0375 | $355.24 | $348.96 | $2,455.80 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-11 20:36 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
