# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.66% |
| B | $20,249.33 | +1.25% | -1.42% |
| C | $20,263.31 | +1.32% | -1.35% |
| VTI | $20,532.60 | +2.66% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $291.22 | $5,163.86 |
| MSFT | long | 9.7891 | $490.34 | $467.35 | $4,574.95 |
| V | long | 7.0021 | $428.44 | $428.75 | $3,002.17 |
| VXUS | long | 38.0228 | $78.9 | $81.24 | $3,088.97 |
| LLY | long | 2.1673 | $1384.23 | $1393.17 | $3,019.38 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $467.35 | $2,859.34 |
| GOOGL | long | 11.0824 | $270.7 | $291.22 | $3,227.41 |
| V | long | 5.8351 | $428.44 | $428.75 | $2,501.81 |
| COST | long | 2.2805 | $1096.26 | $1097.6 | $2,503.06 |
| LLY | long | 1.8061 | $1384.23 | $1393.17 | $2,516.15 |
| VXUS | long | 38.0228 | $78.9 | $81.24 | $3,088.97 |
| VTI | long | 7.0375 | $355.24 | $364.7 | $2,566.57 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-03 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
