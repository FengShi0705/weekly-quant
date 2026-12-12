# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-12-11 | 9369.74 | -6.30%   |       23 |   48.27 |           0.78 | -4.55%                               | -5.33%                        |
| ml_only_10    | 2026-10-16 | 2026-12-11 | 9375.31 | -6.25%   |       21 |   51.2  |           1.43 | -4.55%                               | -5.33%                        |
| tx_blend      | 2026-10-23 | 2026-12-11 | 9254.62 | -7.45%   |       16 |   39.99 |          14.61 | -2.79%                               | -3.75%                        |
| tx_blend_tilt | 2026-10-23 | 2026-12-11 | 9223.16 | -7.77%   |       27 |   45.94 |          13.92 | -2.79%                               | -3.75%                        |
