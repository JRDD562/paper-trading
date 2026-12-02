# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.78% |
| B | $20,414.03 | +2.07% | -0.71% |
| C | $20,364.23 | +1.82% | -0.96% |
| VTI | $20,556.81 | +2.78% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $291.69 | $5,172.19 |
| MSFT | long | 9.7891 | $490.34 | $476.96 | $4,669.02 |
| V | long | 7.0021 | $428.44 | $433.46 | $3,035.15 |
| VXUS | long | 38.0228 | $78.9 | $81.13 | $3,084.79 |
| LLY | long | 2.1673 | $1384.23 | $1408.63 | $3,052.88 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $476.96 | $2,918.14 |
| GOOGL | long | 11.0824 | $270.7 | $291.69 | $3,232.62 |
| V | long | 5.8351 | $428.44 | $433.46 | $2,529.29 |
| COST | long | 2.2805 | $1096.26 | $1090.0 | $2,485.72 |
| LLY | long | 1.8061 | $1384.23 | $1408.63 | $2,544.07 |
| VXUS | long | 38.0228 | $78.9 | $81.13 | $3,084.79 |
| VTI | long | 7.0375 | $355.24 | $365.13 | $2,569.60 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-02 20:36 UTC (prices stockanalysis.com ~3:34 PM EST)

This is a simulation with play money. Nothing here is investment advice.
