# PowerCharge EV

A utility planning team wants to identify where and when recorded EV energy use is concentrated and whether the available weather and capacity data are suitable for further investigation.

[Analysis notebook](solution.ipynb) · [Business questions](questions.txt)

![PowerCharge EV result chart](finding.png)

The notebook opens with selected findings, then addresses all 7 original questions in order. It explains where the available data limits an answer.

## Findings

After removing 403 exact repeats, 19:00 had the most recorded energy (4,561 kWh). 100.0% of records matched weather at the same station and timestamp.

The main results use distinct rows because there is no event ID. The notebook also reports the peak hour with every source row so readers can see how repeated rows affect the conclusion. A conflicting substation ID is excluded from the capacity lookup while its charging rows remain in demand totals. Weather coverage limits interpretation.

## Data and reproducibility

Three CSVs supplied with the PowerCharge case study. Charging rows describe observed energy in kWh. The substation source describes line capacity in MW. The two measures require comparable time intervals and definitions before a utilization calculation.

Install the dependencies from the repository root with `python -m pip install -r requirements.txt`. Run the notebook from this project folder. All three source files are included in `data/`.

Open `solution.ipynb` in Jupyter and run all cells.

[Original Colab notebook](https://colab.research.google.com/drive/1UqA83oCSILTPLgb3LI-2UBkJ_tHPZEyw)
