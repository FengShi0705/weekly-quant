# Weekly rebalance — signal date 2026-12-04

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,754.30 GBP**, cash before trades 383.23
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name               | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:-------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | MU       | Micron Technology  | US        |   0.9867 |            727.08 | USD         |          553.31 |           1.39 | exit     |
| SELL   | PANW     | Palo Alto Networks | US        |   0.7647 |            466.61 | USD         |          275.2  |           0.69 | resize   |
| SELL   | TXN      | Texas Instruments  | US        |   3.1365 |            282.19 | USD         |          682.63 |           1.72 | exit     |
| BUY    | ENI.MI   | Eni                | IT        |  30.8248 |             24.79 | EUR         |          637.28 |           2.87 | enter    |
| BUY    | TGT      | Target             | US        |   4.6725 |            176.84 | USD         |          637.28 |           1.59 | enter    |

## Target portfolio

Sector mix: Financials 6, Tech 4, Comms 1, Energy 1, Staples 1, Industrials 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                | UK        | Comms       |   0.471 |          0.0653 |             637.28 | True   |
|      2 | ENI.MI   | Eni                | IT        | Energy      |   0.444 |          0.0653 |             637.28 | False  |
|      3 | TGT      | Target             | US        | Staples     |   0.433 |          0.0653 |             637.28 | False  |
|      6 | PANW     | Palo Alto Networks | US        | Tech        |   0.37  |          0.0653 |             637.28 | True   |
|     12 | INGA.AS  | ING Group          | NL        | Financials  |   0.333 |          0.0653 |             637.28 | True   |
|     13 | STAN.L   | Standard Chartered | UK        | Financials  |   0.305 |          0.0653 |             637.28 | True   |
|     15 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.292 |          0.0653 |             637.28 | True   |
|     20 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.272 |          0.0653 |             637.28 | True   |
|     21 | IFX.DE   | Infineon           | DE        | Tech        |   0.27  |          0.0653 |             637.28 | True   |
|     23 | BBVA.MC  | BBVA               | ES        | Financials  |   0.251 |          0.0653 |             637.28 | True   |
|     24 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.245 |          0.0653 |             637.28 | True   |
|     40 | BAYN.DE  | Bayer              | DE        | Health      |   0.195 |          0.0653 |             637.28 | True   |
|     49 | AMAT     | Applied Materials  | US        | Tech        |   0.181 |          0.0653 |             637.28 | True   |
|     70 | LRCX     | Lam Research       | US        | Tech        |   0.131 |          0.0653 |             637.28 | True   |
|     92 | BARC.L   | Barclays           | UK        | Financials  |   0.065 |          0.0653 |             637.28 | True   |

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
