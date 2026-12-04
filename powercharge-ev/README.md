# PowerCharge EV

A utility planning team wants to identify where and when recorded EV energy use is concentrated and whether the available weather and capacity data are suitable for further investigation.

[Original notebook](solution.ipynb) · [Original questions](questions.txt)

![Hourly EV charging consumption](finding.png)

## From the original notebook summary

These excerpts and the chart above come from the original notebook and its saved outputs.

> - **Peak Charging Times:** The analysis of hourly consumption identified peak EV charging times, which is crucial for understanding the strain on the grid at specific hours. The peak charging hour was identified at 6 AM (UTC).
> - **Charging Habits:** Customer charging habits differ across customer types (Commercial, Industrial, Residential). Understanding these differences can help in developing targeted strategies for load management and optimizing charging infrastructure. For example, Residential customers show a higher tendency for weekly charging habits compared to daily or occasional.
> - **Weather Impact:** The analysis showed a slight variation in average electricity consumption across different weather conditions (Clear, Rainy, Snowy). While the differences may not be drastic in this dataset, it's important to consider potential weather impacts on charging demand, especially in extreme conditions.
> - **Further Data Collection:** To gain a more comprehensive understanding, consider collecting data on total electricity demand to analyze the true overlap with EV charging and identify potential grid constraints more accurately. Continue monitoring EV charging patterns and weather impacts to refine strategies.

The upgrade discussion in the original summary depends on its utilization calculation and prepared inputs.

## Data and setup

The three supplied source CSVs are in [data/](data/). The original notebook also expects `ev_distribution_with_location.csv` and `substations_with_location.csv`. Those prepared files were unavailable, so a clean rerun of the original requires recovering or reconstructing them.
