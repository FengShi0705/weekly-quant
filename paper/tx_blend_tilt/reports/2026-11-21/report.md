# Weekly rebalance — signal date 2026-11-20

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **8,915.09 GBP**, cash before trades -0.14
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name            | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:----------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | ISP.MI   | Intesa Sanpaolo | IT        |  28.1141 |             5.901 | EUR         |          139.07 |           0.35 | resize   |

## Target portfolio

Sector mix: Tech 5, Financials 5, Industrials 2, Materials 2, Health 1 (cap 5 per sector).

|   rank | ticker   | name                   | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-----------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | MU       | Micron Technology      | US        | Tech        |   0.452 |          0.098  |             873.68 | True   |
|      2 | BBVA.MC  | BBVA                   | ES        | Financials  |   0.44  |          0.0933 |             832.07 | True   |
|      3 | AMD      | Advanced Micro Devices | US        | Tech        |   0.435 |          0.0887 |             790.47 | True   |
|      5 | AMAT     | Applied Materials      | US        | Tech        |   0.416 |          0.084  |             748.87 | True   |
|      6 | SAN.MC   | Banco Santander        | ES        | Financials  |   0.414 |          0.0793 |             707.26 | True   |
|      7 | STAN.L   | Standard Chartered     | UK        | Financials  |   0.408 |          0.0747 |             665.66 | True   |
|      8 | LRCX     | Lam Research           | US        | Tech        |   0.395 |          0.07   |             624.06 | True   |
|     13 | UCG.MI   | UniCredit              | IT        | Financials  |   0.367 |          0.0653 |             582.45 | True   |
|     14 | RR.L     | Rolls-Royce            | UK        | Industrials |   0.366 |          0.0607 |             540.85 | True   |
|     19 | AAL.L    | Anglo American         | UK        | Materials   |   0.35  |          0.056  |             499.24 | True   |
|     20 | ISP.MI   | Intesa Sanpaolo        | IT        | Financials  |   0.336 |          0.0513 |             457.64 | True   |
|     23 | IFX.DE   | Infineon               | DE        | Tech        |   0.319 |          0.0467 |             416.04 | True   |
|     29 | ANTO.L   | Antofagasta            | UK        | Materials   |   0.292 |          0.042  |             374.43 | True   |
|     30 | CAT      | Caterpillar            | US        | Industrials |   0.291 |          0.0373 |             332.83 | True   |
|     47 | BAYN.DE  | Bayer                  | DE        | Health      |   0.212 |          0.0327 |             291.23 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
