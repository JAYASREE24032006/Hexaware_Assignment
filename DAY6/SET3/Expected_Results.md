Expected results (reference date 2026-12-07; not live server output)

SQL result 1
plan_name | total_call_minutes
Premium | 215.0
Unlimited | 155.0
Standard | 98.0
Basic | 57.0

SQL result 2
subscriber_id | subscriber_name | plan_name | data_limit_mb | usage_month | total_data_used_mb
103 | Carol | Premium | 10240 | 2026-10 | 12000
107 | Grace | Premium | 10240 | 2026-10 | 11000
111 | Kiran | Premium | 10240 | 2026-11 | 11000

SQL result 3
revenue_month | monthly_revenue
2026-10 | 4095.0
2026-11 | 1298.0

SQL result 4
invoice_id | invoice_number | subscriber_id | amount | due_date | overdue_days
1 | INV20261001 | 101 | 299 | 2026-10-20 | 48
10 | INV20261010 | 110 | 299 | 2026-10-20 | 48
4 | INV20261004 | 104 | 499 | 2026-11-10 | 27
6 | INV20261006 | 106 | 299 | 2026-11-15 | 22
8 | INV20261008 | 108 | 499 | 2026-11-20 | 17

SQL result 5
subscriber_id | subscriber_name | circle
112 | Latha | Chennai

SQL result 6
circle | arpu
Delhi | 999.0
Mumbai | 399.0
Hyderabad | 399.0
Bangalore | 399.0
Chennai | 249.0

SQL result 7
plan_name | total_subscribers
Standard | 4
Basic | 3
Premium | 3
Unlimited | 2

SQL result 8
subscriber_id | subscriber_name | total_data_used_mb
105 | Eva | 27000.0
103 | Carol | 21000.0
109 | Isha | 20000.0
107 | Grace | 11000.0
111 | Kiran | 11000.0
102 | Bob | 3500.0
104 | David | 2200.0
108 | Hari | 1800.0
101 | Alice | 800.0
110 | Jack | 600.0

SQL result 9
invoice_id | formatted_invoice_number | invoice_date | due_date | days_until_due | due_date_status
1 | INV-202610-01 | 2026-10-01 | 2026-10-20 | -48 | Overdue
2 | INV-202610-02 | 2026-10-02 | 2026-10-25 | -43 | Paid
3 | INV-202610-03 | 2026-10-03 | 2026-10-28 | -40 | Paid
4 | INV-202610-04 | 2026-10-04 | 2026-11-10 | -27 | Overdue
5 | INV-202610-05 | 2026-10-05 | 2026-10-30 | -38 | Paid
6 | INV-202610-06 | 2026-10-06 | 2026-11-15 | -22 | Overdue
7 | INV-202610-07 | 2026-10-07 | 2026-10-20 | -48 | Paid
8 | INV-202610-08 | 2026-10-08 | 2026-11-20 | -17 | Overdue
9 | INV-202610-09 | 2026-10-09 | 2026-10-25 | -43 | Paid
10 | INV-202610-10 | 2026-10-10 | 2026-10-20 | -48 | Overdue
11 | INV-202611-11 | 2026-11-01 | 2026-11-25 | -12 | Paid
12 | INV-202611-12 | 2026-11-02 | 2026-11-30 | -7 | Paid

SQL result 10
subscriber_id | subscriber_name | usage_rows | total_data | average_data
101 | Alice | 2 | 800 | 400.0
102 | Bob | 2 | 3500 | 1750.0
103 | Carol | 3 | 21000 | 7000.0
104 | David | 2 | 2200 | 1100.0
105 | Eva | 2 | 27000 | 13500.0
106 | Frank | 1 | 400 | 400.0
107 | Grace | 2 | 11000 | 5500.0
108 | Hari | 1 | 1800 | 1800.0
109 | Isha | 1 | 20000 | 20000.0
110 | Jack | 1 | 600 | 600.0
111 | Kiran | 2 | 11000 | 5500.0
112 | Latha | 0 | NULL | NULL

SUM and AVG ignore NULL; for Latha, no matching usage rows means both return NULL. Monthly limit is evaluated separately for each month.

MongoDB expected results
Hourly usage (UTC): 2026-10-01 09:00:00: 500 MB; 2026-10-01 10:00:00: 300 MB; 2026-10-02 11:00:00: 2000 MB; 2026-10-03 12:00:00: 1500 MB; 2026-10-04 13:00:00: 8000 MB; 2026-10-05 14:00:00: 4000 MB; 2026-10-06 15:00:00: 1000 MB; 2026-10-07 16:00:00: 1200 MB; 2026-10-08 17:00:00: 15000 MB; 2026-10-09 18:00:00: 12000 MB; 2026-10-10 09:00:00: 400 MB; 2026-10-11 10:00:00: 6000 MB; 2026-10-12 11:00:00: 5000 MB; 2026-10-13 12:00:00: 1800 MB; 2026-10-14 13:00:00: 20000 MB; 2026-10-15 14:00:00: 600 MB; 2026-11-01 09:00:00: 7000 MB; 2026-11-01 10:00:00: 4000 MB; 2026-11-03 12:00:00: 9000 MB. Average session: 27.63 minutes (19 sessions). Busiest tower: TOWER_A, 7 events, 15000 MB.