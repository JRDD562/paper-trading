# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +1.89% |
| B | $19,492.39 | -2.54% | -0.65% |
| C | $19,566.96 | -2.17% | -0.28% |
| VTI | $19,622.23 | -1.89% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $271.37 | $4,811.88 |
| MSFT | long | 9.7891 | $490.34 | $442.29 | $4,329.63 |
| V | long | 7.0021 | $428.44 | $429.1 | $3,004.62 |
| VXUS | long | 38.0228 | $78.9 | $78.39 | $2,980.61 |
| LLY | long | 2.1673 | $1384.23 | $1368.38 | $2,965.65 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $442.29 | $2,706.02 |
| GOOGL | long | 11.0824 | $270.7 | $271.37 | $3,007.43 |
| V | long | 5.8351 | $428.44 | $429.1 | $2,503.85 |
| COST | long | 2.2805 | $1096.26 | $1072.1 | $2,444.90 |
| LLY | long | 1.8061 | $1384.23 | $1368.38 | $2,471.37 |
| VXUS | long | 38.0228 | $78.9 | $78.39 | $2,980.61 |
| VTI | long | 7.0375 | $355.24 | $348.53 | $2,452.78 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-10 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
