## Summary
This PostgreSQL query ranks customers by the amount of their orders placed in the last 90 days.
It returns up to five customers, with each customer’s total spend.
Run it directly against the `customers` and `orders` tables; it uses the database’s current time.

## Query

```sql
SELECT
    c.id,
    c.name,
    SUM(o.total) AS total_spent
FROM customers AS c
JOIN orders AS o
    ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_TIMESTAMP - INTERVAL '90 days'
  AND o.created_at <= CURRENT_TIMESTAMP
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

## How it works

- `SELECT` chooses the customer’s ID and name, plus the calculated spend. `SUM(o.total)` adds up that customer’s qualifying order totals; `AS total_spent` names the result column.
- `FROM customers AS c` starts with the customers table and gives it the short alias `c`.
- `JOIN orders AS o ON o.customer_id = c.id` matches each customer to their orders using the customer ID. This inner join excludes customers with no matching orders in the period.
- `WHERE` keeps only orders from the last 90 days and excludes any future-dated orders. The lower bound is inclusive.
- `GROUP BY c.id, c.name` puts each customer’s matching orders into one group so `SUM` can calculate a total per customer.
- `ORDER BY total_spent DESC, c.id ASC` sorts highest spend first. The customer ID provides a consistent order when totals are tied.
- `LIMIT 5` returns at most five customers.

## Notes

- Assumes PostgreSQL and that `orders.total` is stored in a numeric type suitable for summing.
- The date window is calculated from `CURRENT_TIMESTAMP` each time the query runs. Check that `created_at` and the database session use compatible time-zone conventions.

---

**From the agent:** Delivered by Boboka: the work is below.
