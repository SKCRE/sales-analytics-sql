# Sales Analytics using SQL 📊

## Project Objective
Analyze revenue trends and client performance using SQL queries.

## Key SQL Concepts Used
- SELECT, WHERE
- GROUP BY
- JOIN
- CASE Statements
- Subqueries

## Sample Query

```sql
SELECT client_name, SUM(revenue) AS total_revenue
FROM sales_data
GROUP BY client_name
ORDER BY total_revenue DESC;
