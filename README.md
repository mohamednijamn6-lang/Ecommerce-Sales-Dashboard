# E-Commerce Sales Analysis Dashboard

## Project Overview
This project analyzes e-commerce sales data for  Store to uncover revenue drivers, state-wise performance, and customer payment preferences. The raw datasets were cleaned and merged in **Microsoft Excel** and visualized as an interactive dashboard in **Power BI**.

## Dashboard Preview
![E-Commerce Sales Dashboard](dashboard.png)

## Tools & Technologies
* **Microsoft Excel:** Data cleaning, merging datasets (`Orders.csv` and `Details.csv`) using `VLOOKUP`, and exploratory analysis with Pivot Tables.
* **Power BI Desktop:** Data visualization, KPI cards, interactive slicers, and layout formatting.

## Key Metrics & Insights
* **Total Sales:** ₹438K
* **Total Profit:** ₹37K
* **Top State by Sales:** Maharashtra, followed by Madhya Pradesh and Uttar Pradesh.
* **Top State by Profit:** Madhya Pradesh.
* **Payment Mode Breakdown:**
  * **COD:** 35.45% (₹155K)
  * **Credit Card:** 19.86% (₹87K)
  * **UPI:** 17.79% (₹78K)
  * **Debit Card:** 15.68% (₹69K)
  * **EMI:** 11.22% (₹49K)

## Project Workflow
1. **Data Preparation (Excel):** Checked for blank/duplicate entries and merged `State` details from `Orders.csv` into `Details.csv` using `Order ID` as the common key via `VLOOKUP`.
2. **Exploratory Analysis (Excel):** Built Pivot Tables to identify the highest profit-generating states and categories.
3. **Dashboard Design (Power BI):** Imported the cleaned dataset and created KPI cards, a State-wise Sales bar chart, a Payment Mode donut chart, and an interactive Category tile slicer (Clothing, Electronics, Furniture).

## Files in this Repository
* `Details.csv` / `Orders.csv` – Dataset files
* `mini 1.pbix` – Power BI dashboard file
* `dashboard.png` – Snapshot of the final dashboard
