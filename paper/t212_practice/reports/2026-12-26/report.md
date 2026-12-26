# Weekly rebalance — signal date 2026-12-24

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,662.45 GBP**, cash before trades 1,526.71
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name          | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:--------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| BUY    | BP.L     | BP            | UK        | 112.387  |            561.7  | GBp         |          631.28 |           3.79 | enter    |
| BUY    | TTE.PA   | TotalEnergies | FR        |   9.5579 |             78.89 | EUR         |          631.28 |           4.1  | enter    |

## Target portfolio

Sector mix: Financials 6, Energy 3, Tech 2, Staples 1, Health 1, Comms 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | TGT      | Target             | US        | Staples     |   0.465 |          0.0653 |             631.28 | True   |
|      2 | ENI.MI   | Eni                | IT        | Energy      |   0.459 |          0.0653 |             631.28 | True   |
|      3 | BAYN.DE  | Bayer              | DE        | Health      |   0.432 |          0.0653 |             631.28 | True   |
|      4 | BP.L     | BP                 | UK        | Energy      |   0.427 |          0.0653 |             631.28 | False  |
|      5 | TTE.PA   | TotalEnergies      | FR        | Energy      |   0.425 |          0.0653 |             631.28 | False  |
|      6 | WPP.L    | WPP                | UK        | Comms       |   0.423 |          0.0653 |             631.28 | True   |
|     13 | BBVA.MC  | BBVA               | ES        | Financials  |   0.277 |          0.0653 |             631.28 | True   |
|     17 | INGA.AS  | ING Group          | NL        | Financials  |   0.258 |          0.0653 |             631.28 | True   |
|     36 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.197 |          0.0653 |             631.28 | True   |
|     42 | PANW     | Palo Alto Networks | US        | Tech        |   0.181 |          0.0653 |             631.28 | True   |
|     43 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.177 |          0.0653 |             631.28 | True   |
|     53 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.166 |          0.0653 |             631.28 | True   |
|     79 | IFX.DE   | Infineon           | DE        | Tech        |   0.091 |          0.0653 |             631.28 | True   |
|    130 | STAN.L   | Standard Chartered | UK        | Financials  |  -0.003 |          0.0653 |             631.28 | True   |
|    144 | BARC.L   | Barclays           | UK        | Financials  |  -0.043 |          0.0653 |             631.28 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
