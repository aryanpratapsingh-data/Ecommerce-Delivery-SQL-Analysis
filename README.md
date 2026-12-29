# Ecommerce-Delivery-SQL-Analysis
# E-Commerce & Delivery Operations Analysis (SQL + Python)

## Project Overview
An end-to-end operational analytics project examining **99,441 e-commerce orders** from the Brazilian Olist dataset using **SQLite (SQL)** and **Python (Pandas, Matplotlib, Seaborn)**. The analysis identifies shipping bottlenecks, regional transit disparities, seller dispatch SLA compliance, and the direct impact of delivery delays on customer satisfaction.

![Olist Delivery Insights](olist_delivery_insights.png)

## Key Findings & Business Metrics
* **Severe Satisfaction Drop on Late Orders:** On-time deliveries achieve an average review score of **4.29 / 5.0** with only **6.6%** 1-star reviews. When an order arrives past its estimated delivery date, the average score drops by **1.72 points to 2.57**, and **46.2%** of customers leave a 1-star review.
* **Regional Shipping Bottlenecks:** While major hubs like Rio de Janeiro (`RJ`, 12,350 orders) see a **13.5%** late rate (15.3 days avg), northern and northeastern states face steep last-mile delays—led by **Maranhão (`MA`) at 19.7% late** (21.6 days avg) and **Ceará (`CE`) at 15.3% late** (21.3 days avg).
* **Seller Concentration & Dispatch SLAs:** Top revenue-generating sellers are heavily concentrated in São Paulo (`SP`), with leading merchants processing over 1,100–1,700 orders and generating R$190k–R$226k+ each.

## Actionable Recommendations
1. **Dynamic Estimated Delivery Buffers:** Adjust promised delivery windows for long-haul routes into `MA`, `CE`, `BA`, and `PA` to better align customer expectations and prevent avoidable 1-star reviews.
2. **Regional Fulfillment Partnerships:** Onboard regional carrier hubs in Northeast Brazil to cut average transit times below 15 days.
3. **Seller Dispatch SLA Alerts:** Flag high-volume `SP` sellers exceeding carrier handoff deadlines (`shipping_limit_date`) to resolve warehouse bottlenecks before transit begins.

## Tools & SQL Techniques Used
* **Database & Querying:** SQLite (`sqlite3`), Joins, Aggregations, `CASE WHEN` conditional logic, Common Table Expressions (`CTEs`), and Window Functions (`RANK() OVER`).
* **Visualization & Environment:** Python, Pandas, Matplotlib, Seaborn, Google Colab.
