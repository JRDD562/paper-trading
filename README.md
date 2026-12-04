# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.10% |
| B | $19,972.98 | -0.14% | -1.23% |
| C | $20,070.02 | +0.35% | -0.74% |
| VTI | $20,219.01 | +1.10% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $284.25 | $5,040.27 |
| MSFT | long | 9.7891 | $490.34 | $447.21 | $4,377.80 |
| V | long | 7.0021 | $428.44 | $430.59 | $3,015.05 |
| VXUS | long | 38.0228 | $78.9 | $80.42 | $3,057.79 |
| LLY | long | 2.1673 | $1384.23 | $1422.1 | $3,082.07 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $447.21 | $2,736.12 |
| GOOGL | long | 11.0824 | $270.7 | $284.25 | $3,150.17 |
| V | long | 5.8351 | $428.44 | $430.59 | $2,512.55 |
| COST | long | 2.2805 | $1096.26 | $1103.98 | $2,517.61 |
| LLY | long | 1.8061 | $1384.23 | $1422.1 | $2,568.40 |
| VXUS | long | 38.0228 | $78.9 | $80.42 | $3,057.79 |
| VTI | long | 7.0375 | $355.24 | $359.13 | $2,527.38 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-04 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
