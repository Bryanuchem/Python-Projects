# NYC Taxi Demand

A fleet planner wants to understand when yellow taxi pickups concentrate and how daily demand varies. The analysis measures recorded pickups during January 2016.

[Analysis notebook](solution.ipynb) · [Business questions](questions.txt)

![NYC Taxi Demand result chart](finding.png)

The notebook opens with selected findings, then addresses all 13 original questions in order. It explains where the available data limits an answer.

## Findings

10,905,067 January pickups. The busiest hour was 18:00 (692,038 pickups). The busiest date was 30 Jan and the quietest was 23 Jan.

Results cover the selected calendar month. Weekday comparisons use the mean per date to account for unequal weekday counts. Unknown and unmapped pickup locations are counted separately from named zones. Recorded pickups describe realized demand.

## Data and reproducibility

[NYC Taxi and Limousine Commission trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), January 2016 yellow taxi Parquet. The notebook reads selected time, distance, fare, payment and pickup-zone columns. The zone lookup provides human-readable zone and borough names.

Install the dependencies from the repository root with `python -m pip install -r requirements.txt`. Download the official files before running from this folder.

```sh
mkdir -p data
curl -fL https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet -o data/yellow_tripdata_2016-01.parquet
curl -fL https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv -o data/taxi_zone_lookup.csv
```

Open `solution.ipynb` in Jupyter and run all cells.

[Original Colab notebook](https://colab.research.google.com/drive/1oTuG57fGIYo1C7e0N1TQ7afvIOiRH115)
