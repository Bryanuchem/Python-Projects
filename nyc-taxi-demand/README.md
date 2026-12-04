# NYC Taxi Demand

Where were New York’s yellow taxis busiest in January 2016? Manhattan had the most pickups and generated the highest total fares.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Yellow taxi pickups by hour of day](finding.png)

## Findings

I compared pickups by hour and weekday, then looked at how trip speeds changed throughout the day. I also checked for rides that took a long time or covered a long distance but earned a low fare. Only a small number of trips in the sample fit that pattern. Measuring the actual profit on those rides would also require the drivers’ costs.

## Data and setup

Place the January 2016 yellow taxi Parquet next to `solution.ipynb`. The borough analysis also requires a `pickup_borough` column derived from the pickup zone. The map reads `data/taxi_zones.shp` and its companion files. [Trip data](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet) · [TLC records and zone files](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
