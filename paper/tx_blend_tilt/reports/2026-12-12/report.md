# Weekly rebalance — signal date 2026-12-11

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,223.16 GBP**, cash before trades 0.00
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name            | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:----------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | RR.L     | Rolls-Royce     | UK        |  13.5619 |          1424.6   | GBp         |          193.2  |           0.19 | resize   |
| SELL   | SAN.MC   | Banco Santander | ES        |  27.0225 |            10.342 | EUR         |          233.01 |           0.58 | resize   |
| BUY    | BAYN.DE  | Bayer           | DE        |   3.0128 |            53.36  | EUR         |          134.04 |           0.34 | resize   |

## Target portfolio

Sector mix: Financials 5, Tech 5, Materials 2, Industrials 2, Health 1 (cap 5 per sector).

|   rank | ticker   | name                   | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-----------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      2 | STAN.L   | Standard Chartered     | UK        | Financials  |   0.387 |          0.098  |             903.87 | True   |
|      4 | AMD      | Advanced Micro Devices | US        | Tech        |   0.384 |          0.0933 |             860.83 | True   |
|      5 | BBVA.MC  | BBVA                   | ES        | Financials  |   0.378 |          0.0887 |             817.79 | True   |
|      6 | MU       | Micron Technology      | US        | Tech        |   0.349 |          0.084  |             774.75 | True   |
|     10 | AAL.L    | Anglo American         | UK        | Materials   |   0.32  |          0.0793 |             731.7  | True   |
|     11 | AMAT     | Applied Materials      | US        | Tech        |   0.318 |          0.0747 |             688.66 | True   |
|     12 | UCG.MI   | UniCredit              | IT        | Financials  |   0.311 |          0.07   |             645.62 | True   |
|     18 | SAN.MC   | Banco Santander        | ES        | Financials  |   0.299 |          0.0653 |             602.58 | True   |
|     19 | LRCX     | Lam Research           | US        | Tech        |   0.296 |          0.0607 |             559.54 | True   |
|     21 | ISP.MI   | Intesa Sanpaolo        | IT        | Financials  |   0.282 |          0.056  |             516.5  | True   |
|     22 | IFX.DE   | Infineon               | DE        | Tech        |   0.278 |          0.0513 |             473.46 | True   |
|     25 | BAYN.DE  | Bayer                  | DE        | Health      |   0.266 |          0.0467 |             430.41 | True   |
|     27 | RR.L     | Rolls-Royce            | UK        | Industrials |   0.262 |          0.042  |             387.37 | True   |
|     44 | ANTO.L   | Antofagasta            | UK        | Materials   |   0.199 |          0.0373 |             344.33 | True   |
|     56 | CAT      | Caterpillar            | US        | Industrials |   0.177 |          0.0327 |             301.29 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
