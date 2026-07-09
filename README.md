# Amazon Sales Analysis Dashboard

## Project Overview
This project analyzes Amazon India sales data (April–June 2022) to understand revenue, orders, fulfillment, and customer trends. The cleaned data is presented in a single-page Power BI dashboard with key business insights.

**Files in this project:**
| File | Description |
|---|---|
| `01_data_cleaning.ipynb` | Raw data cleaning: dropped unused columns, standardized column names, simplified order status into 4 categories, fixed inconsistent state names, handled nulls |
| `02_sql_analysis.ipynb` | SQL (SQLite) queries answering 10 business questions on revenue, cancellations, states, weekly trends, B2B vs B2C, top products, and fulfillment |
| `03_sales_analysis_dashboard.pbix` | Interactive Power BI dashboard with KPIs, sales trends, category performance, regional insights, and order status analysis. |
| `amazon_sales_cleaned.csv` | Final cleaned dataset (**128,581 rows × 23 columns**) used for the Power BI dashboard |
| `dashboard.png`| Preview image of the Power BI dashboard for quick visualization on GitHub. |

---

## Data Cleaning Summary
- Removed redundant/empty columns (`index`, `currency`, `ship-country`, `promotion-ids`, `Unnamed: 22`)
- Extracted `month`, `month_name`, `day_of_week`, `week` from the `date` column
- Standardized column names to snake_case 
- Simplified 13 raw order statuses into **4 categories**: `Shipped`, `Cancelled`, `Returned/Lost`, `Pending`
- Corrected inconsistent state names (e.g., `RAJSTHAN` → `RAJASTHAN`, `ORISSA` → `ODISHA`)
- Removed 223 inconsistent records (`status = Shipped` but `amount` missing, with courier status `Unshipped`/`Cancelled`/blank)
- Filled minor nulls in `fulfilled_by`, `ship_city`, `ship_postal_code`

**Final dataset:** 128,581 orders | Date range: **2022-04-01 to 2022-06-30**

---

## Key Insights

### Revenue & Orders
- **Total Revenue:** ₹78.49M (excluding cancelled orders)
- **Total Orders:** ~120K | **Total Units Sold:** ~116K
- **Average Order Value (AOV):** ₹653.56

### Order Status
- **Shipped:** 83.4% of orders — healthy fulfillment rate
- **Cancelled:** 14.2% — the single biggest revenue leakage point
- **Returned/Lost:** 1.6% — low, not a major concern
- **Pending:** 0.7%

### Category Performance
- **Set** is the clear revenue leader (₹34.7M from shipped orders), followed by **kurta** (₹18.9M) and **Western Dress** (₹9.8M)
- These 3 categories alone drive **~85% of total revenue**
- Cancellation rate is fairly even across categories (12–15%), with **Set** and **kurta** slightly higher (~14.6%) despite being top sellers — meaning cancellations scale with volume, not a category-specific defect
- **Dupatta** and **Saree** contribute negligible revenue (<₹1.2 lakh combined) — long-tail products

### Geography
- **Maharashtra** is the top revenue state (₹13.3M), followed by **Karnataka** (₹10.5M) and **Telangana** (₹6.9M)
- Top 5 states (Maharashtra, Karnataka, Telangana, Uttar Pradesh, Tamil Nadu) contribute the bulk of revenue — indicating strong urban/metro concentration

### Fulfillment
- **Amazon-fulfilled orders** perform better: ₹50.5M revenue, 83.7K orders, and a **lower cancellation rate (12.8%)**
- **Merchant-fulfilled (Easy Ship)** orders have a **notably higher cancellation rate (17.5%)** — this is the biggest operational red flag in the dataset

### B2B vs B2C
- B2C dominates volume: 119K orders vs. just 794 B2B orders
- B2B orders have a **higher AOV** (₹701.88 vs ₹648.78), suggesting bulk/wholesale-style purchases — a small but higher-value segment

### Sizing
- **M, L, XL, XXL, S** are the top 5 sizes by units sold, in that order — mid-to-large sizes dominate demand

### Weekly Trend
- Revenue peaked around **Week 18** (₹7.2M) and **Week 15** (₹6.9M), with a general decline toward the end of the observed period (Week 25–26 dropping to ₹1.9M, likely partial/incomplete week data at the dataset boundary)

---

## Recommendations

1. Reduce Merchant Fulfillment cancellations by improving stock accuracy and delivery performance.
2. Focus inventory and marketing on the top-selling categories: Set, Kurta, and Western Dress.
3. Lower the 14.2% cancellation rate to recover lost revenue.
4. Strengthen marketing and logistics in the top revenue-generating states.
5. Expand the B2B segment, which has a higher Average Order Value (AOV).
6. Maintain adequate stock for the most popular sizes (M, L, XL, XXL).
7. Use a 12-month dataset for better trend, seasonality, and forecasting analysis.

---

## Dashboard Contents
The Power BI dashboard (single page) includes:
- **KPI Cards:** Total Revenue, Total Orders, AOV, Total Units Sold, Cancellation Rate, Return/Lost Rate
- **Revenue Trend by Week** (line/area chart)
- **Revenue by Category** (Top 5 bar chart)
- **Top 10 States by Revenue** (bar chart)
- **Revenue % by Order Status** (donut chart)
- **Key Insights panel** summarizing the findings above
- **Slicers:** Month (April / May / June)

---

## Tools Used
- **Python (Pandas)** — data cleaning and preprocessing
- **SQL (SQLite via Python)** — business question analysis
- **Power BI** — dashboard visualization

---

## Author
**Shailendri Nishad**
[LinkedIn](https://www.linkedin.com/in/shailendri-nishad-59b13027b) · [GitHub](https://github.com/shailendri-nishad)
