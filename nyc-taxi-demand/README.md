# NYC Taxi Demand

A fleet planner wants to understand when yellow taxi pickups concentrate and how daily demand varies. The analysis measures recorded pickups during January 2016.

[Original notebook](solution.ipynb) · [Original questions](questions.txt)

![Trip counts by pickup hour](finding.png)

## From the original notebook summary

These excerpts and the chart above come from the original notebook and its saved outputs.

> - Manhattan consistently shows the highest demand for pickups.
> - Manhattan generates the highest total fares.
> - Average trip speeds were analyzed by time of day, showing how speeds vary throughout the hours.
> - Potentially unprofitable trips (low fares, long durations/distances) were identified and analyzed by hour and zone, although the number of such trips in this dataset sample was small.

The original summary contains placeholders for several percentages. The notebook keeps those placeholders as authored.

## Data and setup

The [NYC TLC trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) provide the [January 2016 yellow taxi Parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet). The original notebook reads it from its working directory. Borough sections expect a precomputed `pickup_borough` field, which is absent from the current release. The mapping section also expects the taxi zone shapefile and its companion files in `data/`.
