# Weekly rebalance — signal date 2026-12-24

- Broker: **t212**, base currency **GBP**
- Account equity (managed): **9,769.74 GBP**, cash before trades 294.95
- Market regime exposure: **100%**

## Orders to place

Place sells first, then buys. Prices are the last close and only a guide: use limit orders a little through the current quote. London prices are in pence (GBp).

_No trades needed this week._

## Target portfolio

Sector mix: Financials 6, Energy 3, Tech 2, Staples 1, Health 1, Comms 1, Industrials 1 (cap 15 per sector).

|   rank | ticker   | name               | country   | sector      |   score |   target_weight |   target_value_GBP | held   |
|-------:|:---------|:-------------------|:----------|:------------|--------:|----------------:|-------------------:|:-------|
|      1 | TGT      | Target             | US        | Staples     |   0.465 |          0.0653 |             638.29 | True   |
|      2 | ENI.MI   | Eni                | IT        | Energy      |   0.459 |          0.0653 |             638.29 | True   |
|      3 | BAYN.DE  | Bayer              | DE        | Health      |   0.432 |          0.0653 |             638.29 | True   |
|      4 | BP.L     | BP                 | UK        | Energy      |   0.427 |          0.0653 |             638.29 | True   |
|      5 | TTE.PA   | TotalEnergies      | FR        | Energy      |   0.425 |          0.0653 |             638.29 | True   |
|      6 | WPP.L    | WPP                | UK        | Comms       |   0.423 |          0.0653 |             638.29 | True   |
|     13 | BBVA.MC  | BBVA               | ES        | Financials  |   0.277 |          0.0653 |             638.29 | True   |
|     17 | INGA.AS  | ING Group          | NL        | Financials  |   0.258 |          0.0653 |             638.29 | True   |
|     36 | BNP.PA   | BNP Paribas        | FR        | Financials  |   0.197 |          0.0653 |             638.29 | True   |
|     42 | PANW     | Palo Alto Networks | US        | Tech        |   0.181 |          0.0653 |             638.29 | True   |
|     43 | UBSG.SW  | UBS Group          | CH        | Financials  |   0.177 |          0.0653 |             638.29 | True   |
|     53 | RR.L     | Rolls-Royce        | UK        | Industrials |   0.166 |          0.0653 |             638.29 | True   |
|     79 | IFX.DE   | Infineon           | DE        | Tech        |   0.091 |          0.0653 |             638.29 | True   |
|    130 | STAN.L   | Standard Chartered | UK        | Financials  |  -0.003 |          0.0653 |             638.29 | True   |
|    144 | BARC.L   | Barclays           | UK        | Financials  |  -0.043 |          0.0653 |             638.29 | True   |

## What the model is leaning on (feature importance, gain)

|            |   gain |
|:-----------|-------:|
| mom_3      |  214.3 |
| mom_12_1   |  212.1 |
| rev_1w     |  207.6 |
| beta       |  199.5 |
| dv_trend   |  194.4 |
| log_dv60   |  193.8 |
| rev_1m     |  191.2 |
| idio_vol   |  190.9 |
| skew_60    |  186.3 |
| vol_60     |  183.4 |
| vol_ratio  |  181.8 |
| dist_high  |  167.1 |
| mom_6_1    |  152.5 |
| max_ret_21 |  152.4 |
| ma200      |  142.7 |

## After you trade

Update `holdings.csv` with your actual filled share quantities and the cash balance from your broker, so next week's run starts from what you really hold.
