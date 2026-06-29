##Q1 Star vs Snowflake Schema
we prefer Star when:
- With star joins are fewer
- Storage is cheap and redundancy is acceptable

Prefer Snowflake when:
- Data integrity is critical (no duplicate category names)
- Dimensions are very large and normalization saves meaningful storage
- The category hierarchy is complex (e.g. category > subcategory > brand)

##Q2 Why a pre-built dim_date?
A pre-built date dimension stores date attributes (year, month, quarter,
is_weekend) once at load time, avoiding repeated EXTRACT() calculations
across every query and every row in the fact table.
It also makes complex time-based filtering trivial — conditions like
WHERE is_weekend = TRUE or WHERE quarter = 1 become simple lookups
instead of inline logic repeated across every query.

##Q3 Degenerate Dimension

Order_status is stored directly in fct_orders because it has very few 
distinct values and carries no additional attributes — creating a 
dim_status table would add complexity (an extra JOIN) with zero benefit.
A separate dim_status table would be justified only if the status had 
extra metadata (e.g. is_final_state, display_color) or if it were 
shared across multiple fact tables.

--order_status as Varchar -- 71 MB
-- After-- 73 MB

year | month | month_name | orders |  revenue   
------+-------+------------+--------+------------
 2024 |     6 | June       |    782 | 1236972.96
 2024 |     7 | July       |   4219 | 6673210.37
 2024 |     8 | August     |   4256 | 6692270.69
 2024 |     9 | September  |   4116 | 6448253.67
 2024 |    10 | October    |   4347 | 6831066.87
 2024 |    11 | November   |   4052 | 6399692.86
 2024 |    12 | December   |   4217 | 6722175.99
 2025 |     1 | January    |   4214 | 6648498.43
 2025 |     2 | February   |   3786 | 5961475.87
 2025 |     3 | March      |   4268 | 6770711.34
 2025 |     4 | April      |   4118 | 6474218.03
 2025 |     5 | May        |   4208 | 6609234.56
 2025 |     6 | June       |   4074 | 6432664.81
 2025 |     7 | July       |   4293 | 6744568.48
 2025 |     8 | August     |   4208 | 6683853.88
 2025 |     9 | September  |   4084 | 6460503.62
 2025 |    10 | October    |   4227 | 6605313.28
 2025 |    11 | November   |   4016 | 6347363.85
 2025 |    12 | December   |   4306 | 6761493.23
 2026 |     1 | January    |   4193 | 6589637.29
 2026 |     2 | February   |   3887 | 6164187.83
 2026 |     3 | March      |   4235 | 6589744.79
 2026 |     4 | April      |   4209 | 6715315.21
 2026 |     5 | May        |   4223 | 6634913.70
 2026 |     6 | June       |   3462 | 5476539.51
(25 rows)

  category   | total_units |  revenue   
-------------+-------------+------------
 Category 40 |       30155 | 3211372.52
 Category 27 |       30043 | 3188083.64
 Category 26 |       30085 | 3180253.83
 Category 37 |       30138 | 3179498.61
 Category 23 |       29992 | 3179216.63
 Category 29 |       30083 | 3176662.35
 Category 31 |       30083 | 3172629.29
 Category 5  |       30058 | 3171653.74
 Category 20 |       29935 | 3171470.40
 Category 19 |       30024 | 3170211.56
(10 rows)

 is_weekend | orders |   revenue    |    avg_line_value    
------------+--------+--------------+----------------------
 f          |  71672 | 113021551.94 | 315.3855116084384418
 t          |  28328 |  44652329.18 | 315.2522534594747247

 
The query in week3 is longer — it computes EXTRACT(YEAR), EXTRACT(MONTH) and 
joins two tables every time it runs.
The Star Schema query is shorter and clearer because all the hard work 
(splitting dates, pre-joining tables) was done once when building the 
warehouse, so analysts just read pre-computed columns like d.year and d.month.

--Results
 year | fiscal_quarter | orders |   revenue   
