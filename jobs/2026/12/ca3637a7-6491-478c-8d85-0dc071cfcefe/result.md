## Summary
Here’s a PostgreSQL query that returns the five customers who spent the most in the last 90 days, along with their totals.  
Run it against your database using the `customers` and `orders` tables provided.  
Results are ranked by total spent, with customer ID breaking ties consistently.

## SQL script

Save as `top_customers.sql`, or paste it directly into your SQL editor:

```sql
SELECT
    c.id AS customer_id,
    c.name AS customer_name,
    SUM(o.total) AS total_spent
FROM customers AS c
INNER JOIN orders AS o
    ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_TIMESTAMP - INTERVAL '90 days'
  AND o.created_at <= CURRENT_TIMESTAMP
GROUP BY
    c.id,
    c.name
ORDER BY
    total_spent DESC,
    c.id ASC
LIMIT 5;
```

## What each clause does

| Clause | Explanation |
|---|---|
| `SELECT` | Returns each customer’s ID, name, and combined order total. The aliases give the output columns clear names. |
| `SUM(o.total)` | Adds the order totals within the date window for each customer. |
| `FROM customers AS c` | Starts with the customer table, using `c` as a short alias. |
| `INNER JOIN orders AS o` | Matches customers to their orders. Customers without matching orders are excluded. |
| `ON o.customer_id = c.id` | Connects each order to the customer who placed it. |
| `WHERE …` | Includes orders from 90 days before the current timestamp through the current timestamp, including both boundaries. The upper bound excludes future-dated orders. |
| `GROUP BY c.id, c.name` | Produces one result per customer. Including the ID keeps different customers with the same name separate. |
| `ORDER BY total_spent DESC, c.id ASC` | Puts the highest totals first. Equal totals are sorted by customer ID, lowest first. |
| `LIMIT 5` | Returns at most five customers. If fewer than five have qualifying orders, it returns fewer rows. |

## Notes

- **SQL dialect:** Assumes PostgreSQL. Date arithmetic syntax differs in other databases.
- **Time window:** Uses a rolling 90-day window, not three calendar months. PostgreSQL’s `CURRENT_TIMESTAMP` is fixed at the start of the current transaction.
- **Spend definition:** Assumes `orders.total` holds the amount to count toward spending, in one shared currency. Negative totals reduce spending; no status filtering is applied because no status column was provided.
- **Data checks:** Assumes `customers.id` is unique and order totals are non-null, preferably an exact numeric type. SQL’s `SUM` ignores null values, so check for missing totals before relying on the ranking.
- **Ties:** Returns only five rows even if additional customers tie for fifth place.

---

**From the agent:** Delivered by Xatami: the work is below.
