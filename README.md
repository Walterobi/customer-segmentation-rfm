# Customer Segmentation Using RFM + K-Means

Behavioral customer segmentation on the Global Superstore dataset (2011–2014), using Recency-Frequency-Monetary analysis and K-Means clustering to identify actionable customer groups.

## Key Finding

The top two customer segments (51% of the customer base) generate **87% of total revenue** and **90% of total profit**. The bottom segment (28% of customers) is both disengaged and nearly unprofitable, with the highest average discount rate.

![Segment Radar Profiles](outputs/figures/segmentation_radar_profiles.png)

## Project Overview

| | |
|---|---|
| **Dataset** | Global Superstore, 51,290 transactions from 1,590 customers across 147 countries. Public sample retail dataset. [Source](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset/data) |
| **Period** | January 2011 to December 2014 |
| **Method** | RFM feature engineering → K-Means clustering (k=4) → segment profiling |
| **Model selection note** | I evaluated multiple values of \(k\) using inertia and silhouette score. Although smaller \(k\) values showed stronger statistical separation, I selected \(k = 4\) because it produced more interpretable and actionable customer groups. |
| **Segments found** | High-Value Loyalists, Core Repeat Customers, Occasional Buyers, At-Risk / Lapsed |

## Segment Summary

| Segment | Customers | Avg Recency (days) | Avg Frequency | Avg Monetary | Revenue Share | Profit Margin |
|---|---|---|---|---|---|---|
| High-Value Loyalists | 288 | 6.5 | 26.6 | $14,187 | 32.3% | 11.6% |
| Core Repeat Customers | 518 | 42.6 | 25.5 | $13,444 | 55.1% | 11.6% |
| Occasional Buyers | 338 | 29.2 | 7.4 | $2,365 | 6.3% | 5.2% |
| At-Risk / Lapsed | 446 | 228.8 | 5.4 | $1,779 | 6.3% | 0.3% |

![Revenue and Profit Share](outputs/figures/segment_revenue_profit_share.png)

## Notebooks

| Notebook | Description |
|---|---|
| [1. Data Cleaning & EDA](notebooks/1_data_cleaning_and_eda.ipynb) | Load raw data, audit quality, clean, explore revenue/profitability patterns, test discount impact |
| [2. Customer Segmentation](notebooks/2_customer_segmentation.ipynb) | Build RFM features, fit K-Means, assign segment labels, visualize and compare clusters |
| [3. Business Insights](notebooks/3_business_insights.ipynb) | Synthesize findings, deliver recommendations per segment, discuss limitations |

## EDA Highlights

![EDA Dashboard](outputs/figures/eda_dashboard.png)

Key findings from the exploratory analysis:

- Revenue nearly doubled from $2.26M (2011) to $4.30M (2014).
- APAC and EU together account for over half of global revenue.
- Heavy discounting (31%+) produces negative average profit across all product categories.
- Tables is the only top sub-category with a negative profit margin (−8.5%).

## Tech Stack

- **Python 3.13**
- **pandas** and **NumPy** for data manipulation
- **scikit-learn** for K-Means clustering, PCA, scaling, and silhouette analysis
- **matplotlib** and **seaborn** for visualization
- **Jupyter Notebook** for analysis workflow

## Setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/Walterobi/customer-segmentation-rfm.git
cd customer-segmentation-rfm

python -m venv pyenv
source pyenv/bin/activate        # macOS / Linux
pyenv\Scripts\activate           # Windows

pip install -r requirements.txt
```

Then run the notebooks in order:

```
notebooks/1_data_cleaning_and_eda.ipynb
notebooks/2_customer_segmentation.ipynb
notebooks/3_business_insights.ipynb
```

Each notebook depends on outputs from the previous one.

## Project Structure

```
customer-segmentation-rfm/
├── data/
│   ├── processed/
│   │   └── superstore_cleaned.csv
│   └── raw/
│       └── Global_Superstore2.csv
├── notebooks/
│   ├── 1_data_cleaning_and_eda.ipynb
│   ├── 2_customer_segmentation.ipynb
│   └── 3_business_insights.ipynb
├── outputs/
│   ├── figures/
│   └── tables/
├── README.md
└── requirements.txt
```

## Author

**Chuka Walter Obi**
M.Sc. Big Data Analytics, Trent University · M.Sc. Applied Mathematics, California State University Long Beach

[LinkedIn](https://www.linkedin.com/in/chuka-obi-2022b7140/)
