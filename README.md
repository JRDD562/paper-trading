# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.80% |
| B | $20,403.95 | +2.02% | -0.78% |
| C | $20,341.48 | +1.71% | -1.10% |
| VTI | $20,560.75 | +2.80% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $293.77 | $5,209.07 |
| MSFT | long | 9.7891 | $490.34 | $473.43 | $4,634.47 |
| V | long | 7.0021 | $428.44 | $431.04 | $3,018.21 |
| VXUS | long | 38.0228 | $78.9 | $81.13 | $3,084.79 |
| LLY | long | 2.1673 | $1384.23 | $1410.72 | $3,057.41 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $473.43 | $2,896.54 |
| GOOGL | long | 11.0824 | $270.7 | $293.77 | $3,255.67 |
| V | long | 5.8351 | $428.44 | $431.04 | $2,515.17 |
| COST | long | 2.2805 | $1096.26 | $1083.71 | $2,471.38 |
| LLY | long | 1.8061 | $1384.23 | $1410.72 | $2,547.84 |
| VXUS | long | 38.0228 | $78.9 | $81.13 | $3,084.79 |
| VTI | long | 7.0375 | $355.24 | $365.2 | $2,570.09 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-02 15:06 UTC (prices stockanalysis.com ~10:05 AM EST)

This is a simulation with play money. Nothing here is investment advice.
