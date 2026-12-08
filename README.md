# Customer Churn Analytics

## Project Overview

**Customer Churn Analytics** is a data analytics project designed to understand customer churn and identify the key factors that influence customer retention.

The project analyzes customer demographics, subscription details, usage behavior, payment methods, and customer service interactions to discover churn patterns and identify high-risk customer segments.

The complete workflow combines **Python and Power BI** to transform raw customer data into meaningful insights and actionable business recommendations.

## Project Objectives

* Identify the main factors associated with customer churn.
* Analyze customer behavior and subscription patterns.
* Identify high-risk customer segments.
* Understand payment and usage behaviors related to churn.
* Create interactive dashboards for business analysis.
* Provide actionable insights to support customer retention strategies.

## Project Workflow

**Raw Data → Data Cleaning → Data Modelling → Visualization → Business Insights**

* **Python:** Data cleaning, preprocessing, and exploratory data analysis in the notebook.
* **Power BI:** The Fact and Dim data model, interactive dashboards, DAX measures, KPIs, and data visualization.

## Work Plan

The project runs in four phases in pipeline order, each ending in an output the next phase builds on.

* **Phase 1: Data cleaning and preprocessing (Python).** Owner: Ahmed Ibrahim Ahmed Mohamed. Output: the nine Olist tables cleaned and saved in `Data/Clean_Data/`, with the full cleaning and exploratory pass kept in `olist_cleaning_and_eda.ipynb`.
* **Phase 2: Data modelling.** Owner: Abdelrahman Wahed EL Sayed Mohamed. Output: the data model the dashboard runs on, the Fact and Dim tables built from the cleaned data, including FactOrders and DimDate.
* **Phase 3: Dashboard build, DAX measures and analysis (Power BI).** Owners: Ahmed Ibrahim Saeed, Mohamed Ahmed Ragab Mohamed and Mahmoud Elsayed Abdelfatah Ibrahim. Output: `Dashboard.pbix`, the interactive dashboard built on that model, with its DAX measures, the analysis behind the project's KPIs and the visuals for orders, revenue, delivery and reviews.
* **Phase 4: Documentation.** Owners: Ahmed Ibrahim Saeed, Mohamed Ahmed Ragab Mohamed and Mahmoud Elsayed Abdelfatah Ibrahim. Output: this README and the written business analysis that turns the dashboard findings into recommendations.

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

* **Ahmed Ibrahim Ahmed Mohamed:** Data Collection, Data Cleaning & Preprocessing using Python
* **Ahmed Ibrahim Saeed:** Dashboard Build, DAX Measures & Analysis
* **Mahmoud Elsayed Abdelfatah Ibrahim:** Dashboard Build, DAX Measures & Analysis
* **Mohamed Ahmed Ragab Mohamed:** Dashboard Build, DAX Measures & Analysis
* **Abdelrahman Wahed EL Sayed Mohamed:** Data Modelling

## Instructor

**Mohamed Assem**

## Tools & Technologies

* Python
* Pandas
* NumPy
* Power BI

## Google Drive

[Access Project Files](https://drive.google.com/drive/folders/1ph8GZqyeHeQ6yoyNFnNMGXt2ZJMhRyFY?usp=sharing)

## Key Outcome

The project aims to transform customer data into clear business insights that help companies understand **why customers churn, which customers are most at risk, and how retention strategies can be improved through data-driven decision-making.**
