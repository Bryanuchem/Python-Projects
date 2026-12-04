# Ad Campaign Performance

A marketing team needs to decide which campaigns and audiences warrant more investigation before reallocating budget. Spend and conversion quality matter alongside click volume.

[Analysis notebook](solution.ipynb) · [Business questions](questions.txt)

![Ad Campaign Performance result chart](finding.png)

The notebook opens with selected findings, then addresses all 13 original questions in order. It explains where the available data limits an answer.

## Findings

Campaign 916 had the lowest cost per approval at 6.24 spend units across 24 approvals. 0.02% of impressions generated a recorded click overall.

Spend and conversion counts are summed before ratios are calculated. Zero denominators are undefined. The dataset has no realized revenue, and event totals do not show individual attribution paths.

## Data and reproducibility

[KAG_conversion_data](https://www.kaggle.com/datasets/tarunsaini9785/kag-conversion-data). The notebook uses the original CSV filename and campaign, spend, impression, click and conversion columns.

Install the dependencies from the repository root with `python -m pip install -r requirements.txt`. Download into `data/` before running. The notebook reads the original CSV locally.

```sh
mkdir -p data
curl -fL https://api.kaggle.com/v1/datasets/download/tarunsaini9785/kag-conversion-data -o data/conversions.zip
unzip -o data/conversions.zip -d data
```

Open `solution.ipynb` in Jupyter and run all cells.

[Original Colab notebook](https://colab.research.google.com/drive/1FMlBQFc5pjmapjs3p_VAW-7q9J7_7ko8)
