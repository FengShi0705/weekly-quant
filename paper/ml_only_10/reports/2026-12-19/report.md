# Weekly rebalance — signal date 2026-12-18

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,709.76 GBP**, cash before trades 177.09
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | AMAT     | Applied Materials | US        |   3.8272 |            328.26 | USD         |          982.09 |           2.48 | exit     |
| BUY    | ENI.MI   | Eni               | IT        |  48.0057 |             23.63 | EUR         |          951.55 |           4.28 | enter    |

## Target portfolio

Sector mix: Tech 3, Energy 1, Health 1, Comms 1, Materials 1, Financials 1, Industrials 1, ConsDisc 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | ENI.MI   | Eni                  | IT        | Energy      |   0.469 |           0.098 |             951.56 | False  |
|      2 | BAYN.DE  | Bayer                | DE        | Health      |   0.467 |           0.098 |             951.56 | True   |
|      4 | WPP.L    | WPP                  | UK        | Comms       |   0.461 |           0.098 |             951.56 | True   |
|     15 | GLEN.L   | Glencore             | UK        | Materials   |   0.387 |           0.098 |             951.56 | True   |
|     27 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.331 |           0.098 |             951.56 | True   |
|     50 | IFX.DE   | Infineon             | DE        | Tech        |   0.221 |           0.098 |             951.56 | True   |
|     60 | ODFL     | Old Dominion Freight | US        | Industrials |   0.174 |           0.098 |             951.56 | True   |
|     65 | PANW     | Palo Alto Networks   | US        | Tech        |   0.163 |           0.098 |             951.56 | True   |
|    132 | KER.PA   | Kering               | FR        | ConsDisc    |  -0.004 |           0.098 |             951.56 | True   |
|    142 | LRCX     | Lam Research         | US        | Tech        |  -0.038 |           0.098 |             951.56 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| mom_12_1   |  219.1 |
| rev_1w     |  204.6 |
| rev_1m     |  204   |
| beta       |  202.4 |
| mom_3      |  200.7 |
| log_dv60   |  197.1 |
| dv_trend   |  192.9 |
| vol_ratio  |  191.2 |
| vol_60     |  188   |
| skew_60    |  185.7 |
| idio_vol   |  180.8 |
| dist_high  |  169.1 |
| mom_6_1    |  158.1 |
| max_ret_21 |  157   |
| ma200      |  140.5 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
