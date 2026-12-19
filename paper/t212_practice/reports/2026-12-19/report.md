# Weekly rebalance — signal date 2026-12-18

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,524.69 GBP**, cash before trades 242.92
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

| side   | ticker   | name              | country   |   shares |   ref_price_local | quote_ccy   |   est_value_GBP |   est_cost_GBP | reason   |
|:-------|:---------|:------------------|:----------|---------:|------------------:|:------------|----------------:|---------------:|:---------|
| SELL   | AMAT     | Applied Materials | US        |   2.5203 |            328.26 | USD         |          646.73 |           1.63 | exit     |
| SELL   | LRCX     | Lam Research      | US        |   4.2875 |            197.18 | USD         |          660.87 |           1.67 | exit     |
| BUY    | BP.L     | BP                | UK        | 113.991  |            545.9  | GBp         |          622.28 |           3.73 | enter    |
| BUY    | TTE.PA   | TotalEnergies     | FR        |   9.6883 |             76.57 | EUR         |          622.28 |           4.04 | enter    |

## Target portfolio

Sector mix: Financials 6, Energy 3, Tech 2, Health 1, Comms 1, Staples 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | ENI.MI   | Eni                | IT        | Energy      |   0.461 |          0.0653 |             622.28 | True   |
|      2 | BAYN.DE  | Bayer              | DE        | Health      |   0.448 |          0.0653 |             622.28 | True   |
|      3 | WPP.L    | WPP                | UK        | Comms       |   0.447 |          0.0653 |             622.28 | True   |
|      4 | TGT      | Target             | US        | Staples     |   0.438 |          0.0653 |             622.28 | True   |
|      5 | BP.L     | BP                 | UK        | Energy      |   0.423 |          0.0653 |             622.28 | False  |
|      6 | TTE.PA   | TotalEnergies      | FR        | Energy      |   0.4   |          0.0653 |             622.28 | False  |
|      9 | INGA.AS  | ING Group          | NL        | Financials  |   0.314 |          0.0653 |             622.28 | True   |
|     15 | BBVA.MC  | BBVA               | ES        | Financials  |   0.274 |          0.0653 |             622.28 | True   |
|     22 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.237 |          0.0653 |             622.28 | True   |
|     28 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.217 |          0.0653 |             622.28 | True   |
|     29 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.215 |          0.0653 |             622.28 | True   |
|     31 | PANW     | Palo Alto Networks | US        | Tech        |   0.213 |          0.0653 |             622.28 | True   |
|     65 | IFX.DE   | Infineon           | DE        | Tech        |   0.121 |          0.0653 |             622.28 | True   |
|     98 | STAN.L   | Standard Chartered | UK        | Financials  |   0.062 |          0.0653 |             622.28 | True   |
|    140 | BARC.L   | Barclays           | UK        | Financials  |  -0.035 |          0.0653 |             622.28 | True   |

## What the model is leaning on (feature importance, gain)

| gain   |
|--------|

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
