# Weekly rebalance — signal date 2026-12-18

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,645.82 GBP**, cash before trades 306.51
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | AMAT     | Applied Materials | US        |   2.5499 |            328.26 | USD         |          654.32 |           1.65 | exit     |
| SELL   | LRCX     | Lam Research      | US        |   4.3379 |            197.18 | USD         |          668.64 |           1.69 | exit     |
| BUY    | BP.L     | BP                | UK        | 115.441  |            545.9  | GBp         |          630.19 |           3.78 | enter    |
| BUY    | TTE.PA   | TotalEnergies     | FR        |   9.8115 |             76.57 | EUR         |          630.19 |           4.1  | enter    |

## Target portfolio

Sector mix: Financials 6, Energy 3, Tech 2, Health 1, Comms 1, Staples 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | ENI.MI   | Eni                | IT        | Energy      |   0.461 |          0.0653 |             630.19 | True   |
|      2 | BAYN.DE  | Bayer              | DE        | Health      |   0.448 |          0.0653 |             630.19 | True   |
|      3 | WPP.L    | WPP                | UK        | Comms       |   0.447 |          0.0653 |             630.19 | True   |
|      4 | TGT      | Target             | US        | Staples     |   0.438 |          0.0653 |             630.19 | True   |
|      5 | BP.L     | BP                 | UK        | Energy      |   0.423 |          0.0653 |             630.19 | False  |
|      6 | TTE.PA   | TotalEnergies      | FR        | Energy      |   0.4   |          0.0653 |             630.19 | False  |
|      9 | INGA.AS  | ING Group          | NL        | Financials  |   0.314 |          0.0653 |             630.19 | True   |
|     15 | BBVA.MC  | BBVA               | ES        | Financials  |   0.274 |          0.0653 |             630.19 | True   |
|     22 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.237 |          0.0653 |             630.19 | True   |
|     28 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.217 |          0.0653 |             630.19 | True   |
|     29 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.215 |          0.0653 |             630.19 | True   |
|     31 | PANW     | Palo Alto Networks | US        | Tech        |   0.213 |          0.0653 |             630.19 | True   |
|     65 | IFX.DE   | Infineon           | DE        | Tech        |   0.121 |          0.0653 |             630.19 | True   |
|     98 | STAN.L   | Standard Chartered | UK        | Financials  |   0.062 |          0.0653 |             630.19 | True   |
|    140 | BARC.L   | Barclays           | UK        | Financials  |  -0.035 |          0.0653 |             630.19 | True   |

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
