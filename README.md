# 🚲 Danny Bike Share: End-to-End SQL & Power BI Analytics

## 📌 Overview

This project showcases an **end-to-end data analysis workflow** built for **Danny Bike Share**. The objective is to transform raw operational flat files into a relational SQL Server database, execute structured SQL transformations (CTEs, Unions, Joins, and financial calculations), and develop an interactive Power BI executive dashboard to evaluate pricing elasticity.

---

## 📁 Dataset

* **Source:** Operational Flat Files (`bike_share_yr_0`, `bike_share_yr_1`, `cost_table`).
* **Records:** ~34,758 transactional records spanning 2021 and 2022.
* **Key Attributes:**
  * **Temporal:** Date, Season, Year (`0` = 2021, `1` = 2022), Hour, Weekday.
  * **Customer & Usage:** Rider Type (`Casual` vs. `Registered`), Total Riders.
  * **Financials:** Unit Price, Cost of Goods Sold (COGS).

---

## 🛠️ Tools & Technologies

* **Database & Querying:** Microsoft SQL Server & SQL Server Management Studio (SSMS)
* **Data Modeling & BI:** Power BI Desktop, Power Query, DAX
* **Design & Assets:** Custom UI cards, conditional formatting, and animated visual elements

---

## 🚀 Project Steps & Methodology

### 1. Database Creation & Flat File Ingestion (SQL Server)
* Created a dedicated relational database (`bike_data`) in SQL Server Management Studio.
* Imported multi-year operational datasets (`bike_share_yr_0`, `bike_share_yr_1`) and pricing/cost lookup tables (`cost_table`) via SSMS Flat File Import Wizard.

### 2. SQL Data Transformation & Feature Engineering
* **Data Consolidation:** Combined 2021 and 2022 transactional tables using `UNION` inside a Common Table Expression (`CTE`) while verifying zero duplicate records.
* **Relational Joining:** Performed a `LEFT JOIN` between the consolidated rider table and the `cost_table` on the year key.
* **Financial Calculations:** Engineered key financial metrics directly in SQL:
  * **Revenue:** `riders * price`
  * **Profit:** `(riders * price) - (riders * cost_of_goods)` 

### 3. Power BI Connection & Data Modeling
* Connected Power BI Desktop directly to the SQL Server instance using the custom SQL query.
* Cleaned and typed columns in Power Query (converting hours and rider counts to whole numbers and mapping year flags to `2021` and `2022`).
* Authored custom **DAX measures** to track **Profit Margin %** dynamically.

### 4. Interactive Dashboard Design
Built a single-page executive report following company branding guidelines.
* **KPI Cards:** Total Revenue, Total Profit, Total Riders, and Profit Margin %.
* **Hourly & Weekday Revenue Matrix:** Identifying peak revenue hours across working days (`7:00 AM – 9:00 PM`).
* **Seasonality & Time Trends:** Combo chart tracking monthly rider volume alongside average revenue and profit.
* **Demographics & Seasonal Breakdown:** Donut chart comparing `Casual` vs. `Registered` riders and horizontal bar chart detailing revenue by season.

---

## 🛠️ Workflow (Images)

### Create Database (SSMS)
 ![image alt](https://github.com/darikson-creator/bike-shop/blob/c828df48153b6708107fee83c83a6aca27b8f504/1.%20Create%20Database.png)
 
### Query Tables
 ![image alt](https://github.com/darikson-creator/bike-shop/blob/c828df48153b6708107fee83c83a6aca27b8f504/2.%20Query%20Tables.png)
 
### Power Query
 ![image alt](https://github.com/darikson-creator/bike-shop/blob/c828df48153b6708107fee83c83a6aca27b8f504/3.%20Power%20Query.png)
 
### Visualizing Metrics
 ![image alt](https://github.com/darikson-creator/bike-shop/blob/c828df48153b6708107fee83c83a6aca27b8f504/4.%20Visualizing%20Metrics.png)
 
### PBI Report
![image alt](https://github.com/darikson-creator/bike-shop/blob/c828df48153b6708107fee83c83a6aca27b8f504/5.%20Report.png)

