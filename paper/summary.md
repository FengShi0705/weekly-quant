# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-12-18 | 9645.82 | -3.54%   |       25 |   48.88 |           0.78 | -3.73%                               | -3.90%                        |
| ml_only_10    | 2026-10-16 | 2026-12-18 | 9709.76 | -2.90%   |       25 |   52.28 |           1.43 | -3.73%                               | -3.90%                        |
| tx_blend      | 2026-10-23 | 2026-12-18 | 9631.59 | -3.68%   |       16 |   39.99 |          14.61 | -1.96%                               | -2.29%                        |
| tx_blend_tilt | 2026-10-23 | 2026-12-18 | 9642.76 | -3.57%   |       30 |   47.06 |          13.92 | -1.96%                               | -2.29%                        |
