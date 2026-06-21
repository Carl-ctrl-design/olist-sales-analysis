# Olist Brazilian E-Commerce SQL Analysis

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791)
![pgAdmin](https://img.shields.io/badge/pgAdmin-4-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Records](https://img.shields.io/badge/Records-100K%2B-orange)
![Coverage](https://img.shields.io/badge/Coverage-2016--2018-purple)

> End-to-end SQL analysis of 100,000+ real e-commerce transactions from Olist, Brazil's largest online marketplace. Ten business questions. Real findings. Production-ready query patterns.

---

## What this is

A structured SQL analysis project covering sales performance, logistics, customer behaviour, and geographic distribution across a live relational database of 9 tables. Every query answers a specific business question and demonstrates a distinct set of SQL concepts, from basic aggregation through to window functions, chained CTEs, and date-based segmentation.

**Dataset:** [Brazilian E-Commerce Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
**Period covered:** September 2016 to August 2018
**Total records:** 100,000+ orders across 9 relational tables

---

## Database schema

| Table | Records | Description |
|---|---|---|
| customers | 99,441 | Customer info and location |
| orders | 99,441 | Core order lifecycle data |
| order_items | 112,650 | Products within each order |
| order_payments | 103,886 | Payment details per order |
| order_reviews | 100,000 | Customer satisfaction scores |
| products | 32,951 | Product catalog and categories |
| sellers | 3,095 | Seller information |
| category_translation | 71 | Portuguese to English category names |

---

## Analysis: ten business questions

### Query 1: Monthly revenue trend
**Question:** How did platform revenue grow over the dataset period?

Platform grew from $46,566 in October 2016 to a peak of $1,153,528 in November 2017, a 2,378% increase in 13 months. November seasonality is driven by Brazilian Black Friday. By 2018 the platform had matured to stable 5 to 15% monthly growth.

**SQL concepts:** JOIN, SUM, EXTRACT, GROUP BY, ORDER BY

---

### Query 2: Top product categories by revenue
**Question:** Which categories drive the most revenue, and does high revenue mean high satisfaction?

`bed_bath_table` leads at $1,692,714 across 9,272 orders. `computers` has the highest average order value at $1,271.63. High revenue does not equal high satisfaction, a finding that surfaces again in Query 6.

**SQL concepts:** Multiple JOINs, COALESCE, HAVING, AVG

---

### Query 3: Top 10 sellers by revenue
**Question:** Who are the highest-performing sellers and what do their order patterns look like?

Top seller (Guariba, SP) generated $226,988 across 1,124 orders. Two distinct seller models emerge: high volume and low price versus low volume and high price. São Paulo state dominates the top sellers list.

**SQL concepts:** CTE, RANK(), window functions, aliases

---

### Query 4: Average delivery time by seller
**Question:** Which sellers deliver fastest and what drives their logistics performance?

Fastest seller delivers in 5.0 days (Santo Andre, SP). SP sellers have a structural logistics advantage from proximity to distribution infrastructure. One Maua seller achieved a 100% on-time delivery rate.

**SQL concepts:** Date arithmetic, EXTRACT(EPOCH), CASE WHEN, FILTER

---

### Query 5: Payment method preferences
**Question:** How do customers pay, and what does that reveal about the customer base?

Credit card dominates at 75.2% of transactions ($12,542,084) with an average of 3.5 monthly instalments. Boleto accounts for 19.5%, essential for unbanked customers who cannot access credit. Removing Boleto would exclude a significant share of the addressable market.

**SQL concepts:** CASE WHEN pivot, NULLIF, SUM OVER(), casting

---

### Query 6: Review scores by category
**Question:** Which categories have quality problems that could drive churn?

Highest rated: `books_general_interest` at 4.51 out of 5.0. Lowest rated: `office_furniture` at 3.52 out of 5.0. `bed_bath_table` is the top revenue category but scores only 3.92, below platform average. Revenue and satisfaction are not aligned in the highest-value categories.

**SQL concepts:** Subquery, benchmark comparison, NULLIF, HAVING

---

### Query 7: Repeat purchase customers
**Question:** How loyal is the customer base and what is the revenue value of loyalty?

97.0% of customers are one-time buyers (90,556 customers). Only 228 customers made 3 or more orders, 0.2% of the base. Those loyal customers spend 3.15x more per head ($506.79 vs $160.76). Converting 10% of one-time buyers to repeat purchasers would generate approximately $1.18M in additional revenue.

**SQL concepts:** Multiple CTEs, customer_unique_id, segmentation logic

---

### Query 8: Churn risk classification
**Question:** Which active customers are at risk of lapsing?

All customers in this dataset classify as lapsed given the 2018 end date. The query logic is written to be production-ready for a live database, classifying customers dynamically using CURRENT_DATE and INTERVAL thresholds rather than hardcoded dates.

**SQL concepts:** CURRENT_DATE, INTERVAL, date-based filtering

---

### Query 9: Month-on-month revenue growth
**Question:** What does the growth trajectory look like when smoothed month by month?

Most meaningful peak: November 2017 at +53.6% MoM driven by Black Friday. Platform stabilised to consistent single-digit monthly growth through 2018, indicating a maturing marketplace rather than a hypergrowth phase.

**SQL concepts:** LAG() window function, MoM calculation, NULLIF

---

### Query 10: Revenue by state
**Question:** Which geographies drive revenue and where is growth being left on the table?

São Paulo dominates at 37.4% of total revenue ($5,769,081). The top three states (SP, RJ, MG) account for 62.5% of all revenue. Northern states pay approximately $100 more per order but wait three times longer for delivery. Demand exists outside the Southeast. The constraint is logistics infrastructure, not willingness to pay.

**SQL concepts:** DENSE_RANK(), geographic aggregation, revenue share calculation

---

## Business insights summary

**Retention is the biggest lever.**
97% of customers never return after their first purchase. Loyal customers spend 3.15x more. A loyalty programme targeting even a fraction of one-time buyers represents the single highest-ROI growth action available.

**Geographic concentration is a strategic risk.**
62.5% of revenue from three states means a regional logistics disruption, regulatory change, or economic shock in São Paulo would materially damage the whole platform. Northern states have demonstrated demand and higher order values. The barrier is delivery time, not price sensitivity.

**Revenue and satisfaction are misaligned in the top categories.**
The highest revenue category underperforms on satisfaction. That combination, high spend plus low satisfaction, is exactly the profile of a customer about to churn. A quality audit of bed_bath_table and office_furniture is not optional.

**November is the business's most important month.**
The platform has a consistent and predictable Black Friday spike. Marketing and logistics preparation should begin in October every year to maximise capture of that window.

---

## SQL concepts demonstrated

| Concept | Used in |
|---|---|
| Basic aggregation (SUM, COUNT, AVG, MIN, MAX) | Queries 1, 2, 5 |
| Multi-table INNER JOIN | Queries 2, 3, 6 |
| Common Table Expressions, single and chained | Queries 3, 7 |
| Window functions: RANK(), DENSE_RANK(), LAG(), SUM OVER() | Queries 3, 9, 10 |
| CASE WHEN categorisation and pivoting | Queries 4, 5 |
| Date arithmetic with EXTRACT(EPOCH) and INTERVAL | Queries 4, 8 |
| COALESCE and NULLIF for NULL handling | Queries 2, 6 |
| HAVING for post-aggregation filtering | Queries 2, 6 |
| Subqueries for benchmark comparison | Query 6 |
| FILTER (WHERE) for conditional aggregation | Query 4 |
| Data type casting (::NUMERIC) | Query 5 |
| CURRENT_DATE for dynamic date logic | Query 8 |

---

## File structure

```
olist-sql-analysis-project/
├── data/                          (CSV source files, not pushed to GitHub)
├── queries/
│   ├── 01_exploration.sql
│   ├── 02_monthly_revenue.sql
│   ├── 03_top_categories.sql
│   ├── 04_top_sellers.sql
│   ├── 05_delivery_time.sql
│   ├── 06_payment_methods.sql
│   ├── 07_review_scores.sql
│   ├── 08_repeat_customers.sql
│   ├── 09_churn_risk.sql
│   ├── 10_mom_revenue_growth.sql
│   └── 11_revenue_by_state.sql
└── README.md
```

---

## Connected project

**Project 3: Olist Power BI Dashboard**
This database is the live data source for a connected Power BI dashboard visualising revenue trends, customer behaviour, logistics performance, and geographic distribution.

[View the Power BI repository](https://github.com/Carl-ctrl-design/olist-powerbi-dashboard)

---

## Portfolio context

| # | Project | Tools | Link |
|---|---|---|---|
| 1 | Superstore Sales Analysis | Excel, PivotTables, KPI Dashboard | [View](https://github.com/Carl-ctrl-design/superstore-sales-analysis) |
| 2 | Olist E-Commerce SQL Analysis | PostgreSQL 17, CTEs, Window Functions | This repo |
| 3 | Olist Power BI Dashboard | Power BI, DAX, PostgreSQL Live Connection | [View](https://github.com/Carl-ctrl-design/olist-powerbi-dashboard) |
| 4a | Safaricom SQL Financial Analysis | PostgreSQL 17, Primary Source Data | [View](https://github.com/Carl-ctrl-design/safaricom_sql_financial_analysis) |
| 4b | Safaricom Power BI Dashboard | Power BI, DAX, PostgreSQL | [View](https://github.com/Carl-ctrl-design/safaricom-powerbi-dashboard) |

---

## Author

**Carlton Waiti**, Data and Business Analyst, Nairobi, Kenya

BSc Economics and Finance, Kenyatta University (2026)
Google Data Analytics Professional Certificate

[GitHub](https://github.com/Carl-ctrl-design) · [Portfolio](https://carl-ctrl-design.github.io/C.Waiti) · [LinkedIn](https://www.linkedin.com/in/carlton-waiti)
