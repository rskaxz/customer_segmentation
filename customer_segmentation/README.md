# Customer Segmentation & RFM Analysis Dashboard

An interactive Tableau dashboard that segments 5,000 e-commerce customers using RFM (Recency, Frequency, Monetary) analysis to identify high-value customers, spot churn risk, and guide targeted retention strategy.

**Tableau Public Link:** *https://s.id/DpsJq*

---

## Business Problem

An e-commerce business with 17,049 orders across 5,000 customers had no systematic way to answer:

- Which customers drive the most revenue, and are they being retained?
- Which customers are slipping away before they fully churn?
- Which product categories and payment behaviors matter most to the highest-value segments?

Without segmentation, retention and marketing efforts were generic — treating a first-time buyer the same as a customer who has spent 10x more and ordered 5x more often.

## Objective

Build a customer segmentation model using RFM analysis and turn it into an interactive dashboard that lets stakeholders (marketing, CRM, management) explore customer value by segment, category, payment behavior, and time — and take action on it.

## Dataset

Raw transactional e-commerce data, including order details, customer demographics, product category, payment method, device type, and post-purchase experience fields.

**Scale:** 17,049 orders, 5,000 unique customers, Total revenue 21,779,053

## Tools Used

- **Excel** — data cleaning, standardization, and RFM score calculation
- **Tableau Public** — dashboard design, calculated fields, dashboard actions, and data storytelling

## Data Preparation (Excel)

1. Cleaned raw transactional data: fixed currency scaling issues, checked for duplicates and nulls.
2. Aggregated transactions to customer level: `last_purchase_date`, `recency_days`, `frequency`, `monetary`.
3. Scored each customer 1–5 on Recency, Frequency, and Monetary using quintile breakpoints.
4. Combined scores into `fm_score` and `rfm_score_sum`, then mapped combinations to 11 business-friendly segments.
5. Used a parameterized Analysis Date so recency recalculates dynamically instead of being hardcoded.

Full formulas and the segment lookup matrix are documented in [`methodology/rfm_methodology.md`](methodology/rfm_methodology.md).

## Dashboard Overview

![Dashboard](./images/dashboard_preview.png)

- **KPI summary** — Total Spend, AOV, Total Customers, Avg Customer Value, Total Orders
- **RFM Score cards** — aggregate F/M/R score to gauge overall customer health at a glance
- **Treemap** — % of total orders by segment
- **Ternary chart** — every customer plotted by their Recency/Frequency/Monetary balance
- **% Total Spend by Segment** and **Customer Segment Distribution**
- **Payment Method** and **Product Category** breakdowns
- **Sales Trend Over Time**
- Filters: Segment, City, Date, Gender

## Key Findings

- Loyal Customers and Champions drive 54.6% of total revenue, despite representing only ~27% of the customer base.
- At Risk customers (10.64% of orders)** represent previously high-value buyers who have gone inactive — the clearest re-engagement opportunity in the dataset.
- Over 20% of customers currently sit in churn-risk segments (Hibernating, Lost, About To Sleep, Cant Lose Them).
- Electronics is a loyalty signal, not just a top category. It makes up 61.2% of spend for Cant Lose Them and 53.4% for Loyal Customers, but drops out of the #1 spot entirely for Lost and New Customers, who lean toward Home & Garden and Sports instead.
- Credit Card accounts for ~40% of transactions across every segment — payment method mix is nearly identical between high-value and churned customers, meaning payment behavior isn't a useful churn signal here, but category preference is.

## Business Recommendations

- Run reactivation campaigns for At Risk customers instead of discount-led offers, since the goal is bringing them back, not incentivizing spend they're already willing to make.
- Invest in loyalty programs and exclusive rewards for Loyal Customers and Champions, as these two segments contribute the majority of business revenue.
- Give Cant Lose Them a dedicated, higher-touch retention track — their average revenue per customer (11,981) is the highest of any segment, and the group is small enough (126 customers) to manage individually.
- Use rising Electronics share as an early signal to flag customers trending toward high-value segments, and prioritize them for loyalty nurturing.
- For Lost and New Customers**, test cross-sell/bundling into Electronics, the category most correlated with long-term customer value.

## What I Learned / Skills Demonstrated

- RFM segmentation methodology: quintile-based scoring and mapping numeric scores to business-readable segments.
- Data cleaning in Excel: fixing scaling errors, restructuring transaction-level data into customer-level aggregates.
- Tableau calculated fields & parameters: a dynamic Analysis Date parameter so recency always reflects the latest data.
- Advanced Tableau chart techniques: dual-axis donut charts, lollipop-style charts, and treemap color/contrast tuning.
- Storytelling with data: moving from raw chart output to a business narrative with clear, prioritized recommendations.

## Repository Structure

```
├── README.md
├── data/
│   ├── raw_data.csv              # original transaction-level data
│   ├── rfm_cleaned.xlsx          # cleaned transaction data used for dashboard
├── file tableau/
│   └── customer_segmentation_rfm.twbx   
└── images/
    └── dashboard_preview.png
```

## Author

Rizka Mulyani · [LinkedIn](https://www.linkedin.com/in/rizkamulyani-)