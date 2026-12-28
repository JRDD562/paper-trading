# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -2.10% |
| B | $20,099.52 | +0.50% | -1.61% |
| C | $20,032.61 | +0.16% | -1.94% |
| VTI | $20,420.56 | +2.10% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $288.1 | $5,108.53 |
| MSFT | long | 9.789126 | $490.34 | $463.12 | $4,533.54 |
| V | long | 7.002147 | $428.44 | $447.0 | $3,129.96 |
| VXUS | long | 38.022814 | $78.9 | $77.78 | $2,957.41 |
| LLY | long | 2.16727 | $1384.23 | $1343.6 | $2,911.94 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $463.12 | $2,833.46 |
| GOOGL | long | 11.082379 | $270.7 | $288.1 | $3,192.83 |
| V | long | 5.835123 | $428.44 | $447.0 | $2,608.30 |
| COST | long | 2.280481 | $1096.26 | $1053.85 | $2,403.28 |
| LLY | long | 1.806058 | $1384.23 | $1343.6 | $2,426.62 |
| VXUS | long | 38.022814 | $78.9 | $77.78 | $2,957.41 |
| VTI | long | 7.037496 | $355.24 | $362.71 | $2,552.57 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00

Last update: 2026-12-28 15:05 UTC (prices stockanalysis.com ~10:03 AM EST). Game ends after today's close.

This is a simulation with play money. Nothing here is investment advice.