------+----------------+--------+-------------
 2024 |              1 |  12591 | 19813734.73
 2024 |              2 |  12616 | 19952935.72
 2024 |              4 |    782 |  1236972.96
 2025 |              1 |  12585 | 19888925.98
 2025 |              2 |  12549 | 19714170.36
 2025 |              3 |  12268 | 19380685.64
 2025 |              4 |  12400 | 19516117.40
 2026 |              3 |  12315 | 19343569.91
 2026 |              4 |  11894 | 18826768.42
```

--Q5 Results
year | month | month_name | orders |  revenue   
------+-------+------------+--------+------------
 2024 |     6 | June       |    782 | 1236972.96
 2024 |     7 | July       |   4219 | 6673210.37
 2024 |     8 | August     |   4256 | 6692270.69
 2024 |     9 | September  |   4116 | 6448253.67
 2024 |    10 | October    |   4347 | 6831066.87
 2024 |    11 | November   |   4052 | 6399692.86
 2024 |    12 | December   |   4217 | 6722175.99
 2025 |     1 | January    |   4214 | 6648498.43
 2025 |     2 | February   |   3786 | 5961475.87
 2025 |     3 | March      |   4268 | 6770711.34
 2025 |     4 | April      |   4118 | 6474218.03
 2025 |     5 | May        |   4208 | 6609234.56
 2025 |     6 | June       |   4074 | 6432664.81
 2025 |     7 | July       |   4293 | 6744568.48
 2025 |     8 | August     |   4208 | 6683853.88
 2025 |     9 | September  |   4084 | 6460503.62
 2025 |    10 | October    |   4227 | 6605313.28
 2025 |    11 | November   |   4016 | 6347363.85
 2025 |    12 | December   |   4306 | 6761493.23
 2026 |     1 | January    |   4193 | 6589637.29
 2026 |     2 | February   |   3887 | 6164187.83
 2026 |     3 | March      |   4235 | 6589744.79
 2026 |     4 | April      |   4209 | 6715315.21
 2026 |     5 | May        |   4223 | 6634913.70
 2026 |     6 | June       |   3462 | 5476539.51
(25 rows)

  category   | total_units |  revenue   
-------------+-------------+------------
 Category 40 |       30155 | 3211372.52
 Category 27 |       30043 | 3188083.64
 Category 26 |       30085 | 3180253.83
 Category 37 |       30138 | 3179498.61
 Category 23 |       29992 | 3179216.63
 Category 29 |       30083 | 3176662.35
 Category 31 |       30083 | 3172629.29
 Category 5  |       30058 | 3171653.74
 Category 20 |       29935 | 3171470.40
 Category 19 |       30024 | 3170211.56
(10 rows)

 is_weekend | orders |   revenue    |    avg_line_value    
------------+--------+--------------+----------------------
 f          |  71672 | 113021551.94 | 315.3855116084384418
 t          |  28328 |  44652329.18 | 315.2522534594747247
(2 rows)

SET
 year | fiscal_quarter | orders |   revenue   
------+----------------+--------+-------------
 2024 |              1 |  12591 | 19813734.73
 2024 |              2 |  12616 | 19952935.72
 2024 |              4 |    782 |  1236972.96
 2025 |              1 |  12585 | 19888925.98
 2025 |              2 |  12549 | 19714170.36
 2025 |              3 |  12268 | 19380685.64
 2025 |              4 |  12400 | 19516117.40
 2026 |              3 |  12315 | 19343569.91
 2026 |              4 |  11894 | 18826768.42
(9 rows)

## dbt Results

### dbt run
1 of 1 OK created sql view model dbt_dev.stg_orders [CREATE VIEW in 0.33s]
Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1

### dbt test
Done. PASS=5 WARN=0 ERROR=0 SKIP=0 TOTAL=5

## Grain of fct_orders
One row = one product line within one order.

## dbt Materialization Trade-off
A view re-runs the query every time someone opens it, which is slow on 500K rows.
A table saves the result once so reads are fast, but takes up storage space.
For a staging model that many people query often, I would switch to materialized: table.