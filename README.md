# Kilele Market: Supply Chain and Delivery Performance Analysis

SQL analysis of two years (2023–2024) of orders from a Kenyan online
marketplace, to find where delivery delays come from and how they
relate to customer reviews.

## Business problem
Kilele Market promises a delivery date but did not track how often it
kept that promise, or who was responsible when it did not.

## Tools
PostgreSQL and DBeaver

## Data
Six tables: carriers, customers, sellers, orders, order_items, reviews.

## Method
- Created tables with primary keys, foreign keys and checks
- Excluded 23 delivered orders with missing or impossible dates
  from delivery measures, using a view
- Used joins, date arithmetic, CTEs, window functions and views

## Key findings
- 79.5% of valid deliveries arrived on time
- November and December were the weakest months
- Tembo Freight was late on 44.0% of its deliveries
- Four sellers missed ship-by dates on about 69–74% of orders
- Late orders averaged 1.26 stars lower than on-time orders

## Recommendations
1. Put Tembo Freight on a performance target
2. Set a ship-by service level for the four sellers
3. Lengthen promised dates on the five worst routes and plan for the peak

## Repository contents
- `csv_files/`: source data
- `screenshots/`: scripts run in DBeaver
- `submission_documents/`: cleaning log, operations memo and SQL exercises

