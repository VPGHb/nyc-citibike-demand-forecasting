# Forecasting NYC Citi Bike demand with PySpark

For someone who takes Citi Bike to work, an empty station can throw off the entire commute. The same thing can happen at the other end of the trip if there’s nowhere to dock the bike. By the time a crew arrives to move bikes, the situation may have changed again.

Our team wanted to see whether we could give crews an hour’s notice. We used 13.8 million trips from September through November 2026 to predict how many bikes riders would pick up and return at 2,531 stations across New York City.

I used this project to work on the foundations of supervised machine learning. The part I found most useful was figuring out what to measure. A station can have 30 pickups and 30 returns and end the hour with the same number of bikes. A quieter station with 12 pickups and two returns loses ten.

[Open the notebook](forecast.ipynb) · [Read the case study](CASE_STUDY.md) · [Inspect the scores](results/november.tsv) · [Explore all 20 stations](results/station-rankings.tsv)

## Did the decision trees beat the historical average?

We trained one regression tree for pickups and another for returns. Both improved on our historical averages. When we subtracted returns from pickups to estimate how many bikes a station would lose, the historical averages came closer to the actual counts.

![November mean absolute errors for net depletion, pickups and returns](figures/errors.png)

Across 1,812,196 November station-hours, lower mean absolute error (MAE) means a smaller average miss, in bikes per station-hour.

| Forecast | Historical MAE | Tree MAE | Change in error |
|---|---:|---:|---:|
| Pickups | 1.4501 | **1.2145** | −16.25% |
| Returns | 1.4588 | **1.2047** | −17.42% |
| Net depletion | **1.2433** | 1.3463 | +8.28% |

What helped me understand this result was trying it with a few numbers. If both forecasts are five bikes too high, the errors cancel when we subtract them. If pickups are two too high and returns are two too low, we overestimate the loss by four bikes. That’s why we checked net depletion separately.

## How we forecast the next hour

![Spark processing, historical benchmark, two regression trees and November testing](figures/methodology.png)

We trained on September and October 2026. For each November forecast, the model could use only information available at the start of the hour. For example, to forecast Tuesday from 8 to 9 AM, we used the counts from 7 to 8 AM that morning, 8 to 9 AM on Monday and 8 to 9 AM the previous Tuesday. Those six counts, plus the hour, day of the week and weekend flag, gave us nine inputs. We kept both trees fixed throughout November.

## What happened at rush hour?

![Network pickups and returns by hour in September and October](figures/hourly.png)

Pickups averaged 10,669 during the 8 AM hour and 16,052 during the 5 PM hour. The evening peak was about 50% higher. Citywide totals can hide very different conditions at individual stations.

| November 10, 8–9 AM | Tree net | Historical net | Actual net |
|---|---:|---:|---:|
| W 44 St & 11 Ave | +33.96 | +26.31 | +40 |
| E 10 St & Ave A | +33.58 | +37.44 | +18 |
| Greenwich St & Hubert St | −52.79 | −38.10 | −56 |

At W 44 St and E 10 St, the trees predicted almost the same loss, about 34 bikes. One station actually lost 40 and the other lost 18. That 22-bike difference is why I’d use a forecast to decide where to check first. I’d still want to know how many bikes and open docks were available before sending a truck.

## How often were forecasts within one bike?

![November forecasts within one bike, by model and target](figures/within-one-bike.png)

The trees came within one bike for 70.27% of pickup counts and 68.98% of returns. For net depletion, historical averages led 64.90% to 63.11%. These percentages include quiet hours. The trip records cannot tell us how often a station ran out of bikes.

## Where did riders start and end their trips?

![Top ten pickup stations, led by W 21 St and 6 Ave](figures/stations.png)

W 21 St & 6 Ave recorded 35,831 pickups in the training months. Volume tells us how busy the station was. Its returns determine whether it lost bikes overall.

![Top ten directed station pairs in the three monthly archives](figures/routes.png)

Riders made 2,933 trips from 55 Ave & Center Blvd to Vernon Blvd & 50 Ave and 2,629 in reverse. That difference of 304 trips covers only this pair. This exploratory chart uses all three archives and played no role in training.

## Reproduce in Colab

Open [Google Colab](https://colab.research.google.com/) and choose **File → Upload notebook**. Choose `forecast.ipynb`, run the install and setup cells, then pause.

Download the NYC archives from the [Citi Bike trip archive](https://s3.amazonaws.com/tripdata/index.html). Use `202609-citibike-tripdata.zip`, `202610-citibike-tripdata.zip` and `202611-citibike-tripdata.zip`. Upload these three ZIP files or their 13 extracted CSV parts to `/content/citibike/`. The code expects five September parts and four each for October and November. It checks each part against the original row counts. If the archive changes, inspect differences before changing the checks.

After upload completes, run the remaining cells in order. Allow space for 2.72 GB of CSVs plus intermediate Spark files. The last cell downloads aggregate outputs. Use a fresh Colab runtime with Java 17 or newer. The original run reported Spark 4.2.1. Dependency versions in [requirements.txt](requirements.txt) describe the intended environment.

## Project context

This was a team project. The charts and tables show our original Spark results. [Citi Bike System Data](https://citibikenyc.com/system-data) provided the trip records. This repository includes aggregate results and excludes raw rides.
