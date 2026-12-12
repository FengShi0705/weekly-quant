# Weekly rebalance — signal date 2026-12-11

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,375.31 GBP**, cash before trades 608.78
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| BUY    | AMAT     | Applied Materials | US        |   0.6491 |           309.87  | USD         |          155.83 |           0.39 | resize   |
| BUY    | BAYN.DE  | Bayer             | DE        |   1.7003 |            53.36  | EUR         |           75.65 |           0.19 | resize   |
| BUY    | IFX.DE   | Infineon          | DE        |   2.1221 |            45.415 | EUR         |           80.35 |           0.2  | resize   |
| BUY    | LRCX     | Lam Research      | US        |   0.9052 |           182.15  | USD         |          127.74 |           0.32 | resize   |

## Target portfolio

Sector mix: Tech 4, Comms 1, Materials 1, Financials 1, Health 1, Industrials 1, ConsDisc 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                  | UK        | Comms       |   0.482 |           0.098 |             918.78 | True   |
|     14 | GLEN.L   | Glencore             | UK        | Materials   |   0.405 |           0.098 |             918.78 | True   |
|     16 | IFX.DE   | Infineon             | DE        | Tech        |   0.392 |           0.098 |             918.78 | True   |
|     25 | PANW     | Palo Alto Networks   | US        | Tech        |   0.35  |           0.098 |             918.78 | True   |
|     26 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.344 |           0.098 |             918.78 | True   |
|     34 | BAYN.DE  | Bayer                | DE        | Health      |   0.296 |           0.098 |             918.78 | True   |
|     42 | ODFL     | Old Dominion Freight | US        | Industrials |   0.275 |           0.098 |             918.78 | True   |
|     51 | KER.PA   | Kering               | FR        | ConsDisc    |   0.207 |           0.098 |             918.78 | True   |
|    110 | LRCX     | Lam Research         | US        | Tech        |   0.049 |           0.098 |             918.78 | True   |
|    112 | AMAT     | Applied Materials    | US        | Tech        |   0.043 |           0.098 |             918.78 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| mom_12_1   |  214.3 |
| rev_1w     |  211   |
| beta       |  207.7 |
| mom_3      |  204.9 |
| dv_trend   |  201.8 |
| log_dv60   |  200.1 |
| rev_1m     |  191.5 |
| vol_ratio  |  190.2 |
| skew_60    |  186.8 |
| vol_60     |  186.8 |
| idio_vol   |  177.6 |
| dist_high  |  167.1 |
| mom_6_1    |  154.7 |
| max_ret_21 |  154.3 |
| ma200      |  140.7 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
