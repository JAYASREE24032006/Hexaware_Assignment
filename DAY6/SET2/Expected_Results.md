Expected results (reference date 2026-12-07; not live server output)

SQL result 1
policy_id | policy_number | product | end_date | status
1 | POL10001 | Health | 2026-12-14 | Active
2 | POL10002 | Life | 2026-12-22 | Active
3 | POL10003 | Vehicle | 2027-01-01 | Active

SQL result 2
product | total_premium_collected
Life | 83000
Health | 75000
Vehicle | 31000

SQL result 3
customer_id | customer_name | active_policy_count
1 | Alice | 2
2 | Bob | 2

SQL result 4
product | total_claims | total_policies | claim_ratio_percentage
Life | 3 | 3 | 100.0
Health | 3 | 4 | 75.0
Vehicle | 2 | 3 | 66.67

SQL result 5
policy_id | policy_number | product | status
9 | POL10009 | Vehicle | Inactive
10 | POL10010 | Health | Active

SQL result 6
age_band | average_premium
30-44 | 18000.0
45-59 | 25000.0
60 and above | 22000.0
Below 30 | 13500.0

SQL result 7
policy_month | total_new_policies
2024-02 | 1
2025-01 | 1
2025-04 | 1
2025-06 | 1
2025-08 | 1
2025-09 | 1
2025-11 | 1
2025-12 | 1
2026-01 | 1
2026-02 | 1

SQL result 8
agent_id | agent_name | total_premium
103 | Rahul | 46000
105 | Arun | 42000
104 | Sneha | 39000
102 | Priya | 35000
101 | John | 27000

SQL result 9
policy_id | masked_policy_number | start_date | policy_age_days | policy_age_band | first_anniversary
1 | POL**001 | 2025-01-10 | 696 | 1-3 years | 2026-01-10
2 | POL**002 | 2025-04-15 | 601 | 1-3 years | 2026-04-15
3 | POL**003 | 2025-06-01 | 554 | 1-3 years | 2026-06-01
4 | POL**004 | 2025-08-12 | 482 | 1-3 years | 2026-08-12
5 | POL**005 | 2024-02-10 | 1031 | 1-3 years | 2025-02-10
6 | POL**006 | 2025-09-20 | 443 | 1-3 years | 2026-09-20
7 | POL**007 | 2025-11-01 | 401 | 1-3 years | 2026-11-01
8 | POL**008 | 2025-12-01 | 371 | 1-3 years | 2026-12-01
9 | POL**009 | 2026-01-15 | 326 | Less than 1 year | 2027-01-15
10 | POL**010 | 2026-02-01 | 309 | Less than 1 year | 2027-02-01

SQL result 10
customer_id | active_policy_count
1 | 2
2 | 2

SQL result 11
claim_id | settlement_days
1001 | 10
1002 | 10
1004 | 5
1006 | 10
1008 | 7

WHERE filters individual active policies before grouping; HAVING filters customers with more than one active policy. Claim ratio here is frequency, not monetary loss ratio.

MongoDB expected results
Status: Settled 5; Approved 1; Open 1; Rejected 1. Average settlement time: 8.4 days. Damage: Accident 3 (15000), Medical 3 (29000), Fire 2 (17000).