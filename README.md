# RFM Customer Analytics Dashboard

Customer revenue, retention and RFM segmentation analysis for an online gift retailer.

## Disclaimer
Portfolio project. "IKEA Gifting" is an illustrative client name; the data comes from an anonymous UK online retailer (UCI Machine Learning Repository) and is not IKEA data.

## Project Overview
An online gift retailer wants to understand which customer segments bring in the most revenue, how well each segment is retained, and which customers have stopped buying. I analysed about 800,000 cleaned transactions (December 2009 to December 2011) and built a Power BI dashboard covering revenue, customers, RFM segments and churn.

## Key Findings
- **Champions** are **22%** of customers but generate about **68% of total revenue**.
- **Average customer value** ranges from about **£440** for Lost customers to about **£9,000** for Champions, roughly **20× higher**.
- **Lost** is the largest segment at **28%** of customers but contributes only **4%** of revenue.
- Overall churn is **50.86%** (no purchase in 90 days): about half the customer base has stopped buying, making retention a major business risk.
- **Q4 is the peak season**, bringing in about **one-third of yearly revenue**, roughly **1.5× a typical quarter**, consistent with a gifting-focused business.

## Dashboard Structure
| Page | What it shows |
| --- | --- |
| Overview – Revenue tab | Total revenue and revenue retention by segment; revenue by month, quarter and year |
| Overview – Customer tab | Total customers and customer retention by segment; customers by month, quarter and year |
| RFM | Segment table (customers, revenue, average R, F and M scores), segments by average customer value, churned % by month, quarter and year |

Dashboard screenshots: Attached in the [screenshots](https://github.com/nairaishwarya7215-DA/RFM-Analytics/tree/main/RFM%20Analytics/screenshots) folder.

## Tools & Tech Stack
Excel · Power Query · Python (pandas, Jupyter) · Power BI (DAX) · GitHub · RFM segmentation

**Workflow:** Excel → Power Query (data cleaning) → Python / Jupyter (RFM scores, segments and churn) → Power BI (dashboard)

## Data Source
[Online Retail II – UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Online%20Retail%20II)

## Business Requirements
Full business requirements: [BRD](https://github.com/nairaishwarya7215-DA/RFM-Analytics/blob/main/RFM%20Analytics/docs/BRD.pdf)

---
© 2026 Aishwarya. Shared for portfolio viewing only; please do not reuse without permission.
