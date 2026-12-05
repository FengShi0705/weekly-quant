# Weekly rebalance — signal date 2026-12-04

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,461.11 GBP**, cash before trades 125.24
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name           | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:---------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| BUY    | AAL.L    | Anglo American | UK        |   6.3066 |              3552 | GBp         |          224.01 |           1.34 | resize   |

## Target portfolio

Sector mix: Financials 5, Tech 5, Materials 2, Industrials 2, Health 1 (cap 5 per sector).

|   rank | ticker   | name                   | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-----------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | BBVA.MC  | BBVA                   | ES        | Financials  |   0.402 |          0.098  |             927.19 | True   |
|      2 | STAN.L   | Standard Chartered     | UK        | Financials  |   0.393 |          0.0933 |             883.04 | True   |
|      4 | AMD      | Advanced Micro Devices | US        | Tech        |   0.386 |          0.0887 |             838.89 | True   |
|      5 | MU       | Micron Technology      | US        | Tech        |   0.384 |          0.084  |             794.73 | True   |
|     11 | SAN.MC   | Banco Santander        | ES        | Financials  |   0.343 |          0.0793 |             750.58 | True   |
|     12 | AAL.L    | Anglo American         | UK        | Materials   |   0.339 |          0.0747 |             706.43 | True   |
|     13 | AMAT     | Applied Materials      | US        | Tech        |   0.333 |          0.07   |             662.28 | True   |
|     15 | UCG.MI   | UniCredit              | IT        | Financials  |   0.321 |          0.0653 |             618.13 | True   |
|     16 | LRCX     | Lam Research           | US        | Tech        |   0.307 |          0.0607 |             573.97 | True   |
|     19 | ISP.MI   | Intesa Sanpaolo        | IT        | Financials  |   0.304 |          0.056  |             529.82 | True   |
|     20 | RR.L     | Rolls-Royce            | UK        | Industrials |   0.304 |          0.0513 |             485.67 | True   |
|     26 | IFX.DE   | Infineon               | DE        | Tech        |   0.277 |          0.0467 |             441.52 | True   |
|     31 | BAYN.DE  | Bayer                  | DE        | Health      |   0.245 |          0.042  |             397.37 | True   |
|     33 | ANTO.L   | Antofagasta            | UK        | Materials   |   0.238 |          0.0373 |             353.21 | True   |
|     48 | CAT      | Caterpillar            | US        | Industrials |   0.2   |          0.0327 |             309.06 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
