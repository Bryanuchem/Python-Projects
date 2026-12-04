# Ad Campaign Performance

Campaign **916** had the lowest average cost per conversion. To see where the other campaigns lost people, I followed each one from impressions to clicks, conversions and approvals.

[Notebook](solution.ipynb) · [Questions](questions.txt)

![Click-through and conversion rates by gender](finding.png)

## Findings

The biggest drop in every campaign came between seeing an ad and clicking it. People aged **45–49** clicked through at the highest rate, while those aged **30–34** had the highest conversion rate.

Across all campaigns, **32.86%** of conversions were approved. Men aged **40–44** had the highest approval rate once they converted.

## From clicks to approved conversions

The notebook compares impressions, clicks, spend, recorded conversions and approved conversions for campaigns 916, 936 and 1178. Following the funnel explains why an audience that clicks frequently can still be expensive to acquire.

Women had a higher average click-through rate, while men had a higher average conversion rate. Women aged 35–39 and men aged 40–44 were among the least expensive groups per conversion. The recommendations focus on testing creatives where impressions fail to turn into clicks and reviewing ads that spent money on clicks without recording a conversion.

The ROI calculation assigns a value of 100 to each approved conversion. Read those comparisons as a scenario based on that assumption.

## Data and setup

Download `KAG_conversion_data.csv` and place it next to `solution.ipynb`. The file records spend and conversion counts. Calculating a financial return also requires revenue per conversion. [Dataset](https://www.kaggle.com/datasets/tarunsaini9785/kag-conversion-data)

Running all cells also writes `processed_ad_campaign_data.csv` to the project folder.

### Open the notebook

To explore the saved results, open [solution.ipynb](solution.ipynb) on GitHub. To run the analysis locally, prepare the inputs above, then run these commands from this project folder.

```sh
python -m pip install -r ../requirements.txt seaborn plotly
python -m jupyter lab solution.ipynb
```

In JupyterLab, choose **Run → Run All Cells**.
