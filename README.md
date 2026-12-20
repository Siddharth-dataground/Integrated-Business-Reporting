# AtliQ Hardware: Integrated Business Reporting (Power BI | MySQL | Excel)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

## 📌 Project Overview & Business Model
**AtliQ Hardware** is a rapidly expanding global consumer electronics manufacturer supplying hardware (PCs, peripherals, networking, storage, and accessories) across **APAC, NA, EU, and LATAM**. The company operates a multi-channel distribution model spanning **Retailers (70.2%)**, **Direct (17.8%)**, and **Distributors (12.0%)** through major partners such as Amazon, Flipkart, AtliQ Exclusive, and Sage.

This project delivers an end-to-end **Integrated Business Reporting** suite built with **MySQL, Excel, and Power BI** to unify cross-functional analytics for Finance, Sales, Marketing, Supply Chain, and Executive leadership.

---

## 🚨 The Problem
Despite rapid top-line revenue growth (**$10.63B Net Sales in FY 2025, +43.88% YoY**), AtliQ Hardware lacked a centralized analytics ecosystem:
* **Excel Dependency:** Stakeholders relied on fragmented, static Excel files that were slow to refresh, error-prone, and incapable of handling large transactional volumes.
* **Unseen Margin Erosion:** Due to poor visibility into promotional spend, post-invoice deductions, and operational overhead, the company suffered a **-16.1% Net Margin ($-1,715.76M Net Loss)** despite maintaining a healthy **37.8% Gross Margin** in 2025.
* **Reactive Supply Chain Planning:** Without automated tracking of forecast accuracy and inventory risk, the business faced widespread **Out-of-Stock** risks across major customers and product segments.

---

## 💡 The Solution
Prepared an automated BI solution integrating transactional databases with supplementary planning files:

### Link to dashboard: [https://app.powerbi.com/view?r=eyJrIjoiYWUwYWE1N2QtNTY0Ni00ZTFhLWI0MWUtNDUwZWM4M2RhMmNlIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9]

### 1. Data Architecture & Modeling
Integrated **2 MySQL databases** and **3 Excel fact tables** into a unified **Star/Snowflake Schema** in Power BI, supported by a custom Power Query `dim_date` table.
* **MySQL (`gdb041`):** `dim_customer`, `dim_market`, `dim_product`, `fact_forecast_monthly`, `fact_sales_monthly`
* **MySQL (`gdb056`):** `freight_cost`, `gross_price`, `manufacturing_cost`, `post_invoice_deduction`, `pre_invoice_deduction`
* **Excel (Fact Tables):** `marketshare`, `marketwise_ads_operational_expense`, `Target_2025`

### 2. Multi-View Interactive Power BI Dashboard
Designed a 5-page analytical suite with a global **Filter Panel** (Fiscal Year, Quarter, YTD/YTG, Region, Market, Customer, and **Benchmark toggle: Last Year vs. Target**):

| Dashboard View | Key Features & Business Questions Answered |
| :--- | :--- |
| **Finance View** | Dynamic **P&L Statement** (Gross Sales → Net Sales → COGS → Gross Margin → Ads/OpEx → Net Margin) with YoY/Target variance, monthly trend based on selection, and Top/Bottom performance by Market, Category, Customer, or Product. |
| **Sales View** | Region/Market profitability scatter plot (**Net Sales vs. GM%**), deduction & COGS bar chart with deduction amount and net sales donut chart, dynamic Customer/Product matrix, and **drill-through tooltip** tracking Net Sales vs. Gross Margin% over time. |
| **Marketing View** | **Gross Margin Bifurcation waterfall** (showing how `$3,469.70M` Ads & `$2,267.49M` Other OpEx drive net loss), month-wise Marketing Spend vs. LY, and **MoM Sales Growth vs. Marketing Growth vs. Growth Gap** analysis. |
| **Supply Chain View** | **Forecast Accuracy% (80.89%)**, Net Error (`-27,469.57K`), ABS Error (`51,032.26K`), trend charts, and automated **Inventory Risk profiling** (*Out of Stock* vs. *Excess Inventory*) by Customer and Segment. |
| **Executive View** | Consolidated C-suite view featuring Revenue Contribution (`RC%`) by Channel/Division, **Top 5 Customers/Products**, **Market Share by Manufacturer** ribbon chart (`AtliQ: 7.7%`), and Sub-zone performance summary. |

---

## 📈 Key Insights & Business Impact
* **Pinpointed Root Cause of Net Loss:** The P&L and Waterfall visuals revealed that **Gross Margin (37.8%)** is strong, but aggressive **Ads & Promotional Spend ($3,469.70M, +49.26% YoY)** and **Other Operational Costs ($2,267.49M, +46.08% YoY)** are outpacing Net Sales growth (`+43.88%`), driving a **-16.1% Net Margin**.
* **Elevated Forecast & Risk Visibility:** Identified a **-10.29% Net Error** across the supply chain, flagging **Out-of-Stock** risks for top accounts like **Amazon (-10.94%)** and **AtliQ Exclusive (-10.56%)**, enabling proactive inventory rebalancing despite a `+2.95%` YoY gain in Forecast Accuracy.
* **Single Source of Truth:** Replaced manual Excel reporting with an automated, self-service Power BI hub, empowering executives to track **Market Share (`7.7%` overall; `19.29%` in SE, `16.05%` in India)** and **Revenue Concentration** in real time.

---

### 3. Actionable Recommendations
* **Rebalance Marketing & Promotional Spend:** Cap market-wise ad budgets as a percentage of Net Sales—especially in high-loss markets like **India (-38.1% Net Profit %)**—and shift spend toward higher-ROI.
* **Audit Operational & Post-Invoice Costs:** Review the **+$1,703.69M (+43.85%)** post-invoice deductions and **+46.08%** operational cost surge by customer tier to renegotiate discount slabs and freight efficiencies.
* **Improve Demand Forecasting for Top Accounts:** Retrain monthly forecast models for chronic **Out Of Stock** accounts (**Amazon, AtliQ e Store, AtliQ Exclusive**) to recover lost sales and stabilize safety stock.


---

## 🛠️ Tools & Technologies
* **SQL (MySQL):** Data extraction, multi-database querying (`gdb041`, `gdb056`), validation
* **Microsoft Power BI:** Power Query (ETL), Data Modeling, Advanced DAX, Bookmarks, Field Parameters, Dynamic Tooltips
* **Microsoft Excel:** Integration of Target, Market Share, and Operational Expense datasets


---
#### Created by: Siddharth Shreekumar

