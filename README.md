<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" alt="Customer Segmentation: RFM scoring, K-Means and cohort analysis for online retail" width="100%"></picture>

# Customer Segmentation with RFM, K-Means and Cohort Analysis

Which customers matter most to an online shop, and which ones are slipping away? This team project answers that with one year of real transactions from a UK gift retailer.

## Key findings

- **A small group carries the business.** Champions are 30% of UK customers and bring in 70% of UK revenue.
- **Nearly one in five customers is lost.** The Lost segment holds 716 people who typically bought once, about eight months before the data ends.
- **163 good customers are worth winning back.** They typically spent about £850 each but have not ordered for around 200 days.
- **The December 2010 cohort returns most.** Usually 32% to 40% of them order in a given month. The data starts that month, so this group probably includes customers who were already regulars.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/revenue-dark.svg"><img src="assets/revenue-light.svg" alt="Share of customers and revenue by segment. Champions: 30.1% of customers, 70.4% of revenue" width="100%"></picture>

## How it works

1. **Clean the data.** Remove duplicates, cancelled orders and rows without a customer ID: 541,909 rows become 392,692.
2. **Focus on the UK.** It has 90% of customers and 82% of revenue.
3. **Score each customer.** Recency, frequency and monetary value each get a score from 1 to 4, based on quartiles.
4. **Name the segments.** The scores map to nine groups, from Champions to Lost.
5. **Check with K-Means.** Cluster the log-transformed values and compare with the segments.
6. **Track retention.** Group customers by first purchase month and follow who returns.

## K-Means clusters

| Cluster | Customers | Days since last order | Orders | Total spend | Share of revenue |
|:--|--:|--:|--:|--:|--:|
| **Best customers** | 863 | 8 | 7 | £2,718 | 68% |
| **Regular customers** | 1,636 | 44 | 3 | £811 | 26% |
| **Inactive customers** | 1,421 | 172 | 1 | £238 | 6% |

Days, orders and spend are medians. The silhouette score is 0.30, so the clusters overlap: treat them as a guide, not strict borders.

## Retention by cohort

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/retention-dark.svg"><img src="assets/retention-light.svg" alt="Monthly cohort retention heatmap" width="100%"></picture>

The last value in each row is low because the data stops on 9 December 2011, partway through the month.

## Files

| File | What it is |
|:--|:--|
| `Customer_Segmentation_Project.ipynb` | Full analysis with code and charts |
| `Online Retail.xlsx` | Raw transactions |
| `df_rfm.csv` | Recency, frequency and monetary value per customer |

## Data and tools

**Data:** [Online Retail](https://archive.ics.uci.edu/ml/datasets/Online+Retail), UCI Machine Learning Repository, December 2010 to December 2011

**Tools:** Python, pandas, scikit-learn, Yellowbrick, Matplotlib, Seaborn, Plotly
