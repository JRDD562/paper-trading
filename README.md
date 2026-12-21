# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.55% |
| B | $19,937.29 | -0.31% | -1.86% |
| C | $19,814.86 | -0.93% | -2.48% |
| VTI | $20,310.21 | +1.55% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.7318 | $270.7 | $293.08 | $5,196.84 |
| MSFT | long | 9.7891 | $490.34 | $462.05 | $4,523.07 |
| V | long | 7.0021 | $428.44 | $430.14 | $3,011.90 |
| VXUS | long | 38.0228 | $78.9 | $77.17 | $2,934.22 |
| LLY | long | 2.1673 | $1384.23 | $1298.0 | $2,813.12 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.1182 | $490.34 | $462.05 | $2,826.92 |
| GOOGL | long | 11.0824 | $270.7 | $293.08 | $3,248.02 |
| V | long | 5.8351 | $428.44 | $430.14 | $2,509.92 |
| COST | long | 2.2805 | $1096.26 | $1032.5 | $2,354.60 |
| LLY | long | 1.8061 | $1384.23 | $1298.0 | $2,344.26 |
| VXUS | long | 38.0228 | $78.9 | $77.17 | $2,934.22 |
| VTI | long | 7.0375 | $355.24 | $360.75 | $2,538.78 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-21 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
