# Weekly rebalance — signal date 2026-11-20

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **8,847.63 GBP**, cash before trades 200.32
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

_No trades needed this week._

## Target portfolio

Sector mix: Tech 6, Industrials 1, Financials 1, ConsDisc 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name                 | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:---------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | IFX.DE   | Infineon             | DE        | Tech        |   0.486 |           0.098 |             867.07 | True   |
|      4 | ODFL     | Old Dominion Freight | US        | Industrials |   0.466 |           0.098 |             867.07 | True   |
|      8 | PANW     | Palo Alto Networks   | US        | Tech        |   0.445 |           0.098 |             867.07 | True   |
|     16 | GLE.PA   | Societe Generale     | FR        | Financials  |   0.399 |           0.098 |             867.07 | True   |
|     17 | AMAT     | Applied Materials    | US        | Tech        |   0.395 |           0.098 |             867.07 | True   |
|     43 | LRCX     | Lam Research         | US        | Tech        |   0.265 |           0.098 |             867.07 | True   |
|     45 | KER.PA   | Kering               | FR        | ConsDisc    |   0.259 |           0.098 |             867.07 | True   |
|     87 | BAYN.DE  | Bayer                | DE        | Health      |   0.106 |           0.098 |             867.07 | True   |
|     91 | MU       | Micron Technology    | US        | Tech        |   0.089 |           0.098 |             867.07 | True   |
|    106 | TXN      | Texas Instruments    | US        | Tech        |   0.054 |           0.098 |             867.07 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| rev_1w     |  216.7 |
| beta       |  207.4 |
| mom_12_1   |  207.2 |
| mom_3      |  206.7 |
| rev_1m     |  203.5 |
| dv_trend   |  202.6 |
| log_dv60   |  191.5 |
| vol_ratio  |  187   |
| skew_60    |  181.6 |
| idio_vol   |  180.7 |
| vol_60     |  180.6 |
| dist_high  |  166.4 |
| max_ret_21 |  156.8 |
| mom_6_1    |  144.8 |
| ma200      |  141.1 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
