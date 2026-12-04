# PowerCharge EV Charging Demand

Recorded EV charging demand peaked at **06:00 UTC**. For a utility deciding where to add capacity, the next question is whether that charging peak coincides with peak demand on the wider grid.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Hourly EV charging consumption](finding.png)

Residential customers more often charged weekly than daily or occasionally. Average charging consumption varied slightly across clear, rainy and snowy conditions.

The analysis recommends collecting total electricity demand at each substation. Comparing that demand with charging activity over the same hours would help identify where a capacity upgrade is warranted.

## Data and setup

The [data folder](data/) contains the charging, weather and substation source files. A full rerun requires two additional prepared inputs, `ev_distribution_with_location.csv` and `substations_with_location.csv`. Those files are missing from the available dataset.
