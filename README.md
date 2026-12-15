# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +3.70% |
| B | $19,008.21 | -4.96% | -1.26% |
| C | $19,054.07 | -4.73% | -1.03% |
| VTI | $19,260.78 | -3.70% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $263.63 | $4,674.64 |
| MSFT | long | 9.7891 | $490.34 | $424.25 | $4,153.04 |
| V | long | 7.0021 | $428.44 | $418.16 | $2,928.02 |
| VXUS | long | 38.0228 | $78.9 | $76.84 | $2,921.67 |
| LLY | long | 2.1673 | $1384.23 | $1352.32 | $2,930.84 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $424.25 | $2,595.65 |
| GOOGL | long | 11.0824 | $270.7 | $263.63 | $2,921.65 |
| V | long | 5.8351 | $428.44 | $418.16 | $2,440.02 |
| COST | long | 2.2805 | $1096.26 | $1019.57 | $2,325.11 |
| LLY | long | 1.8061 | $1384.23 | $1352.32 | $2,442.37 |
| VXUS | long | 38.0228 | $78.9 | $76.84 | $2,921.67 |
| VTI | long | 7.0375 | $355.24 | $342.11 | $2,407.60 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-15 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
