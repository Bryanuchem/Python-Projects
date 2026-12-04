# Olist Delivery & Reviews

A marketplace operations team needs to know where late deliveries are most common and whether late orders receive worse reviews. Those signals can help prioritize fulfillment investigations.

[Analysis notebook](solution.ipynb) · [Business questions](questions.txt)

![Olist Delivery & Reviews result chart](finding.png)

The notebook opens with selected findings, then addresses all 18 original questions in order. It explains where the available data limits an answer.

## Findings

96,470 eligible deliveries; 6.8% arrived late. On-time orders averaged 4.29/5 versus 2.27/5 for late orders.

The unit is one delivered order with both dates present. A delivery is late if it arrives after the estimated **calendar date**. Multiple reviews are averaged at order level. The comparison is descriptive and covers orders with observed reviews.

## Data and reproducibility

[Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), published by Olist under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Seven source tables are bundled as gzip-compressed CSVs. For tables with unused columns, the repository includes a column subset. These adaptations are shared under the same license.

Install the dependencies from the repository root with `python -m pip install -r requirements.txt`. Run the notebook from this project folder. The required files are included in `data/`.

Open `solution.ipynb` in Jupyter and run all cells.

[Original Colab notebook](https://colab.research.google.com/drive/1pql7E3K2zQgXSiPwxDZVXkbvklvIumqh)
