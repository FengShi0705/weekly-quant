# Weekly rebalance — signal date 2026-12-11

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,369.74 GBP**, cash before trades 548.51
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| BUY    | AMAT     | Applied Materials | US        |   0.4312 |            309.87 | USD         |          103.52 |           0.26 | resize   |
| BUY    | LRCX     | Lam Research      | US        |   1.0524 |            182.15 | USD         |          148.51 |           0.37 | resize   |

## Target portfolio

Sector mix: Financials 6, Tech 4, Comms 1, Energy 1, Staples 1, Health 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                | UK        | Comms       |   0.468 |          0.0653 |             612.16 | True   |
|      2 | ENI.MI   | Eni                | IT        | Energy      |   0.455 |          0.0653 |             612.16 | True   |
|      3 | TGT      | Target             | US        | Staples     |   0.436 |          0.0653 |             612.16 | True   |
|      7 | PANW     | Palo Alto Networks | US        | Tech        |   0.347 |          0.0653 |             612.16 | True   |
|      8 | INGA.AS  | ING Group          | NL        | Financials  |   0.335 |          0.0653 |             612.16 | True   |
|      9 | BAYN.DE  | Bayer              | DE        | Health      |   0.329 |          0.0653 |             612.16 | True   |
|     17 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.257 |          0.0653 |             612.16 | True   |
|     23 | IFX.DE   | Infineon           | DE        | Tech        |   0.238 |          0.0653 |             612.16 | True   |
|     24 | BBVA.MC  | BBVA               | ES        | Financials  |   0.237 |          0.0653 |             612.16 | True   |
|     28 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.224 |          0.0653 |             612.16 | True   |
|     37 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.191 |          0.0653 |             612.16 | True   |
|     38 | STAN.L   | Standard Chartered | UK        | Financials  |   0.189 |          0.0653 |             612.16 | True   |
|    117 | AMAT     | Applied Materials  | US        | Tech        |   0.013 |          0.0653 |             612.16 | True   |
|    125 | LRCX     | Lam Research       | US        | Tech        |  -0.002 |          0.0653 |             612.16 | True   |
|    145 | BARC.L   | Barclays           | UK        | Financials  |  -0.033 |          0.0653 |             612.16 | True   |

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
