# Trading 212 Practice vs simulation (main)

**27 fills.** Value-weighted cost per trade: real **99 bps** (price vs the day's close +78 bps + fees 20 bps) against the model's **32 bps**: 3.1x the model (the go-live rule asks for no more than about 2x).

Price vs close is noisy for any single trade (orders sent at the weekend fill at the open, the model assumes the close); only the average over many trades means much.

| signal_date   | fill_day   | ticker   | side   |   shares |   value_GBP |   vs_close_bps |   real_fees_bps |   real_total_bps |   model_cost_bps |
|:--------------|:-----------|:---------|:-------|---------:|------------:|---------------:|----------------:|-----------------:|-----------------:|
| 2026-10-16    | 2026-10-19 | TXN      | buy    |   3.1365 |      667    |          263.6 |            15   |            278.6 |             25   |
| 2026-10-16    | 2026-10-19 | AMD      | buy    |   1.64   |      680.15 |          273.2 |            15   |            288.2 |             25   |
| 2026-10-16    | 2026-10-19 | AMAT     | buy    |   2.1187 |      677.58 |          317.8 |            15.1 |            332.9 |             25   |
| 2026-10-16    | 2026-10-19 | MU       | buy    |   0.9867 |      676.65 |          100.5 |            14.9 |            115.4 |             25   |
| 2026-10-16    | 2026-10-19 | PANW     | buy    |   2.5356 |      675.38 |          232   |            15   |            247   |             25   |
| 2026-10-16    | 2026-10-19 | LRCX     | buy    |   3.2855 |      680.67 |          144   |            15   |            159   |             25   |
| 2026-10-16    | 2026-10-19 | STAN.L   | buy    |  30.716  |      647.19 |          134.7 |            50.1 |            184.7 |             60   |
| 2026-10-16    | 2026-10-19 | RR.L     | buy    |  48.373  |      647.23 |           48.1 |            50.1 |             98.1 |             60   |
| 2026-10-16    | 2026-10-19 | BARC.L   | buy    | 151      |      639.64 |          146.1 |            50   |            196.1 |             60   |
| 2026-10-16    | 2026-10-19 | BAYN.DE  | buy    |  17.394  |      651.09 |          244.2 |            15.1 |            259.3 |             25   |
| 2026-10-16    | 2026-10-19 | BNP.PA   | buy    |   8.636  |      640.26 |           82.4 |            55   |            137.4 |             65   |
| 2026-10-16    | 2026-10-19 | IFX.DE   | buy    |  14.761  |      651.3  |          -22.8 |            15   |             -7.8 |             25   |
| 2026-10-16    | 2026-10-19 | INGA.AS  | buy    |  25.727  |      648.39 |          144   |            15   |            159   |             25   |
| 2026-10-16    | 2026-10-19 | BBVA.MC  | buy    |  33.363  |      644.46 |           92.4 |            15.1 |            107.4 |             45   |
| 2026-10-16    | 2026-10-19 | UBSG.SW  | buy    |  18.022  |      636.77 |          -61.4 |            15.1 |            -46.3 |             25   |
| 2026-11-06    | 2026-11-09 | BAYN.DE  | sell   |   4.383  |      201.1  |          286.1 |            14.9 |            301   |             25   |
| 2026-11-27    | 2026-11-30 | AMD      | sell   |   1.64   |      545.17 |         -122.5 |            15   |           -107.5 |             25.2 |
| 2026-11-27    | 2026-11-30 | WPP.L    | buy    | 145.8    |      584.66 |           90.6 |             0   |             90.6 |             10   |
| 2026-12-04    | 2026-12-07 | TXN      | sell   |   3.1365 |      667.4  |          -74.4 |            15   |            -59.4 |             25.2 |
| 2026-12-04    | 2026-12-07 | PANW     | sell   |   0.788  |      286.85 |         -387.1 |            15   |           -372.1 |             25.2 |
| 2026-12-04    | 2026-12-07 | MU       | sell   |   0.9867 |      517.77 |          -49.8 |            15.1 |            -34.8 |             25.2 |
| 2026-12-04    | 2026-12-07 | ENI.MI   | buy    |  30.419  |      627.64 |           69.4 |            15   |             84.4 |             45   |
| 2026-12-04    | 2026-12-07 | TGT      | buy    |   4.611  |      632.56 |          -27.4 |            15   |            -12.4 |             25   |
| 2026-12-11    | 2026-12-14 | AMAT     | buy    |   0.4016 |       96.22 |          380.5 |            14.5 |            395   |             25   |
| 2026-12-11    | 2026-12-14 | LRCX     | buy    |   1.002  |      140.82 |          373.1 |            14.9 |            388   |             25   |
| 2026-12-18    | 2026-12-21 | AMAT     | sell   |   2.5203 |      637.6  |         -181   |            15.1 |           -165.9 |             25.2 |
| 2026-12-18    | 2026-12-21 | LRCX     | sell   |   4.2875 |      648.12 |         -113.5 |            15   |            -98.6 |             25.2 |

## Account value

At each weekend run, both valued at Friday's close.

| date       |   Trading 212 |   simulated |   difference |
|:-----------|--------------:|------------:|-------------:|
| 2026-10-18 |       9999.99 |    10000    |        -0.01 |
| 2026-10-24 |       9426.27 |     9641.82 |      -215.55 |
| 2026-10-31 |       9656.08 |     9789.51 |      -133.43 |
| 2026-11-07 |       9259.66 |     9366.37 |      -106.71 |
| 2026-11-14 |       9870.05 |    10049    |      -178.99 |
| 2026-11-21 |       8990.59 |     9072.81 |       -82.22 |
| 2026-11-28 |       9177.32 |     9323.94 |      -146.62 |
| 2026-12-05 |       9574.72 |     9754.3  |      -179.58 |
| 2026-12-12 |       9264.46 |     9369.74 |      -105.28 |
| 2026-12-19 |       9509.59 |     9645.82 |      -136.23 |
| 2026-12-26 |       9651.85 |     9769.74 |      -117.89 |

## Holdings that differ

Valued at the 2026-12-24 close. Lists stocks held in only one account, and stocks in both whose share counts are more than 5% apart (smaller gaps from fill prices and rounding are left out).

**2 stocks held in only one account** (Trading 212 only: none; simulated only: BP.L, TTE.PA). At the same prices these rows, cash included, come to **-64.70**: that much of the gap between the two account values is down to holding different things. The rest comes from small share-count gaps and Trading 212's own prices.

| ticker   | name          | held in        |   Trading 212 shares |   simulated shares |   Trading 212 value |   simulated value |   difference |
|:---------|:--------------|:---------------|---------------------:|-------------------:|--------------------:|------------------:|-------------:|
| BP.L     | BP            | simulated only |                    0 |           115.441  |                0    |            648.43 |      -648.43 |
| TTE.PA   | TotalEnergies | simulated only |                    0 |             9.8115 |                0    |            648.03 |      -648.03 |
| CASH     |               |                |                      |                    |             1526.71 |            294.95 |      1231.76 |
