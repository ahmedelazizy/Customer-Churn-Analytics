# Customer Churn Analytics

## Project Overview

**Customer Churn Analytics** is a data analytics project designed to understand customer churn and identify the key factors that influence customer retention.

The project analyzes customer demographics, subscription details, usage behavior, payment methods, and customer service interactions to discover churn patterns and identify high-risk customer segments.

The complete workflow combines **Python, SQL Server, and Power BI** to transform raw customer data into meaningful insights and actionable business recommendations.

## Project Objectives

* Identify the main factors associated with customer churn.
* Analyze customer behavior and subscription patterns.
* Identify high-risk customer segments.
* Understand payment and usage behaviors related to churn.
* Create interactive dashboards for business analysis.
* Provide actionable insights to support customer retention strategies.

## Project Workflow

**Raw Data → Data Cleaning → Data Analysis → Visualization → Business Insights**

* **Python:** Data cleaning, preprocessing, and preparation.
* **SQL Server:** Data exploration, querying, and analytical analysis.
* **Power BI:** Interactive dashboards, KPIs, and data visualization.

## Work Plan

The project runs in five phases, each owned by one team member and ending in an output the next phase builds on.

* **Phase 1: Data cleaning and preprocessing (Python).** Owner: Ahmed Ibrahim Ahmed Mohamed. Output: the nine Olist tables cleaned and saved in `Data/Clean_Data/`, with the full cleaning and exploratory pass kept in `olist_cleaning_and_eda.ipynb`.
* **Phase 2: Data exploration (SQL Server).** Owner: Mohamed Ahmed Ragab Mohamed. Output: the cleaned tables loaded into SQL Server and profiled table by table - row counts, keys, missing values and value ranges - so every later query runs on data that is already understood.
* **Phase 3: Data analysis (SQL Server).** Owner: Ahmed Ibrahim Saeed. Output: the SQL analysis behind the project's metrics, covering repeat purchase, revenue and order value, delivery performance, review scores and product categories.
* **Phase 4: Dashboard and visualization (Power BI).** Owner: Abdelrahman Wahed EL Sayed Mohamed. Output: `Dashboard.pbix`, the interactive dashboard that carries the project's KPIs and the visuals for orders, revenue, delivery and reviews.
* **Phase 5: Documentation and business analysis.** Owner: Mahmoud Elsayed Abdelfatah Ibrahim. Output: this README and the written business analysis that turns the dashboard findings into recommendations.

## KPI

The metrics the dashboard reports and what each one tells the business. All figures come from the cleaned data in `Data/Clean_Data/`.

* **Orders: 99,441.** The size of the business being analysed, with 112,650 order items, 103,886 payment records and 99,224 reviews behind those orders.
* **Item revenue: R$13.59M.** What the catalogue earns across 32,951 products, 3,095 sellers and 74 categories.
* **Average order value: R$137.75.** The size of a typical basket. Raising it lifts revenue without needing a single new customer.
* **Repeat purchase rate: 3.1%.** Only 3.1% of customers ever place a second order, so 96.9% never return. This is how the project measures churn, as failure to repurchase, and it is the clearest finding in the data: the business runs almost entirely on first-time buyers, which makes retention the largest untapped lever.
* **Delivered orders: 96,470, median delivery 10.2 days, 8.11% late.** How much of the business actually reaches the customer and how reliable the delivery promise is, which is the part of the experience most within the company's control.
* **Mean review score: 4.09 out of 5.** Customer satisfaction with what was delivered.
* **São Paulo share: 41.98% of orders.** How concentrated demand is geographically, with one state carrying close to half of all orders.
* **Top 10 categories: 62.4% of revenue.** How concentrated revenue is by product, so a shift in demand in a few categories moves the whole business.

## Team Members

1. **Ahmed Ibrahim Ahmed Mohamed**
2. **Ahmed Ibrahim Saeed**
3. **Mahmoud Elsayed Abdelfatah Ibrahim**
4. **Mohamed Ahmed Ragab Mohamed**
5. **Abdelrahman Wahed EL Sayed Mohamed**

## Team Responsibilities

* **Ahmed Ibrahim Ahmed Mohamed:** Data Cleaning & Preprocessing using Python
* **Ahmed Ibrahim Saeed:** Data Analysis using SQL Server
* **Mahmoud Elsayed Abdelfatah Ibrahim:** Project Documentation & Business Analysis
* **Mohamed Ahmed Ragab Mohamed:** SQL Analysis & Data Exploration
* **Abdelrahman Wahed EL Sayed Mohamed:** Power BI Dashboard & Data Visualization

## Instructor

**Mohamed Assem**

## Tools & Technologies

* Python
* Pandas
* NumPy
* SQL Server
* Power BI
* Data Visualization
* Exploratory Data Analysis

## Google Drive

[Access Project Files](https://drive.google.com/drive/folders/1ph8GZqyeHeQ6yoyNFnNMGXt2ZJMhRyFY?usp=sharing)

## Key Outcome

The project aims to transform customer data into clear business insights that help companies understand **why customers churn, which customers are most at risk, and how retention strategies can be improved through data-driven decision-making.**
