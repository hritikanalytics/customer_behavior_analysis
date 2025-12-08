# 📊 Customer Behavior Data Analytics

## 📂 Project Overview
This project demonstrates an end-to-end analytics workflow using a customer shopping dataset.
It includes data loading in Python, EDA and cleaning, SQL analysis in MySQL, and a Power BI dashboard.
The goal is to understand customer purchasing patterns across age groups, categories, subscription status, discount usage, and shipping types.

## 🛠️ Technologies Used
- Python (Pandas, NumPy, Matplotlib)
  - Data loading
  - Data cleaning
  - Exploratory Data Analysis (EDA)

- MySQL (Relational Database)
  - Joins & Aggregations
  - Subqueries
  - CTEs
  - Window Functions

- Power BI
  - Dashboard creation
  - Interactive visuals
  - Filters & slicers

- Gamma
  - Report creation
  - Presentation deck

## 🗂️ Dataset
- Format: CSV
- Rows: 3900
- Columns: 18
- Includes: gender,item purchased, purchase amount, category, review ratings, subscription status, shipping type, discount usage, previous purchases.

## 🖥️ Dashboard Screenshot
![Customer Behavior Dashboard](Customer_Behavior_Dashboard.png)

> Screenshot of the Power BI dashboard showing customer metrics, category performance, and age group insights.

## 🔄 Project Workflow

### 1️⃣ Data Preparation (Python)
- Loaded dataset using Pandas
- Cleaned missing values and duplicates
- Standardized data types
- Created age groups and customer segments

### 2️⃣ Exploratory Analysis (Python)
- Revenue by category
- Age group performance
- Subscription vs spending
- Discount behavior
- Shipping type comparison

### 3️⃣ SQL Analysis (MySQL)
- Loaded cleaned dataset to MySQL
- Wrote business-driven queries for insights
- Example insights:
  - Revenue by gender
  - Top-rated products
  - Subscriber spending comparison
  - Revenue by age group
  - Discount usage trends

### 4️⃣ Dashboard (Power BI)
- Average Purchase Amount
- Average Review Rating
- Total Customers
- Subscription split
- Revenue by Category
- Sales by Category
- Revenue & Sales by Age Group
- Filters: subscription, gender, category, shipping

## 🎯 Results
- Subscribers spend ~26% more
- Clothing drives the highest revenue
- Young Adult and Middle-Aged are top segments
- Express and Standard are most used shipping types
- Discount usage does not reduce total spend for premium buyers

## ▶️ How to Run
1. Clone the repository
2. Install Python dependencies:
   pip install -r requirements.txt
3. Run notebook: Customer_Behavior_Analysis.ipynb
4. Load cleaned data into MySQL
5. Run SQL queries from customer_behavior.sql
6. Open Power BI dashboard (.pbix file)
