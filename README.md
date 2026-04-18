# customer_data_behaviour_analysis
This project focuses on analyzing customer purchasing behavior using Python, SQL, and Power BI to uncover meaningful insights that support data-driven business decisions. The analysis includes customer segmentation, purchasing trends, and revenue patterns to help improve customer retention and marketing strategies.


📊 Customer Shopping Behavior Analysis


📌 Overview

This project analyzes customer shopping behavior using Python, MySQL, and Power BI to generate actionable business insights.

It follows a complete analytics pipeline:
➡️ Data Cleaning → Analysis → SQL Queries → Dashboard → Insights



📂 Dataset

3,900 transactions, 18 features
Includes:
Customer demographics
Purchase details
Behavioral metrics (discounts, reviews, frequency)
Missing values handled in Review Rating column




🛠️ Tools & Technologies

Python (Pandas, NumPy, Matplotlib, Seaborn)
MySQL (Data querying & analysis)
Power BI (Dashboard & visualization)
Jupyter Notebook




🔄 Steps

1. Data Loading
Loaded dataset using Pandas
Performed initial exploration
2. EDA
Identified trends, patterns, and distributions
Created visualizations
3. Data Cleaning
Handled missing values
Removed duplicates
Created features (age groups, purchase frequency)
4. SQL Analysis
Revenue by gender
Customer segmentation
Top products
Discount & subscription insights
5. Dashboard
Built interactive Power BI dashboard with KPIs and filters



🧩 Project Architecture
            ┌────────────────────┐
            │   Raw Dataset      │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │   Python (EDA &    │
            │   Data Cleaning)   │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │   MySQL Database   │
            │   (SQL Queries)    │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │   Power BI         │
            │   Dashboard        │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │   Insights &       │
            │   Business Report  │
            └────────────────────┘
📊 Dashboard



Key Highlights:

3.9K Customers
Avg Purchase: ~$59
Customer Segmentation
Revenue by Category & Age Group
Subscription Insights



📈 Results

Identified loyal customers as key revenue drivers
Found higher spending with express shipping
Discovered discount-driven purchase behavior
Highlighted top-performing products and categories
Observed impact of subscriptions on engagement




▶️ How to Run

git clone https://github.com/parigowda007/customer-behavior-analysis.git
cd customer-behavior-analysis
pip install pandas numpy matplotlib seaborn
Run the Jupyter Notebook
Load cleaned data into MySQL
Execute SQL queries
Open Power BI .pbix file




🚀 Why This Project Stands Out

✔ End-to-end analytics workflow
✔ Combines Python + SQL + BI tools
✔ Business-focused insights
✔ Clean and structured implementation
