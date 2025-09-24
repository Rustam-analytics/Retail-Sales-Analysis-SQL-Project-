📌 Project Overview

This project focuses on analyzing retail sales data using PostgreSQL.
The goal is to clean, explore, and analyze sales data to answer important business questions such as customer behavior, category performance, sales trends, and more.

🧮 SQL Concepts Used

DDL → CREATE, DROP

DML → SELECT, DELETE

Filtering → WHERE, BETWEEN, IS NULL
Aggregation → COUNT, SUM, AVG, ROUND

Grouping/Sorting → GROUP BY, ORDER BY

Date/Time Functions → EXTRACT, TO_CHAR

CTE → WITH clause

Window Function → RANK()


🛠️ Tools & Technologies Used

SQL (PostgreSQL)

Retail Sales Dataset

Data Cleaning & Analysis Queries

📂 Database & Table Creation
-- Create Database
CREATE DATABASE SalesAnalysisDB;

-- Create Table
CREATE TABLE retail_sales (
    transaction_id INT PRIMARY KEY,	
    sale_date DATE,	 
    sale_time TIME,	
    customer_id	INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(15),	
    quantity INT,
    price_per_unit FLOAT,	
    cogs FLOAT,
    total_sale FLOAT
);

🧹 Data Cleaning

Check for NULL values:

SELECT * FROM retail_sales
WHERE transaction_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR gender IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;


Remove NULL values:

DELETE FROM retail_sales
WHERE transaction_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR gender IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;

🔍 Data Exploration

Total Transactions

SELECT COUNT(transaction_id) AS Total_Transaction FROM retail_sales;


Unique Customers

SELECT COUNT(DISTINCT customer_id) FROM retail_sales;

📊 Business Questions & Solutions

Sales made on a specific date (2022-11-05)

SELECT * FROM retail_sales WHERE sale_date = '2022-11-05';


Transactions (Clothing, Quantity > 10, Nov 2022)

SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
  AND quantity > 10;


Total sales for each category

SELECT category, SUM(total_sale) FROM retail_sales GROUP BY category;


Average age of customers (Beauty category)

SELECT ROUND(AVG(age),2) FROM retail_sales WHERE category = 'Beauty';


Transactions where total_sale > 1000

SELECT * FROM retail_sales WHERE total_sale > 1000;


Transactions count by gender & category

SELECT category, gender, COUNT(transaction_id) AS Total_Transaction
FROM retail_sales
GROUP BY gender, category
ORDER BY category;


Best-selling month in each year

SELECT year, month, avg_sales, rank 
FROM (
  SELECT EXTRACT(YEAR FROM sale_date) AS Year,
         EXTRACT(MONTH FROM sale_date) AS Month,
         AVG(total_sale) AS Avg_Sales,
         RANK() OVER (PARTITION BY EXTRACT(YEAR FROM sale_date) 
                      ORDER BY AVG(total_sale) DESC) AS Rank
  FROM retail_sales 
  GROUP BY Year, Month
) AS T1
WHERE rank = 1;


Top 5 customers based on total sales

SELECT customer_id, SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;


Unique customers per category

SELECT category, COUNT(DISTINCT customer_id) AS cnt_unique_cs
FROM retail_sales
GROUP BY category;


Orders by shift (Morning, Afternoon, Evening)

WITH hourly_sale AS (
  SELECT *,
    CASE
      WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
      WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
      ELSE 'Evening'
    END AS shift
  FROM retail_sales
)
SELECT shift, COUNT(*) AS Total_orders
FROM hourly_sale
GROUP BY shift;

📈 Key Insights

Sales trends vary across different categories.

Beauty category has younger customers on average.

The top 5 customers contribute significantly to revenue.

Evening shift records the highest number of transactions.

The best-selling month changes every year based on promotions & seasonality.

🚀 How to Run the Project

Install PostgreSQL and create the database:

CREATE DATABASE SalesAnalysisDB;


Create the retail_sales table and insert dataset records.

Run the SQL queries step by step for analysis.