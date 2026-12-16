# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +3.10% |
| B | $18,994.19 | -5.03% | -1.92% |
| C | $19,038.56 | -4.81% | -1.70% |
| VTI | $19,379.01 | -3.10% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $265.8 | $4,713.11 |
| MSFT | long | 9.7891 | $490.34 | $423.95 | $4,150.10 |
| V | long | 7.0021 | $428.44 | $418.31 | $2,929.07 |
| VXUS | long | 38.0228 | $78.9 | $76.93 | $2,925.10 |
| LLY | long | 2.1673 | $1384.23 | $1327.39 | $2,876.81 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $423.95 | $2,593.81 |
| GOOGL | long | 11.0824 | $270.7 | $265.8 | $2,945.70 |
| V | long | 5.8351 | $428.44 | $418.31 | $2,440.89 |
| COST | long | 2.2805 | $1096.26 | $1014.41 | $2,313.34 |
| LLY | long | 1.8061 | $1384.23 | $1327.39 | $2,397.34 |
| VXUS | long | 38.0228 | $78.9 | $76.93 | $2,925.10 |
| VTI | long | 7.0375 | $355.24 | $344.21 | $2,422.38 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-16 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
