# PowerCharge EV

EV charging peaked at **06:00 UTC**. To understand what that meant for the grid, I looked at where the demand came from, how customers charged, and which substations were approaching capacity.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Hourly EV charging consumption](finding.png)

## Findings

Residential customers were more likely to charge weekly than daily or occasionally. Average electricity use varied only slightly between clear, rainy and snowy conditions.

The notebook ranks substations by estimated utilization for a closer look. Before choosing where to upgrade, the utility would need total demand at each substation for the same hours. That would show whether EV charging and the wider grid peak together.

## Charging patterns and the grid

Seven questions connect charging behavior with grid planning. The notebook matches charging observations with weather by station and timestamp, then joins substation locations and line capacities. The hourly chart sums recorded energy in kWh.

The station ranking is a starting point for closer inspection. Its calculation divides energy in kWh by line capacity in kW and multiplies by 100. Interpreting that as a load percentage requires knowing the duration of the measurement interval. The code also filters the resulting percentage at **0.8**, while the summary discusses **80%**. A capacity decision needs interval loads in kW, measured over the same window as total station demand.

## Data and setup

The [data folder](data/) contains the charging, weather and substation source files. A full rerun requires two additional prepared inputs, `ev_distribution_with_location.csv` and `substations_with_location.csv`. Those files are missing from the available dataset.

Place the two prepared location files and `weather_dataset.csv` beside the notebook. The saved charts and tables can be read on GitHub while the prepared inputs are unavailable.

### Open the notebook

To explore the saved results, open [solution.ipynb](solution.ipynb) on GitHub. To run the analysis locally, prepare the inputs above, then run these commands from this project folder.

```sh
python -m pip install -r ../requirements.txt seaborn plotly
python -m jupyter lab solution.ipynb
```

In JupyterLab, choose **Run → Run All Cells**.
