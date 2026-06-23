# Sales Data Analysis & Reporting for a Retail Chain

A data analytics project examining retail transaction data to understand customer spending behavior and identify patterns related to campaign response.

## Problem

A retail chain wants to understand its transaction data: how customers spend, whether spending patterns differ for customers who respond to campaigns, and what trends exist over time — to support data-driven decisions on customer targeting.

## Approach

1. **Data Collection & Setup** — Loaded transaction-level CSV data (125,000 rows) into a working dataframe; validated schema and types.
2. **Data Cleaning** — Checked for nulls, duplicates, and invalid values. Found 31 rows (0.025% of data) with missing `response` values and excluded them, since the share was negligible and imputing a binary outcome would have meant inventing data that didn't exist. Verified zero duplicate transactions.
3. **Data Preparation** — Converted `trans_date` to proper datetime; derived `year_month` for time-based aggregation; built a customer-level summary table (`total_spend`, `avg_spend`, `num_transactions`, `response_rate`) by grouping the 125,000 transactions into 6,889 unique customers.
4. **Analysis** — Explored outliers via box plots, compared transaction amount distributions across responders vs. non-responders, checked whether average spend predicts response (scatter plot + range comparison), and reviewed monthly sales trends.
5. **Reporting** — Produced a multi-tab Excel workbook (overall summary, monthly sales, responder comparison, customer details) and a presentation summarizing findings.

## Key Findings

- **Overall response rate: 9.4%** of customers responded to the tracked campaign.
- **Response is a customer-level trait, not a per-transaction outcome.** Of 6,889 customers, 6,884 show only one response value across *all* their transactions — confirmed via `df.groupby('cust_id')['response'].nunique()`. This meant customer-level response rate effectively collapses to 0 or 1 for nearly everyone, which shaped how the comparison analysis was structured.
- **Responders spend modestly more per transaction.** Median transaction amount is ₹68.8 for responders vs. ₹63.7 for non-responders — a real but not dramatic difference, with substantial overlap between the two groups.
- **Average spend alone is not a strong predictor of response.** Both responders and non-responders span a nearly identical range (~₹27–₹87), so spend level by itself doesn't cleanly separate the two groups — a useful negative finding that prevents overstating a weak signal.

## Tools Used

- **Python** (pandas, seaborn, matplotlib) — data cleaning, aggregation, and exploratory analysis
- **Excel** — final tabular reporting, built via `pandas.ExcelWriter`
- **Jupyter / Google Colab** — development environment

## Repository Contents

| File | Description |
|---|---|
| `analysis.ipynb` | Full notebook: cleaning, exploration, customer-level aggregation, and chart generation |
| `Retail_Sales_Report.xlsx` | Tabular report — overall summary, monthly sales, responder comparison, customer details |
| `Retail_Sales_Analysis.pptx` | Slide deck summarizing methodology and findings |
| `README.md` | This file |

## Data Quality Notes

- Source dataset columns: `cust_id`, `trans_date`, `tran_amount`, `response`
- 31 rows with missing `response` were dropped (0.025% of data — negligible impact on results)
- No duplicate transactions found
- `response`, while stored as 0/1, was treated as a categorical label rather than a numeric variable once its distribution was understood — this affected which chart types (box plot vs. scatter plot) were appropriate for comparison

## Possible Extensions

- Time-series view of response rate by month (does response rate change over the year?)
- Customer segmentation (e.g. RFM analysis) to find characteristics beyond spend that relate to response
- A simple classification model (logistic regression) to test whether `num_transactions`, `avg_spend`, and time-based features jointly predict response, since average spend alone did not
