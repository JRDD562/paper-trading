# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +2.60% |
| B | $19,269.24 | -3.65% | -1.05% |
| C | $19,325.09 | -3.37% | -0.77% |
| VTI | $19,479.23 | -2.60% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $267.68 | $4,746.45 |
| MSFT | long | 9.7891 | $490.34 | $428.78 | $4,197.38 |
| V | long | 7.0021 | $428.44 | $430.15 | $3,011.97 |
| VXUS | long | 38.0228 | $78.9 | $77.63 | $2,951.71 |
| LLY | long | 2.1673 | $1384.23 | $1366.57 | $2,961.73 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $428.78 | $2,623.36 |
| GOOGL | long | 11.0824 | $270.7 | $267.68 | $2,966.53 |
| V | long | 5.8351 | $428.44 | $430.15 | $2,509.98 |
| COST | long | 2.2805 | $1096.26 | $1039.48 | $2,370.51 |
| LLY | long | 1.8061 | $1384.23 | $1366.57 | $2,468.10 |
| VXUS | long | 38.0228 | $78.9 | $77.63 | $2,951.71 |
| VTI | long | 7.0375 | $355.24 | $345.99 | $2,434.90 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-14 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
