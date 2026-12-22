# Paper Trading Simulation vs VTI

Game: $20,000 per account, started 2026-11-27, ends after close 2026-12-28. Long/short stocks & ETFs, no options/margin, longs <=25%, shorts <=15%.
- **A Discretionary**: short-term overreaction trades, any cash level, max 3 trades/run.
- **B Fully invested**: same strategy, but >=90% invested at each run end.
- **C Five-year**: long-term fundamentals portfolio, >=90% invested, low turnover.

| Account | Value | Return | vs VTI |
|---|---|---|---|
| A | $20,000.00 | +0.00% | -1.00% |
| B | $19,945.88 | -0.27% | -1.27% |
| C | $19,868.75 | -0.66% | -1.66% |
| VTI | $20,200.43 | +1.00% | - |

### Account A holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| Cash | - | - | - | - | $20,000.00 |

### Account B holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| GOOGL | long | 17.731806 | $270.7 | $289.5 | $5,133.36 |
| MSFT | long | 9.789126 | $490.34 | $457.4 | $4,477.55 |
| V | long | 7.002147 | $428.44 | $438.13 | $3,067.85 |
| VXUS | long | 38.022814 | $78.9 | $77.43 | $2,944.11 |
| LLY | long | 2.16727 | $1384.23 | $1321.88 | $2,864.87 |
| Cash | - | - | - | - | $1,458.14 |

### Account C holdings

| Ticker | Side | Shares | Entry | Current | Value |
|---|---|---|---|---|---|
| MSFT | long | 6.118204 | $490.34 | $457.4 | $2,798.47 |
| GOOGL | long | 11.082379 | $270.7 | $289.5 | $3,208.35 |
| V | long | 5.835123 | $428.44 | $438.13 | $2,556.54 |
| COST | long | 2.280481 | $1096.26 | $1048.33 | $2,390.70 |
| LLY | long | 1.806058 | $1384.23 | $1321.88 | $2,387.39 |
| VXUS | long | 38.022814 | $78.9 | $77.43 | $2,944.11 |
| VTI | long | 7.037496 | $355.24 | $358.8 | $2,525.05 |
| Cash | - | - | - | - | $1,058.14 |

Total fees: A $0.00 | B $0.00 | C $0.00
Last update: 2026-12-22 20:40 UTC (prices stockanalysis.com ~3:33 PM EST)

This is a simulation with play money. Nothing here is investment advice.
