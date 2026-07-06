#  Pizza Sales Analysis using SQL

##  Project Overview
This project analyzes a pizza sales dataset using **SQL** to extract meaningful business insights such as total revenue, best-selling pizzas, order trends, and category performance.

The project demonstrates the use of SQL concepts including:
- Database creation
- Table creation and data management
- Joins
- Aggregate functions
- Group By and Order By clauses
- Revenue and sales analysis
- Business intelligence queries

---

##  Dataset Files

| File Name | Description |
|-----------|-------------|
| `orders.csv` | Contains order ID, order date, and order time |
| `order_details.csv` | Contains order details including pizza IDs and quantities |
| `pizzas.csv` | Contains pizza sizes and prices |
| `pizza_types.csv` | Contains pizza names, categories, and ingredients |
| `pizza_sales_analysis.sql` | SQL script containing database creation and analysis queries |

---

##  Database Schema

### Orders Table
- `order_id`
- `order_date`
- `order_time`

### Order Details Table
- `order_details_id`
- `order_id`
- `pizza_id`
- `quantity`

### Pizzas Table
- `pizza_id`
- `pizza_type_id`
- `size`
- `price`

### Pizza Types Table
- `pizza_type_id`
- `name`
- `category`
- `ingredients`

---

##  Analysis Performed

The SQL queries answer the following business questions:

1. Total number of orders placed.
2. Total revenue generated from pizza sales.
3. Highest-priced pizza.
4. Most commonly ordered pizza size.
5. Top 5 most ordered pizza types.
6. Total quantity ordered by pizza category.
7. Distribution of orders by hour of the day.
8. Category-wise distribution of pizzas.
9. Revenue contribution by each pizza category.
10. Top-selling pizzas and revenue trends.

---

##  Technologies Used

- SQL (MySQL)
- CSV Dataset
- MySQL Workbench

---

##  How to Run the Project

1. Create a database in MySQL.
2. Import the CSV files into their respective tables.
3. Execute the `pizza_sales_analysis.sql` script.
4. Run the queries to generate insights.

---

##  Key Skills Demonstrated

- SQL Queries
- Data Analysis
- Database Design
- Joins and Aggregations
- Business Intelligence Reporting

---

##  Sample Insights

- Total revenue generated from pizza sales.
- Most popular pizza categories.
- Peak ordering hours.
- Best-selling pizza types.

---

##  Author

**Shruti Kulal**


