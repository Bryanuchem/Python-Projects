# NYC Yellow Taxi Trips

Where and when did people hail yellow taxis in January 2016? Manhattan led the boroughs in both pickups and total fares.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Yellow taxi pickups by hour of day](finding.png)

The notebook compares pickup patterns by hour and weekday, then examines fares, tips, trip lengths and speeds. It also identifies a small group of long trips with low fares. Those trips are worth examining because they kept a cab occupied for relatively little fare revenue. Assessing profitability would require operating costs.

## Data and setup

Place the January 2016 yellow taxi Parquet next to `solution.ipynb`. The borough analysis also requires a `pickup_borough` column derived from the pickup zone. The map reads `data/taxi_zones.shp` and its companion files. [Trip data](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet) · [TLC records and zone files](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
