# Sales-Analysis-
# Retail Sales Analysis (SQL Project)

## 📌 Project Overview

This project analyzes **retail sales data** using **MySQL** to extract meaningful business insights such as sales trends, customer behavior, category performance, and time-based patterns.

The project is designed as a **portfolio SQL project** suitable for GitHub, interviews, and data analyst practice.

---

## 🛠 Tools & Technologies

* **Database**: MySQL
* **Language**: SQL
* **Concepts Used**:

  * Data Cleaning
  * Aggregations
  * GROUP BY & HAVING
  * Subqueries
  * Window Functions
  * CTE (WITH clause)
  * Date & Time functions

---

## 🗂 Database & Table Structure

### Database

```sql
CREATE DATABASE Sales;
USE Sales;
```

### Table: `retail_sales`

```sql
CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(10),
    age INT,
    category VARCHAR(20),
    quantiy INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);
```

---

## 🧹 Data Cleaning

### 1. Check total records

```sql
SELECT COUNT(*) FROM sales.retail_sales;
```

### 2. Identify NULL values

```sql
SELECT * FROM sales.retail_sales
WHERE transactions_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantiy IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

### 3. Remove NULL records

```sql
SET SQL_SAFE_UPDATES = 0;
DELETE FROM sales.retail_sales
WHERE transactions_id IS NULL
   OR sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantiy IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

---

## 📊 Business Queries & Insights

### 1. Total distinct product categories

```sql
SELECT COUNT(DISTINCT category) AS total_categories
FROM sales.retail_sales;
```

### 2. Sales made on a specific date

```sql
SELECT * FROM sales.retail_sales
WHERE sale_date = '2022-11-05';
```

### 3. Clothing sales (Nov 2022, quantity ≥ 4)

```sql
SELECT category, SUM(quantiy) AS total_quantity
FROM sales.retail_sales
WHERE category = 'clothing'
  AND sale_date LIKE '2022-11%'
  AND quantiy >= 4
GROUP BY category;
```

### 4. Total sales by category

```sql
SELECT category, SUM(total_sale) AS total_sales
FROM sales.retail_sales
GROUP BY category;
```

### 5. Average age of Beauty category customers

```sql
SELECT ROUND(AVG(age), 2) AS avg_age
FROM sales.retail_sales
WHERE category = 'beauty';
```

### 6. High-value transactions (> 1000)

```sql
SELECT * FROM sales.retail_sales
WHERE total_sale > 1000;
```

### 7. Transactions by gender

```sql
SELECT gender, COUNT(transactions_id) AS total_transactions
FROM sales.retail_sales
GROUP BY gender;
```

---

## 📈 Advanced Analysis

### 8. Best-selling month (Average Sale) for each year

```sql
SELECT year, month, avg_sale
FROM (
    SELECT
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale) AS avg_sale,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM sale_date)
            ORDER BY AVG(total_sale) DESC
        ) AS rank
    FROM retail_sales
    GROUP BY 1, 2
) t
WHERE rank = 1;
```

### 9. Top 5 customers by total sales

```sql
SELECT customer_id, SUM(total_sale) AS total_sales
FROM sales.retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
```

### 10. Unique customers per category

```sql
SELECT category, COUNT(DISTINCT customer_id) AS unique_customers
FROM sales.retail_sales
GROUP BY category;
```

### 11. Orders by time shift (CTE)

```sql
WITH hourly_sale AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT shift, COUNT(*) AS total_orders
FROM hourly_sale
GROUP BY shift;
```
✅ Conclusion

This Retail Sales SQL project demonstrates the practical use of SQL for real-world data analysis. Starting from database creation and data cleaning, the project progresses through exploratory analysis, aggregations, and advanced queries using CTEs and window functions.

Through this analysis, key business insights such as top-performing categories, high-value customers, monthly sales trends, and time-based order patterns were identified. The project highlights the ability to work with structured data, handle data quality issues, and write optimized, readable SQL queries.

Overall, this project reflects strong foundational skills in MySQL, data analysis, and problem-solving, making it a solid portfolio project for Data Analyst / Business Analyst roles.
---


