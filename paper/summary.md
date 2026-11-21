# Paper trading

Simulated fills at the Monday close after each signal, with the backtest's cost model.

| strategy      | since      | latest     |   value | return   |   trades |   costs |   dividend tax | Vanguard FTSE All-World buy & hold   | Vanguard S&P 500 buy & hold   |
|:--------------|:-----------|:-----------|--------:|:---------|---------:|--------:|---------------:|:-------------------------------------|:------------------------------|
| main          | 2026-10-16 | 2026-11-20 | 9072.81 | -9.27%   |       16 |   35.3  |           0.66 | -4.48%                               | -4.30%                        |
| ml_only_10    | 2026-10-16 | 2026-11-20 | 8847.63 | -11.52%  |       16 |   38.97 |           0.99 | -4.48%                               | -4.30%                        |
| tx_blend      | 2026-10-23 | 2026-11-20 | 8985.41 | -10.15%  |       16 |   39.99 |           1.49 | -2.72%                               | -2.70%                        |
| tx_blend_tilt | 2026-10-23 | 2026-11-20 | 8915.09 | -10.85%  |       25 |   44.85 |           2.13 | -2.72%                               | -2.70%                        |
