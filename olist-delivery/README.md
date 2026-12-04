# Olist Delivery & Reviews

How much does delivery timing matter to Olist customers? Orders that arrived on time averaged **4.29 out of 5** in customer reviews. Late orders averaged **2.27**.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Average review score by delivery status](finding.png)

## Findings

Health and beauty, watches and gifts, and bed, bath and table brought in the most revenue. By order count, bed, bath and table came first, followed by health and beauty and then sports and leisure. São Paulo led in both customer numbers and revenue.

Credit cards were the most popular way to pay, followed by boleto. Customers paid for **53,174 orders** in installments, averaging **4.71 installments** per order.

## Sales, customers and delivery

The notebook follows an order from purchase through delivery, payment and review. It joins order items to products and sellers, then brings in customer locations, payments and ratings. This makes it possible to compare what sells with how the same orders turn out for customers.

Sales rose over the period, with a noticeable peak around November. Office furniture was among the categories with the longest delivery times and the lowest average ratings. Across orders, the correlation between delay and review score was **−0.27**. Late delivery helps explain some of the difference in ratings. The overall average was **4.09 out of 5**.

## Data and setup

Place all nine Olist CSVs next to `solution.ipynb`. The files in `data/` contain selected columns or compressed copies. Monetary values are in Brazilian reais. [Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

The public sellers CSV identifies sellers by ID. The notebook also reads a prepared `seller_name` column. To reproduce the named seller rankings, use the original enriched sellers file. For a local exploratory run with the public data, copy `seller_id` into a new `seller_name` column in your local CSV and use IDs as the chart labels.

### Open the notebook

To explore the saved results, open [solution.ipynb](solution.ipynb) on GitHub. To run the analysis locally, prepare the inputs above, then run these commands from this project folder.

```sh
python -m pip install -r ../requirements.txt seaborn
python -m jupyter lab solution.ipynb
```

In JupyterLab, choose **Run → Run All Cells**.
