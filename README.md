# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.73% |
| B | $19,993.18 | -0.03% | -1.77% |
| C | $19,925.72 | -0.37% | -2.10% |
| VTI | $20,346.24 | +1.73% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $288.64 | $5,118.11 |
| MSFT | long | 9.789126 | $490.34 | $458.77 | $4,490.96 |
| V | long | 7.002147 | $428.44 | $440.61 | $3,085.22 |
| VXUS | long | 38.022814 | $78.9 | $77.85 | $2,960.08 |
| LLY | long | 2.16727 | $1384.23 | $1329.17 | $2,880.67 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $458.77 | $2,806.85 |
| GOOGL | long | 11.082379 | $270.7 | $288.64 | $3,198.82 |
| V | long | 5.835123 | $428.44 | $440.61 | $2,571.01 |
| COST | long | 2.280481 | $1096.26 | $1046.7 | $2,386.98 |
| LLY | long | 1.806058 | $1384.23 | $1329.17 | $2,400.56 |
| VXUS | long | 38.022814 | $78.9 | $77.85 | $2,960.08 |
| VTI | long | 7.037496 | $355.24 | $361.39 | $2,543.28 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-23 20:35 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
