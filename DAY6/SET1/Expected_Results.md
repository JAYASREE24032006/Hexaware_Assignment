Expected results (reference date 2026-12-07; not live server output)

SQL result 1
product_id | product_name | total_revenue
101 | Laptop | 100000.0
102 | Phone | 80000.0
104 | Desk | 20000.0
106 | Watch | 16000.0
103 | Chair | 15000.0

SQL result 2
sales_month | monthly_sales
2026-01 | 136000.0
2026-02 | 65000.0
2026-03 | 57000.0

SQL result 3
customer_id | customer_name | total_orders
1 | Alice | 4

SQL result 4
city | average_basket_value
Bangalore | 23666.67
Chennai | 23166.67
Delhi | 8000.0
Mumbai | 40000.0

SQL result 5
order_id | customer_id | order_date
1006 | 2 | 2026-02-15
1009 | 4 | 2026-02-20

SQL result 6
customer_id | customer_name | city
7 | Grace | Mumbai
8 | Hari | Chennai

SQL result 7
category | category_revenue | revenue_share_percentage
Electronics | 195000.0 | 75.0
Furniture | 35000.0 | 13.0
Accessories | 28000.0 | 10.0

SQL result 8
sales_day | total_sales
2026-01-05 | 54000.0

SQL result 9
customer_id | customer_name | customer_details | formatted_amount | days_since_order | total_amount
1 | ALICE | Alice - Chennai | 54,000.00 | 336 | 54000.0
1 | ALICE | Alice - Chennai | 22,000.00 | 321 | 22000.0
1 | ALICE | Alice - Chennai | 10,000.00 | 300 | 10000.0
1 | ALICE | Alice - Chennai | 28,000.00 | 280 | 28000.0
2 | BOB | Bob - Chennai | 10,000.00 | 334 | 10000.0
2 | BOB | Bob - Chennai | 15,000.00 | 295 | 15000.0
3 | CAROL | Carol - Bangalore | 50,000.00 | 332 | 50000.0
3 | CAROL | Carol - Bangalore | 15,000.00 | 270 | 15000.0
4 | DAVID | David - Mumbai | 40,000.00 | 290 | 40000.0
5 | EVA | Eva - Bangalore | 6,000.00 | 267 | 6000.0
6 | FRANK | Frank - Delhi | 8,000.00 | 262 | 8000.0

SQL result 10
total_rows | non_null_amounts | average_amount
9 | 8 | 24125.0

COUNT(*) counts all payment rows; COUNT(amount) and AVG(amount) ignore NULL.

MongoDB expected results
Month-wise sales, top five products and average basket value: same values as SQL queries 2, 1 and 4 respectively (MongoDB top products omit product ID).