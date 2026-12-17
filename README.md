# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | +0.26% |
| B | $19,507.08 | -2.46% | -2.21% |
| C | $19,470.76 | -2.65% | -2.39% |
| VTI | $19,948.20 | -0.26% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $280.06 | $4,965.97 |
| MSFT | long | 9.7891 | $490.34 | $439.76 | $4,304.87 |
| V | long | 7.0021 | $428.44 | $424.01 | $2,968.98 |
| VXUS | long | 38.0228 | $78.9 | $78.5 | $2,984.79 |
| LLY | long | 2.1673 | $1384.23 | $1330.0 | $2,882.47 |
| Cash | - | - | - | - | $1,400.00 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $439.76 | $2,690.54 |
| GOOGL | long | 11.0824 | $270.7 | $280.06 | $3,103.73 |
| V | long | 5.8351 | $428.44 | $424.01 | $2,474.15 |
| COST | long | 2.2805 | $1096.26 | $1018.19 | $2,321.96 |
| LLY | long | 1.8061 | $1384.23 | $1330.0 | $2,402.06 |
| VXUS | long | 38.0228 | $78.9 | $78.5 | $2,984.79 |
| VTI | long | 7.0375 | $355.24 | $354.32 | $2,493.53 |
| Cash | - | - | - | - | $1,000.00 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-17 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
