# Netflix user base analysis with Python

Spain and the United States each account for **451 records** in this sample, yet their subscription choices differ. Premium represents **47.0%** of the Spanish sample and **32.2%** of the US sample. Comparing plan shares reveals a difference that subscriber counts alone would miss.

[View the Python notebook](netflix-analysis.ipynb) · [Download the country breakdown](country-plans.csv) · [Get the dataset on Kaggle](https://www.kaggle.com/datasets/riturajsingh99/netflix-userbase)

## Business problem

A subscription team is deciding where to investigate plan upgrades. Large markets can contribute many Premium subscriptions simply because they have more accounts. Which countries stand out after accounting for sample size? How should the team compare revenue across countries and devices?

## Dataset and approach

I used the Netflix Userbase dataset from Kaggle. Its 10 fields cover user ID, subscription type, monthly revenue, join date, last payment date, country, age, gender, device and plan duration.

1. Checked for duplicate rows and missing values. The saved checks returned zero for both. A separate user ID check would establish whether each account appears only once.
2. Explored country, age, gender, device and subscription distributions with pandas, Matplotlib, Seaborn and Plotly.
3. Counted records by country and plan with pivot tables. Compared country totals with a separate gender breakdown.
4. Calculated the time between joining and the last recorded payment, then compared estimated revenue by country and device.

## Subscription mix

![Plan shares within each country, ordered by Premium share](plan-mix.png)

The chart uses the country totals from the notebook. Each bar represents 100% of that country's sample. Labels are rounded and omitted for shares below 10%.

| Plan | Records | Share of sample |
|---|---:|---:|
| Basic | 999 | 39.96% |
| Standard | 768 | 30.72% |
| Premium | 733 | 29.32% |
| **Total** | **2,500** | **100%** |

**Count and share answer different questions.** Spain had the most Premium records (212), while France had the highest Premium share (147 of 183, or 80.3%). The US and Spain had identical sample sizes, yet Spain had 67 more Premium records.

**Check unusual concentrations.** In the UK sample, 180 of 183 records were Standard. In Italy, 176 of 183 were Basic. Before attributing those patterns to customer preferences, check how the sample was constructed and which plans were available.

## Revenue and customer duration

The notebook reports an average of **10.78 rounded 30-day periods** between join date and last payment. It rounds each person's elapsed days up to the next whole 30-day period before averaging.

The field named `Life_Time_Value` multiplies that duration by monthly revenue. This estimates revenue over the observed interval under a constant monthly rate. The last payment date does not establish cancellation, and the data does not include a full payment history. The estimate therefore cannot establish actual billings, churn or future lifetime value.

## Business recommendations

- **Compare plans within markets.** Review the US and Spain by join cohort and device before testing whether a different upgrade offer increases Premium adoption. Track cancellations alongside upgrades.
- **Separate market size from revenue per account.** Pair total estimated revenue with the per-record average and observed duration. Longer observation periods can increase totals even when monthly rates are similar.
- **Validate before forecasting.** Obtain billing history, plan changes and cancellation dates before using these estimates to forecast customer value.

## Data and scope

The chart and summary CSV come from the original notebook’s saved pivot tables. They describe this sample only. The published notebook has its saved outputs cleared. Individual records are excluded.

## How to run

1. Download [Netflix Userbase from Kaggle](https://www.kaggle.com/datasets/riturajsingh99/netflix-userbase) and extract the CSV.
2. Place it at `data/Netflix Userbase.csv` inside the repository.
3. From the repository root, install the dependencies and launch Jupyter.

```bash
python -m pip install pandas matplotlib seaborn plotly jupyter
jupyter notebook netflix-analysis.ipynb
```

Run the cells in order to regenerate the tables, charts and interactive map.
