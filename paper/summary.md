# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-11-27 | 9323.94 | -6.76%   |       16 |   35.3  |           0.66 | -5.33%                               | -5.24%                        |
| ml_only_10    | 2026-10-16 | 2026-11-27 | 9193.88 | -8.06%   |       16 |   38.97 |           0.99 | -5.33%                               | -5.24%                        |
| tx_blend      | 2026-10-23 | 2026-11-27 | 9164.6  | -8.35%   |       16 |   39.99 |          14.47 | -3.59%                               | -3.66%                        |
| tx_blend_tilt | 2026-10-23 | 2026-11-27 | 9139.22 | -8.61%   |       26 |   45.19 |          13.77 | -3.59%                               | -3.66%                        |
