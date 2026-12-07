# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.71% |
| B | $20,183.90 | +0.92% | +0.21% |
| C | $20,207.76 | +1.04% | +0.33% |
| VTI | $20,141.31 | +0.71% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $289.36 | $5,130.88 |
| MSFT | long | 9.7891 | $490.34 | $456.35 | $4,467.27 |
| V | long | 7.0021 | $428.44 | $436.74 | $3,058.12 |
| VXUS | long | 38.0228 | $78.9 | $80.15 | $3,047.53 |
| LLY | long | 2.1673 | $1384.23 | $1421.19 | $3,080.10 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $456.35 | $2,792.04 |
| GOOGL | long | 11.0824 | $270.7 | $289.36 | $3,206.80 |
| V | long | 5.8351 | $428.44 | $436.74 | $2,548.43 |
| COST | long | 2.2805 | $1096.26 | $1108.78 | $2,528.55 |
| LLY | long | 1.8061 | $1384.23 | $1421.19 | $2,566.75 |
| VXUS | long | 38.0228 | $78.9 | $80.15 | $3,047.53 |
| VTI | long | 7.0375 | $355.24 | $357.75 | $2,517.66 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-07 15:10 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
