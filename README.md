# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +1.23% |
| B | $19,501.06 | -2.49% | -1.27% |
| C | $19,514.23 | -2.43% | -1.20% |
| VTI | $19,754.53 | -1.23% | - |

### Account A holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $273.16 | $4,843.62 |
| MSFT | long | 9.7891 | $490.34 | $440.42 | $4,311.33 |
| V | long | 7.0021 | $428.44 | $430.64 | $3,015.40 |
| VXUS | long | 38.0228 | $78.9 | $78.36 | $2,979.47 |
| LLY | long | 2.1673 | $1384.23 | $1361.73 | $2,951.24 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings
| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $440.42 | $2,694.58 |
| GOOGL | long | 11.0824 | $270.7 | $273.16 | $3,027.26 |
| V | long | 5.8351 | $428.44 | $430.64 | $2,512.84 |
| COST | long | 2.2805 | $1096.26 | $1039.87 | $2,371.40 |
| LLY | long | 1.8061 | $1384.23 | $1361.73 | $2,459.36 |
| VXUS | long | 38.0228 | $78.9 | $78.36 | $2,979.47 |
| VTI | long | 7.0375 | $355.24 | $350.88 | $2,469.32 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-14 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
