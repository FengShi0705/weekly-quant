# Weekly rebalance — signal date 2026-12-18

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,642.76 GBP**, cash before trades 281.66
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name            | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:----------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | SAN.MC   | Banco Santander | ES        |  17.556  |            10.252 | EUR         |          150.98 |           0.38 | resize   |
| BUY    | ISP.MI   | Intesa Sanpaolo | IT        |  41.3322 |             5.611 | EUR         |          194.54 |           0.88 | resize   |

## Target portfolio

Sector mix: Financials 5, Tech 5, Materials 2, Industrials 2, Health 1 (cap 5 per sector).

|   rank | ticker   | name                   | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-----------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      3 | STAN.L   | Standard Chartered     | UK        | Financials  |   0.384 |          0.098  |             944.99 | True   |
|      4 | AMD      | Advanced Micro Devices | US        | Tech        |   0.383 |          0.0933 |             899.99 | True   |
|      5 | BBVA.MC  | BBVA                   | ES        | Financials  |   0.368 |          0.0887 |             854.99 | True   |
|      6 | MU       | Micron Technology      | US        | Tech        |   0.335 |          0.084  |             809.99 | True   |
|      8 | UCG.MI   | UniCredit              | IT        | Financials  |   0.319 |          0.0793 |             764.99 | True   |
|      9 | AMAT     | Applied Materials      | US        | Tech        |   0.311 |          0.0747 |             719.99 | True   |
|     12 | AAL.L    | Anglo American         | UK        | Materials   |   0.307 |          0.07   |             674.99 | True   |
|     18 | ISP.MI   | Intesa Sanpaolo        | IT        | Financials  |   0.286 |          0.0653 |             629.99 | True   |
|     19 | BAYN.DE  | Bayer                  | DE        | Health      |   0.284 |          0.0607 |             584.99 | True   |
|     21 | LRCX     | Lam Research           | US        | Tech        |   0.283 |          0.056  |             539.99 | True   |
|     22 | IFX.DE   | Infineon               | DE        | Tech        |   0.28  |          0.0513 |             494.99 | True   |
|     23 | SAN.MC   | Banco Santander        | ES        | Financials  |   0.272 |          0.0467 |             450    | True   |
|     24 | RR.L     | Rolls-Royce            | UK        | Industrials |   0.268 |          0.042  |             405    | True   |
|     52 | ANTO.L   | Antofagasta            | UK        | Materials   |   0.175 |          0.0373 |             360    | True   |
|     65 | CAT      | Caterpillar            | US        | Industrials |   0.147 |          0.0327 |             315    | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
