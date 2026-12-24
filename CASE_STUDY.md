# From individual rides to station decisions

[Project overview](README.md) · [Notebook](forecast.ipynb)

## Building a reliable timeline

A trip starting at 8:50 AM and ending at 9:10 AM contributes one pickup in the origin’s 8 AM hour and one return in the destination’s 9 AM hour. We counted the two events independently, using their own timestamps.

| NYC archive | CSV parts | Ride records |
|---|---:|---:|
| September 2026 | 5 | 4,982,855 |
| October 2026 | 4 | 5,088,365 |
| November 2026 | 4 | 3,729,718 |
| Total | 13 | 13,800,938 |

The audit found no duplicate or missing ride IDs. There were 7,652 missing start station IDs and 41,172 missing end IDs. We kept each valid endpoint and did not invent station IDs. We filtered by actual event time because 549 trips began outside their file’s month.

All 1,137 reversed timestamps fell in the repeated November 1 hour. We excluded these trips. For forecasting we also excluded November 1 at 1 and 2 AM and November 2 and 8 at 1 AM because the ambiguous hour affected a target or historical input.

## Why the sample size changes

Spark found 3,300,705 station-hours with recorded activity before restricting the cohort. We excluded 20 stations that first appeared in November. A grid of 2,531 known stations and 2,184 clock hours produced 5,527,704 rows, including zero counts. Without those rows, the previous observation could refer to a much earlier hour.

The first week established weekly history. Removing those 168 hours plus four affected November hours left 5,092,372 observations. September and October provided 3,280,176 training rows and November provided 1,812,196 test rows.

## Comparing forecasts

The baseline averaged training counts for each station, hour and weekday or weekend category. Two Spark ML regression trees used hour, day of week, a weekend flag and two counts at each of three lags (1, 24 and 168 hours). Maximum depth was 6, minimum child size was 30 and the seed was 13234. The trees had no station identifier. Station-specific historical patterns might help explain the baseline’s advantage on net loss, but this experiment did not isolate that effect.

| Root mean squared error (bikes per station-hour) | Historical | Trees |
|---|---:|---:|
| Pickups | 3.1950 | 2.3448 |
| Returns | 3.1928 | 2.3462 |
| Net depletion | 2.4450 | 2.6601 |

RMSE gives larger errors more weight. It agreed with MAE about which method performed better for each target.

## November 10, 8–9 AM

The trees selected the ten largest predicted losses and ten largest gains. We broke ties by station ID. Positive values indicate losses through trips and negative values indicate gains. All columns are in bikes.

### Predicted losses

| Station | Tree net | Historical net | Actual net |
|---|---:|---:|---:|
| W 44 St & 11 Ave | +33.96 | +26.31 | +40 |
| E 10 St & Ave A | +33.58 | +37.44 | +18 |
| Grand St & Samuel Dickstein Plaza | +33.54 | +29.49 | +31 |
| E 6 St & Ave B | +31.74 | +40.62 | +23 |
| Ave D & E 3 St | +31.61 | +13.36 | +21 |
| Riverside Blvd & W 67 St | +30.86 | +28.13 | +39 |
| E 2 St & Ave A | +30.08 | +23.97 | +33 |
| W 43 St & 10 Ave | +28.97 | +28.97 | +30 |
| 1 Ave & E 38 St | +27.00 | +7.36 | +16 |
| Washington St & Gansevoort St | +25.43 | +2.90 | +11 |

### Predicted gains

| Station | Tree net | Historical net | Actual net |
|---|---:|---:|---:|
| Greenwich St & Hubert St | -52.79 | -38.10 | -56 |
| W 34 St & 11 Ave | -47.16 | -23.90 | -28 |
| Broadway & W 48 St | -47.16 | -25.62 | -27 |
| Dock 72 Way & Market St | -45.08 | -42.79 | -53 |
| E 47 St & Park Ave | -44.28 | -45.10 | -36 |
| E 59 St & Lexington Ave | -40.44 | -10.54 | -30 |
| E 40 St & Park Ave | -38.08 | -31.92 | -32 |
| E 40 St & 5 Ave | -36.44 | -44.41 | -47 |
| Broadway & W 38 St | -36.44 | -30.05 | -46 |
| Central Park S & Grand Army Plaza | -36.44 | -30.21 | -51 |

Both approaches got the direction right for all 20 selected stations. Selection by the trees and a single hour limit this comparison. It does not show whether either method could identify the true top ten throughout November.

## What I would test next

- Train a direct net-depletion model and compare both rankings against observed top-ten changes across a fresh month. Evaluate peak hours separately.
- Use live station status to distinguish low recorded activity from unavailable bikes. For new stations, evaluate a nearby-station fallback separately.
- Measure truck miles, time without bikes and time without free docks before claiming savings. Check neighborhood coverage to avoid overlooking stations with limited availability.
- Benchmark increasing data sizes. This run used local Spark in Colab with 48 shuffle partitions. It did not measure multi-node speedup. Keep exact trip times and station pairs restricted and share station-level summaries.

[Data source](https://citibikenyc.com/system-data) · [Spark ML documentation](https://spark.apache.org/docs/latest/ml-guide.html)
