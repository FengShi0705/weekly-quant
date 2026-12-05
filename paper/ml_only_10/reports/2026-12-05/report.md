# Weekly rebalance — signal date 2026-12-04

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,854.85 GBP**, cash before trades 308.62
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name               | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:-------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | MU       | Micron Technology  | US        |   1.6271 |            727.08 | USD         |          912.43 |           2.3  | exit     |
| SELL   | PANW     | Palo Alto Networks | US        |   1.2463 |            466.61 | USD         |          448.52 |           1.13 | resize   |
| BUY    | WPP.L    | WPP                | UK        | 230.881  |            418.3  | GBp         |          965.78 |           5.79 | enter    |

## Target portfolio

Sector mix: Tech 4, Comms 1, Materials 1, Financials 1, Industrials 1, ConsDisc 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                  | UK        | Comms       |   0.48  |           0.098 |             965.78 | False  |
|      8 | IFX.DE   | Infineon             | DE        | Tech        |   0.433 |           0.098 |             965.78 | True   |
|      9 | GLEN.L   | Glencore             | UK        | Materials   |   0.427 |           0.098 |             965.78 | True   |
|     20 | PANW     | Palo Alto Networks   | US        | Tech        |   0.363 |           0.098 |             965.78 | True   |
|     22 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.358 |           0.098 |             965.78 | True   |
|     27 | ODFL     | Old Dominion Freight | US        | Industrials |   0.343 |           0.098 |             965.78 | True   |
|     44 | AMAT     | Applied Materials    | US        | Tech        |   0.261 |           0.098 |             965.78 | True   |
|     52 | LRCX     | Lam Research         | US        | Tech        |   0.221 |           0.098 |             965.78 | True   |
|     67 | KER.PA   | Kering               | FR        | ConsDisc    |   0.165 |           0.098 |             965.78 | True   |
|     87 | BAYN.DE  | Bayer                | DE        | Health      |   0.113 |           0.098 |             965.78 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| rev_1w     |  214.7 |
| mom_12_1   |  211.8 |
| beta       |  211   |
| mom_3      |  204.3 |
| rev_1m     |  197.5 |
| dv_trend   |  196.7 |
| log_dv60   |  195.6 |
| vol_ratio  |  190.7 |
| vol_60     |  187.8 |
| skew_60    |  181   |
| idio_vol   |  179.4 |
| dist_high  |  175.1 |
| max_ret_21 |  158.6 |
| mom_6_1    |  147.2 |
| ma200      |  143.7 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
