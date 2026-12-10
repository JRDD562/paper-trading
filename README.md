# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +0.07% |
| B | $19,885.63 | -0.57% | -0.50% |
| C | $19,888.56 | -0.56% | -0.49% |
| VTI | $19,986.49 | -0.07% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $279.57 | $4,957.28 |
| MSFT | long | 9.7891 | $490.34 | $457.05 | $4,474.12 |
| V | long | 7.0021 | $428.44 | $432.89 | $3,031.16 |
| VXUS | long | 38.0228 | $78.9 | $79.52 | $3,023.57 |
| LLY | long | 2.1673 | $1384.23 | $1384.0 | $2,999.50 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $457.05 | $2,796.33 |
| GOOGL | long | 11.0824 | $270.7 | $279.57 | $3,098.30 |
| V | long | 5.8351 | $428.44 | $432.89 | $2,525.97 |
| COST | long | 2.2805 | $1096.26 | $1072.8 | $2,446.50 |
| LLY | long | 1.8061 | $1384.23 | $1384.0 | $2,499.58 |
| VXUS | long | 38.0228 | $78.9 | $79.52 | $3,023.57 |
| VTI | long | 7.0375 | $355.24 | $355.0 | $2,498.31 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-10 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
