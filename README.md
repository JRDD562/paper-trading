# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.38% |
| B | $20,293.55 | +1.47% | +1.08% |
| C | $20,229.29 | +1.15% | +0.76% |
| VTI | $20,076.57 | +0.38% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $286.74 | $5,084.42 |
| MSFT | long | 9.7891 | $490.34 | $469.84 | $4,599.32 |
| V | long | 7.0021 | $428.44 | $435.97 | $3,052.73 |
| VXUS | long | 38.0228 | $78.9 | $79.95 | $3,039.92 |
| LLY | long | 2.1673 | $1384.23 | $1438.29 | $3,117.16 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $469.84 | $2,874.58 |
| GOOGL | long | 11.0824 | $270.7 | $286.74 | $3,177.76 |
| V | long | 5.8351 | $428.44 | $435.97 | $2,543.94 |
| COST | long | 2.2805 | $1096.26 | $1090.07 | $2,485.88 |
| LLY | long | 1.8061 | $1384.23 | $1438.29 | $2,597.64 |
| VXUS | long | 38.0228 | $78.9 | $79.95 | $3,039.92 |
| VTI | long | 7.0375 | $355.24 | $356.6 | $2,509.57 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-08 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
