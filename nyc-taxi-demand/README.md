# NYC Taxi Demand

Where were New York’s yellow taxis busiest in January 2016? Manhattan had the most pickups and generated the highest total fares.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Yellow taxi pickups by hour of day](finding.png)

## Findings

I compared pickups by hour and weekday, then looked at how trip speeds changed throughout the day. I also checked for rides that took a long time or covered a long distance but earned a low fare. Only a small number of trips in the sample fit that pattern. Measuring the actual profit on those rides would also require the drivers’ costs.

## Trip length, fares and tips

The 13 questions follow the trip from pickup through payment. They compare daily and weekly demand, fares by borough, trip distances, travel times, speed and recorded tips.

| Measure in the saved fare and distance results | Value |
| --- | ---: |
| Average fare per trip | $11.88 |
| Average fare per mile | $3.96 |
| Trips under one mile | 21.86% |
| Trips over ten miles | 4.37% |

Short rides were much more common than trips over ten miles in these results. The notebook also flags unusually long rides with low fares and checks for zero-fare records. The saved cells show different row counts across stages, so these figures describe the displayed results and should not be extrapolated to the full month.

## Data and setup

Place the January 2016 yellow taxi Parquet next to `solution.ipynb`. The borough analysis also requires a `pickup_borough` column derived from the pickup zone. The map reads `data/taxi_zones.shp` and its companion files. [Trip data](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet) · [TLC records and zone files](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

For the borough breakdown, join the trip file’s `PULocationID` to `LocationID` in the [TLC zone lookup](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv) and name the resulting borough field `pickup_borough` in the local input. For the final map, extract the full shapefile archive together, including the `.shx` and `.dbf` files.

### Open the notebook

To explore the saved results, open [solution.ipynb](solution.ipynb) on GitHub. To run the analysis locally, prepare the inputs above, then run these commands from this project folder.

```sh
python -m pip install -r ../requirements.txt seaborn geopandas
python -m jupyter lab solution.ipynb
```

In JupyterLab, choose **Run → Run All Cells**.
