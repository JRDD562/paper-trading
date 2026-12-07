# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.08% |
| B | $20,120.62 | +0.60% | +0.53% |
| C | $20,120.42 | +0.60% | +0.53% |
| VTI | $20,015.20 | +0.08% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $287.83 | $5,103.75 |
| MSFT | long | 9.7891 | $490.34 | $455.23 | $4,456.30 |
| V | long | 7.0021 | $428.44 | $433.59 | $3,036.06 |
| VXUS | long | 38.0228 | $78.9 | $80.02 | $3,042.59 |
| LLY | long | 2.1673 | $1384.23 | $1422.03 | $3,081.92 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $455.23 | $2,785.19 |
| GOOGL | long | 11.0824 | $270.7 | $287.83 | $3,189.84 |
| V | long | 5.8351 | $428.44 | $433.59 | $2,530.05 |
| COST | long | 2.2805 | $1096.26 | $1097.39 | $2,502.58 |
| LLY | long | 1.8061 | $1384.23 | $1422.03 | $2,568.27 |
| VXUS | long | 38.0228 | $78.9 | $80.02 | $3,042.59 |
| VTI | long | 7.0375 | $355.24 | $355.51 | $2,501.90 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-07 20:34 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
