# Weekly rebalance — signal date 2026-12-04

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,626.09 GBP**, cash before trades 272.59
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name               | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:-------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | MU       | Micron Technology  | US        |   0.9867 |            727.08 | USD         |          553.31 |           1.39 | exit     |
| SELL   | PANW     | Palo Alto Networks | US        |   0.788  |            466.61 | USD         |          283.58 |           0.71 | resize   |
| SELL   | TXN      | Texas Instruments  | US        |   3.1365 |            282.19 | USD         |          682.63 |           1.72 | exit     |
| BUY    | ENI.MI   | Eni                | IT        |  30.4197 |             24.79 | EUR         |          628.9  |           2.83 | enter    |
| BUY    | TGT      | Target             | US        |   4.611  |            176.84 | USD         |          628.89 |           1.57 | enter    |

## Target portfolio

Sector mix: Financials 6, Tech 4, Comms 1, Energy 1, Staples 1, Industrials 1, Health 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | WPP.L    | WPP                | UK        | Comms       |   0.471 |          0.0653 |              628.9 | True   |
|      2 | ENI.MI   | Eni                | IT        | Energy      |   0.444 |          0.0653 |              628.9 | False  |
|      3 | TGT      | Target             | US        | Staples     |   0.433 |          0.0653 |              628.9 | False  |
|      6 | PANW     | Palo Alto Networks | US        | Tech        |   0.37  |          0.0653 |              628.9 | True   |
|     12 | INGA.AS  | ING Group          | NL        | Financials  |   0.333 |          0.0653 |              628.9 | True   |
|     13 | STAN.L   | Standard Chartered | UK        | Financials  |   0.305 |          0.0653 |              628.9 | True   |
|     15 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.292 |          0.0653 |              628.9 | True   |
|     20 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.272 |          0.0653 |              628.9 | True   |
|     21 | IFX.DE   | Infineon           | DE        | Tech        |   0.27  |          0.0653 |              628.9 | True   |
|     23 | BBVA.MC  | BBVA               | ES        | Financials  |   0.251 |          0.0653 |              628.9 | True   |
|     24 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.245 |          0.0653 |              628.9 | True   |
|     40 | BAYN.DE  | Bayer              | DE        | Health      |   0.195 |          0.0653 |              628.9 | True   |
|     49 | AMAT     | Applied Materials  | US        | Tech        |   0.181 |          0.0653 |              628.9 | True   |
|     70 | LRCX     | Lam Research       | US        | Tech        |   0.131 |          0.0653 |              628.9 | True   |
|     92 | BARC.L   | Barclays           | UK        | Financials  |   0.065 |          0.0653 |              628.9 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
