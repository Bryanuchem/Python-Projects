# NYC Taxi Demand

A fleet planner wants to understand when yellow taxi pickups concentrate and how daily demand varies. The analysis measures recorded pickups during January 2016.

[Original analysis notebook](solution.ipynb) · [Business questions](questions.txt)

![NYC Taxi Demand result chart](finding.png)

The linked notebook is the original submission with its original code, markdown, and saved outputs. The chart and independently rerun figures below come from the [reproducible derivative](https://github.com/Bryanuchem/Python-Projects/blob/3a7e730ed7310b6e436e88d417ed985b73e41af2/nyc-taxi-demand/solution.ipynb).

## Findings

10,905,067 January pickups. The busiest hour was 18:00 (692,038 pickups). The busiest date was 30 Jan and the quietest was 23 Jan.

Results cover the selected calendar month. Weekday comparisons use the mean per date to account for unequal weekday counts. Unknown and unmapped pickup locations are counted separately from named zones. Recorded pickups describe realized demand.

## Data and reproducibility

The original notebook reads the Parquet from its working directory, references a precomputed `pickup_borough` column, and expects shape files at `data/taxi_zones.shp` for its map. The current official Parquet does not contain `pickup_borough`. The commands below are for the reproducible derivative, which uses the published taxi-zone lookup.

[NYC Taxi and Limousine Commission trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), January 2016 yellow taxi Parquet. The notebook reads selected time, distance, fare, payment and pickup-zone columns. The zone lookup provides human-readable zone and borough names.

Install the dependencies from the repository root with `python -m pip install -r requirements.txt`. Download the official files before running from this folder.

```sh
mkdir -p data
curl -fL https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet -o data/yellow_tripdata_2016-01.parquet
curl -fL https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv -o data/taxi_zone_lookup.csv
```

For a clean rerun, save the linked reproducible derivative in the project folder, open it in Jupyter, and run all cells.

[Original Colab notebook](https://colab.research.google.com/drive/1oTuG57fGIYo1C7e0N1TQ7afvIOiRH115)
