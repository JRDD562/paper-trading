# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.06% |
| B | $20,221.34 | +1.11% | +0.05% |
| C | $20,187.05 | +0.94% | -0.12% |
| VTI | $20,211.69 | +1.06% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $284.75 | $5,049.13 |
| MSFT | long | 9.7891 | $490.34 | $464.93 | $4,551.26 |
| V | long | 7.0021 | $428.44 | $440.61 | $3,085.22 |
| VXUS | long | 38.0228 | $78.9 | $80.64 | $3,066.16 |
| LLY | long | 2.1673 | $1384.23 | $1416.33 | $3,069.57 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $464.93 | $2,844.54 |
| GOOGL | long | 11.0824 | $270.7 | $284.75 | $3,155.71 |
| V | long | 5.8351 | $428.44 | $440.61 | $2,571.01 |
| COST | long | 2.2805 | $1096.26 | $1081.0 | $2,465.20 |
| LLY | long | 1.8061 | $1384.23 | $1416.33 | $2,557.97 |
| VXUS | long | 38.0228 | $78.9 | $80.64 | $3,066.16 |
| VTI | long | 7.0375 | $355.24 | $359.0 | $2,526.46 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-09 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
