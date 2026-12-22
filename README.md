# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.


| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -0.83% |
| B | $19,929.38 | -0.35% | -1.19% |
| C | $19,838.76 | -0.81% | -1.64% |
| VTI | $20,166.65 | +0.83% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $288.07 | $5,108.00 |
| MSFT | long | 9.789126 | $490.34 | $459.65 | $4,499.57 |
| V | long | 7.002147 | $428.44 | $438.27 | $3,068.83 |
| VXUS | long | 38.022814 | $78.9 | $77.22 | $2,936.12 |
| LLY | long | 2.16727 | $1384.23 | $1319.04 | $2,858.72 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $459.65 | $2,812.23 |
| GOOGL | long | 11.082379 | $270.7 | $288.07 | $3,192.50 |
| V | long | 5.835123 | $428.44 | $438.27 | $2,557.36 |
| COST | long | 2.280481 | $1096.26 | $1043.34 | $2,379.32 |
| LLY | long | 1.806058 | $1384.23 | $1319.04 | $2,382.26 |
| VXUS | long | 38.022814 | $78.9 | $77.22 | $2,936.12 |
| VTI | long | 7.037496 | $355.24 | $358.2 | $2,520.83 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-22 15:05 UTC (prices stockanalysis.com ~10:03 AM EST)

This is a simulation with play money. Nothing here is investment advice.
