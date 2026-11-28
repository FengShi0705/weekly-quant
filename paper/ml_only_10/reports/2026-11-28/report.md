# Weekly rebalance — signal date 2026-11-27

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,193.88 GBP**, cash before trades 200.32
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | TXN      | Texas Instruments | US        |   4.7047 |            281.85 | USD         |         1011.66 |           2.55 | exit     |
| BUY    | GLEN.L   | Glencore          | UK        | 193.41   |            465.85 | GBp         |          901    |           5.41 | enter    |

## Target portfolio

Sector mix: Tech 5, Materials 1, Industrials 1, Financials 1, ConsDisc 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | GLEN.L   | Glencore             | UK        | Materials   |   0.488 |           0.098 |                901 | False  |
|      2 | IFX.DE   | Infineon             | DE        | Tech        |   0.486 |           0.098 |                901 | True   |
|      9 | PANW     | Palo Alto Networks   | US        | Tech        |   0.441 |           0.098 |                901 | True   |
|     13 | ODFL     | Old Dominion Freight | US        | Industrials |   0.421 |           0.098 |                901 | True   |
|     19 | AMAT     | Applied Materials    | US        | Tech        |   0.395 |           0.098 |                901 | True   |
|     22 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.38  |           0.098 |                901 | True   |
|     48 | LRCX     | Lam Research         | US        | Tech        |   0.247 |           0.098 |                901 | True   |
|     54 | KER.PA   | Kering               | FR        | ConsDisc    |   0.215 |           0.098 |                901 | True   |
|     92 | BAYN.DE  | Bayer                | DE        | Health      |   0.085 |           0.098 |                901 | True   |
|    124 | MU       | Micron Technology    | US        | Tech        |  -0.007 |           0.098 |                901 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| beta       |  215.8 |
| rev_1w     |  213.1 |
| mom_3      |  208.8 |
| mom_12_1   |  208.6 |
| rev_1m     |  202.2 |
| dv_trend   |  198.2 |
| log_dv60   |  194.9 |
| vol_ratio  |  192.6 |
| skew_60    |  184.6 |
| vol_60     |  179.9 |
| idio_vol   |  175   |
| dist_high  |  165.5 |
| max_ret_21 |  157.3 |
| mom_6_1    |  150.8 |
| ma200      |  141.8 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
