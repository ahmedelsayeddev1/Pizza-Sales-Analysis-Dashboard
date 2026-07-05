# Pizza Sales Analysis Dashboard

A data analysis and visualization project for a pizza restaurant sales dataset. The project combines SQL-based KPI analysis with an interactive Tableau dashboard to summarize revenue, order behavior, product performance, sales trends, and best/worst selling pizzas across the 2015 business year.

## Dashboard Preview

### Sales Overview

![Pizza Sales Overview Dashboard](num1.png)

### Best and Worst Sellers

![Pizza Sales Best and Worst Sellers Dashboard](num2.png)

## Project Overview

This project answers practical business questions such as:

- How much revenue did the restaurant generate?
- What is the average order value?
- How many pizzas and orders were sold?
- Which hours and weeks have the highest sales activity?
- Which pizza categories and sizes generate the most revenue?
- Which pizzas are the top and bottom performers by revenue, quantity sold, and total orders?

The analysis is designed for a restaurant, sales, or operations audience that needs a quick view of performance trends and product-level opportunities.

## Key Metrics

Based on the included `pizza_sales.csv` dataset:

| Metric | Value |
| --- | ---: |
| Date range | 1/1/2015 to 12/31/2015 |
| Rows | 48,620 |
| Total orders | 21,350 |
| Total pizzas sold | 49,574 |
| Total revenue | $817,860.05 |
| Average order value | $38.31 |
| Average pizzas per order | 2.32 |

## Dashboard Highlights

- **Total Revenue:** Approximately `$817.9K` in annual sales.
- **Average Order Value:** Approximately `$38.3` per order.
- **Total Pizzas Sold:** Approximately `49.6K` pizzas.
- **Total Orders:** Approximately `21.4K` orders.
- **Peak Hours:** Order activity is strongest around lunch and evening periods, especially `12:00 PM - 1:00 PM` and `4:00 PM - 7:00 PM`.
- **Category Performance:** Classic pizzas contribute the highest share of sales, orders, and pizzas sold.
- **Size Performance:** Large pizzas generate the largest share of sales.
- **Best Sellers:** The Thai Chicken Pizza leads by revenue, while The Classic Deluxe Pizza leads by quantity sold and total orders.
- **Lowest Performers:** The Brie Carre Pizza is the lowest performer across the dashboard's bottom-seller views.

## Files in This Repository

| File | Description |
| --- | --- |
| `pizza_sales.csv` | Source dataset containing pizza order line items, pricing, dates, categories, sizes, ingredients, and pizza names. |
| `Pizza.sql` | SQL Server queries for KPIs, hourly/weekly trends, category and size sales mix, and top/bottom pizza rankings. |
| `Tableau Pizza.twbx` | Packaged Tableau workbook containing the dashboard, embedded extract, and visual assets. |
| `PIZZA SALES SQL QUERIES.docx` | Word document version of the SQL analysis queries. |
| `num1.png` | Screenshot of the main sales overview dashboard. |
| `num2.png` | Screenshot of the best/worst sellers dashboard. |

## Dataset Columns

The CSV includes the following fields:

| Column | Description |
| --- | --- |
| `pizza_id` | Unique row identifier for each pizza line item. |
| `order_id` | Order identifier used to group line items into customer orders. |
| `pizza_name_id` | Short coded pizza name and size identifier. |
| `quantity` | Number of pizzas sold in the line item. |
| `order_date` | Date the order was placed. |
| `order_time` | Time the order was placed. |
| `unit_price` | Price per pizza. |
| `total_price` | Line item total price. |
| `pizza_size` | Pizza size, such as S, M, L, XL, or XXL. |
| `pizza_category` | Pizza category, such as Classic, Chicken, Supreme, or Veggie. |
| `pizza_ingredients` | Ingredients used in the pizza. |
| `pizza_name` | Full pizza name. |

## SQL Analysis

The `Pizza.sql` file uses SQL Server syntax and includes queries for:

- Total revenue
- Average order value
- Total pizzas sold
- Total orders
- Average pizzas per order
- Hourly trend for pizzas sold
- Weekly trend for orders
- Percentage of sales by pizza category
- Percentage of sales by pizza size
- Total pizzas sold by category
- Top 5 and bottom 5 pizzas by revenue
- Top 5 and bottom 5 pizzas by quantity sold
- Top 5 and bottom 5 pizzas by total orders

Example KPI query:

```sql
SELECT SUM(total_price) AS Total_Revenue
FROM pizza_sales;
```

## How to Use

### View the Tableau Dashboard

1. Download or clone this repository.
2. Open `Tableau Pizza.twbx` in Tableau Desktop or Tableau Public.
3. Use the dashboard filters to review performance by pizza category and order date.

### Run the SQL Queries

1. Import `pizza_sales.csv` into a SQL Server database table named `pizza_sales`.
2. Confirm that date, time, numeric, and text columns are imported with suitable data types.
3. Run the queries in `Pizza.sql`.
4. Compare the SQL outputs with the Tableau dashboard KPIs and charts.

## Tools Used

- SQL Server for data analysis queries
- Tableau for dashboard creation and visualization
- CSV dataset for order-level pizza sales data

## Business Value

This project helps identify high-performing pizza categories, popular sizes, peak demand periods, and underperforming products. These insights can support menu optimization, inventory planning, staffing decisions, and sales strategy.
