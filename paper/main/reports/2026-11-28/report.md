# Weekly rebalance — signal date 2026-11-27

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,323.94 GBP**, cash before trades 440.55
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name                   | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:-----------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | AMD      | Advanced Micro Devices | US        |    1.64  |            424.54 | USD         |          531.19 |           1.34 | exit     |
| BUY    | WPP.L    | WPP                    | UK        |  147.963 |            411.7  | GBp         |          609.16 |           3.65 | enter    |

## Target portfolio

Sector mix: Tech 6, Financials 6, Comms 1, Industrials 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                | UK        | Comms       |   0.472 |          0.0653 |             609.16 | False  |
|      3 | PANW     | Palo Alto Networks | US        | Tech        |   0.442 |          0.0653 |             609.16 | True   |
|     11 | STAN.L   | Standard Chartered | UK        | Financials  |   0.332 |          0.0653 |             609.16 | True   |
|     12 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.329 |          0.0653 |             609.16 | True   |
|     14 | INGA.AS  | ING Group          | NL        | Financials  |   0.325 |          0.0653 |             609.16 | True   |
|     15 | IFX.DE   | Infineon           | DE        | Tech        |   0.32  |          0.0653 |             609.16 | True   |
|     16 | AMAT     | Applied Materials  | US        | Tech        |   0.319 |          0.0653 |             609.16 | True   |
|     19 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.305 |          0.0653 |             609.16 | True   |
|     28 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.257 |          0.0653 |             609.16 | True   |
|     32 | BBVA.MC  | BBVA               | ES        | Financials  |   0.234 |          0.0653 |             609.16 | True   |
|     45 | LRCX     | Lam Research       | US        | Tech        |   0.197 |          0.0653 |             609.16 | True   |
|     55 | BAYN.DE  | Bayer              | DE        | Health      |   0.168 |          0.0653 |             609.16 | True   |
|     73 | BARC.L   | Barclays           | UK        | Financials  |   0.116 |          0.0653 |             609.16 | True   |
|     86 | MU       | Micron Technology  | US        | Tech        |   0.076 |          0.0653 |             609.16 | True   |
|    145 | TXN      | Texas Instruments  | US        | Tech        |  -0.052 |          0.0653 |             609.16 | True   |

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
