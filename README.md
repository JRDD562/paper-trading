# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +2.95% |
| B | $19,218.91 | -3.91% | -0.95% |
| C | $19,247.27 | -3.76% | -0.81% |
| VTI | $19,409.41 | -2.95% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $267.66 | $4,746.10 |
| MSFT | long | 9.7891 | $490.34 | $431.17 | $4,220.78 |
| V | long | 7.0021 | $428.44 | $423.74 | $2,967.09 |
| VXUS | long | 38.0228 | $78.9 | $77.1 | $2,931.56 |
| LLY | long | 2.1673 | $1384.23 | $1362.72 | $2,953.38 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $431.17 | $2,637.99 |
| GOOGL | long | 11.0824 | $270.7 | $267.66 | $2,966.31 |
| V | long | 5.8351 | $428.44 | $423.74 | $2,472.58 |
| COST | long | 2.2805 | $1096.26 | $1031.14 | $2,351.50 |
| LLY | long | 1.8061 | $1384.23 | $1362.72 | $2,461.15 |
| VXUS | long | 38.0228 | $78.9 | $77.1 | $2,931.56 |
| VTI | long | 7.0375 | $355.24 | $344.75 | $2,426.18 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-15 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
