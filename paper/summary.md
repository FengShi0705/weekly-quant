# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-12-24 | 9769.74 | -2.30%   |       29 |   60.13 |           0.78 | -1.11%                               | -0.78%                        |
| ml_only_10    | 2026-10-16 | 2026-12-24 | 9724.2  | -2.76%   |       27 |   59.04 |           1.43 | -1.11%                               | -0.78%                        |
| tx_blend      | 2026-10-23 | 2026-12-24 | 9589.16 | -4.11%   |       16 |   39.99 |          14.61 | +0.71%                               | +0.88%                        |
| tx_blend_tilt | 2026-10-23 | 2026-12-24 | 9512.97 | -4.87%   |       32 |   48.32 |          13.92 | +0.71%                               | +0.88%                        |
