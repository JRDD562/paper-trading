# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.76% |
| B | $20,147.98 | +0.74% | -1.02% |
| C | $20,221.28 | +1.11% | -0.66% |
| VTI | $20,352.44 | +1.76% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $287.37 | $5,095.59 |
| MSFT | long | 9.7891 | $490.34 | $457.24 | $4,475.98 |
| V | long | 7.0021 | $428.44 | $434.98 | $3,045.79 |
| VXUS | long | 38.0228 | $78.9 | $80.81 | $3,072.62 |
| LLY | long | 2.1673 | $1384.23 | $1410.99 | $3,058.00 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $457.24 | $2,797.49 |
| GOOGL | long | 11.0824 | $270.7 | $287.37 | $3,184.74 |
| V | long | 5.8351 | $428.44 | $434.98 | $2,538.16 |
| COST | long | 2.2805 | $1096.26 | $1112.0 | $2,535.89 |
| LLY | long | 1.8061 | $1384.23 | $1410.99 | $2,548.33 |
| VXUS | long | 38.0228 | $78.9 | $80.81 | $3,072.62 |
| VTI | long | 7.0375 | $355.24 | $361.5 | $2,544.05 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-04 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
