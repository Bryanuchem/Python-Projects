# PowerCharge EV

EV charging peaked at **06:00 UTC**. To understand what that meant for the grid, I looked at where the demand came from, how customers charged, and which substations were approaching capacity.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Hourly EV charging consumption](finding.png)

## Findings

Residential customers were more likely to charge weekly than daily or occasionally. Average electricity use varied only slightly between clear, rainy and snowy conditions.

The notebook flags substations with estimated utilization above 80% for a closer look. Before choosing where to upgrade, the utility would need total demand at each substation for the same hours. That would show whether EV charging and the wider grid peak together.

## Data and setup

The [data folder](data/) contains the charging, weather and substation source files. A full rerun requires two additional prepared inputs, `ev_distribution_with_location.csv` and `substations_with_location.csv`. Those files are missing from the available dataset.
