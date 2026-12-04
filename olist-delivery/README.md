# Olist Delivery & Reviews

A marketplace operations team needs to know where late deliveries are most common and whether late orders receive worse reviews. Those signals can help prioritize fulfillment investigations.

[Original notebook](solution.ipynb) · [Original questions](questions.txt)

![Average review score by delivery status](finding.png)

## From the original notebook summary

These excerpts and the chart above come from the original notebook and its saved outputs.

> - Top Revenue Categories: 'health_beauty', 'watches_gifts', 'bed_bath_table'
> - Top Order Volume Categories: 'bed_bath_table', 'health_beauty', 'sports_leisure'
> - Top States by Customers and Revenue: SP (Sao Paulo) leads significantly in both the number of customers and total revenue.
> - Average Review Score for On-Time Deliveries (4.29) is significantly higher than for Late Deliveries (2.27).
> - Distribution of Orders by Payment Type: Credit card is also the most frequent payment type, followed by Boleto.
> - Number of orders paid in installments: 53,174
> - Average number of installments for orders paid in installments: 4.71

The original report uses dollar signs for some values. The dataset’s monetary amounts are in Brazilian reais.

## Data and setup

The [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) is published under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). For the original notebook, download and unpack all nine source CSVs next to `solution.ipynb`. The smaller files in `data/` are column extracts or compressed copies from the previous runnable edition. The original notebook reads the full CSVs.
