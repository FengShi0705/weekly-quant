# Weekly rebalance — signal date 2026-11-20

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,072.81 GBP**, cash before trades 440.55
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

_No trades needed this week._

## Target portfolio

Sector mix: Tech 7, Financials 6, Industrials 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name                   | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-----------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      2 | PANW     | Palo Alto Networks     | US        | Tech        |   0.444 |          0.0653 |             592.76 | True   |
|      7 | STAN.L   | Standard Chartered     | UK        | Financials  |   0.375 |          0.0653 |             592.76 | True   |
|     10 | INGA.AS  | ING Group              | NL        | Financials  |   0.361 |          0.0653 |             592.76 | True   |
|     12 | RR.L     | Rolls-Royce            | UK        | Industrials |   0.356 |          0.0653 |             592.76 | True   |
|     13 | AMAT     | Applied Materials      | US        | Tech        |   0.351 |          0.0653 |             592.76 | True   |
|     15 | IFX.DE   | Infineon               | DE        | Tech        |   0.338 |          0.0653 |             592.76 | True   |
|     17 | UBSG.SW  | UBS Group              | CH        | Financials  |   0.321 |          0.0653 |             592.76 | True   |
|     24 | BNP.PA   | BNP Paribas            | FR        | Financials  |   0.286 |          0.0653 |             592.76 | True   |
|     26 | BBVA.MC  | BBVA                   | ES        | Financials  |   0.267 |          0.0653 |             592.76 | True   |
|     32 | LRCX     | Lam Research           | US        | Tech        |   0.241 |          0.0653 |             592.76 | True   |
|     50 | BAYN.DE  | Bayer                  | DE        | Health      |   0.188 |          0.0653 |             592.76 | True   |
|     55 | MU       | Micron Technology      | US        | Tech        |   0.172 |          0.0653 |             592.76 | True   |
|     83 | TXN      | Texas Instruments      | US        | Tech        |   0.082 |          0.0653 |             592.76 | True   |
|     99 | BARC.L   | Barclays               | UK        | Financials  |   0.051 |          0.0653 |             592.76 | True   |
|    150 | AMD      | Advanced Micro Devices | US        | Tech        |  -0.064 |          0.0653 |             592.76 | True   |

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
