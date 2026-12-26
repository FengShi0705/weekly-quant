# Weekly rebalance — signal date 2026-12-24

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,724.20 GBP**, cash before trades 153.41
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name   | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:-------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | KER.PA   | Kering | FR        |   6.2069 |            151.14 | EUR         |          785.4  |           1.96 | exit     |
| BUY    | TGT      | Target | US        |   7.6926 |            157.95 | USD         |          952.96 |           2.38 | enter    |

## Target portfolio

Sector mix: Tech 3, Staples 1, Health 1, Energy 1, Comms 1, Materials 1, Financials 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | TGT      | Target               | US        | Staples     |   0.483 |           0.098 |             952.97 | False  |
|      3 | BAYN.DE  | Bayer                | DE        | Health      |   0.474 |           0.098 |             952.97 | True   |
|      5 | ENI.MI   | Eni                  | IT        | Energy      |   0.469 |           0.098 |             952.97 | True   |
|      8 | WPP.L    | WPP                  | UK        | Comms       |   0.445 |           0.098 |             952.97 | True   |
|     35 | GLEN.L   | Glencore             | UK        | Materials   |   0.298 |           0.098 |             952.97 | True   |
|     50 | IFX.DE   | Infineon             | DE        | Tech        |   0.21  |           0.098 |             952.97 | True   |
|     65 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.166 |           0.098 |             952.97 | True   |
|     73 | PANW     | Palo Alto Networks   | US        | Tech        |   0.146 |           0.098 |             952.97 | True   |
|     80 | ODFL     | Old Dominion Freight | US        | Industrials |   0.12  |           0.098 |             952.97 | True   |
|    139 | LRCX     | Lam Research         | US        | Tech        |  -0.054 |           0.098 |             952.97 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| mom_3      |  214.3 |
| mom_12_1   |  212.1 |
| rev_1w     |  207.6 |
| beta       |  199.5 |
| dv_trend   |  194.4 |
| log_dv60   |  193.8 |
| rev_1m     |  191.2 |
| idio_vol   |  190.9 |
| skew_60    |  186.3 |
| vol_60     |  183.4 |
| vol_ratio  |  181.8 |
| dist_high  |  167.1 |
| mom_6_1    |  152.5 |
| max_ret_21 |  152.4 |
| ma200      |  142.7 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
