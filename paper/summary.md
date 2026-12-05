# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-12-04 | 9754.3  | -2.46%   |       18 |   40.18 |           0.78 | -1.40%                               | -1.94%                        |
| ml_only_10    | 2026-10-16 | 2026-12-04 | 9854.85 | -1.45%   |       18 |   46.98 |           1.43 | -1.40%                               | -1.94%                        |
| tx_blend      | 2026-10-23 | 2026-12-04 | 9509.64 | -4.90%   |       16 |   39.99 |          14.61 | +0.42%                               | -0.30%                        |
| tx_blend_tilt | 2026-10-23 | 2026-12-04 | 9461.11 | -5.39%   |       26 |   45.19 |          13.92 | +0.42%                               | -0.30%                        |
