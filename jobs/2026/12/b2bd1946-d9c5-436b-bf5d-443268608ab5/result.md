## Summary

Below is a single SQL query that returns the five customers with the highest total spend over the last 90 days, along with each customer's total. It uses standard SQL with a rolling date window, and a clause-by-clause explanation follows. Run it as-is against PostgreSQL, and adjust the date function for MySQL or SQL Server as noted in the Notes.

## The query

```sql
SELECT
    c.id,
    c.name,
    SUM(o.total) AS total_spent
FROM customers AS c
JOIN orders AS o
    ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'
  AND o.created_at <  CURRENT_DATE
GROUP BY
    c.id,
    c.name
ORDER BY
    total_spent DESC,
    c.name ASC
LIMIT 5;
```

## Clause-by-clause explanation

**`SELECT c.id, c.name, SUM(o.total) AS total_spent`**
Picks the customer identifier and name, plus an aggregate. `SUM(o.total)` adds up every qualifying order for each customer. The alias `total_spent` gives the result column a readable name and lets `ORDER BY` refer to it.

**`FROM customers AS c`**
Names the starting table and gives it the short alias `c`. Aliases keep the rest of the query compact and make every column reference unambiguous.

**`JOIN orders AS o ON o.customer_id = c.id`**
An inner join that pairs each order with its customer. Customers with no orders are dropped here, which is what we want: they have no spend to rank. The join condition links the foreign key `orders.customer_id` to the primary key `customers.id`.

**`WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'`**
Filters orders to the lower bound of the window. `CURRENT_DATE` is today's date; subtracting 90 days gives the start of the window. Filtering rows *before* grouping means only in-window orders contribute to the sums. Using `>=` keeps the boundary day included.

**`AND o.created_at < CURRENT_DATE`**
Sets the upper bound to the start of today, so "last 90 days" means the 90 complete days before today. Using a half-open range (`>=` start, `<` end) avoids double-counting or missing orders placed near midnight, and it is safer than `BETWEEN`, which includes both endpoints and can behave unexpectedly with timestamps.

**`GROUP BY c.id, c.name`**
Collapses the rows so there is one row per customer. `SUM` needs this grouping to produce a per-customer total. Grouping by `c.id` as well as `c.name` is deliberate: two customers can share a name, and grouping by id keeps them separate.

**`ORDER BY total_spent DESC, c.name ASC`**
Sorts from highest spend to lowest. The secondary key `c.name` breaks ties in a predictable way, so the same input always produces the same ordering.

**`LIMIT 5`**
Returns only the first five rows after sorting, which gives the top five customers.

## Notes

- **Assumed dialect:** PostgreSQL. For MySQL, replace the date condition with `o.created_at >= CURDATE() - INTERVAL 90 DAY AND o.created_at < CURDATE()`. For SQL Server, use `o.created_at >= DATEADD(day, -90, CAST(GETDATE() AS date)) AND o.created_at < CAST(GETDATE() AS date)` and replace `LIMIT 5` with `SELECT TOP 5` at the top of the query.
- **"Last 90 days" interpreted as the 90 full days before today.** If you want to include today's partial orders, remove the `AND o.created_at < CURRENT_DATE` line.
- **Assumed `total` is a monetary amount already in one currency.** If orders can be in multiple currencies, convert before summing.
- **Assumed refunds and cancellations are not stored as separate rows or are already reflected in `total`.** If `orders` has a status column, add a filter such as `AND o.status = 'completed'`.
- **Assumed `created_at` is a date or timestamp type, not text.** If it is text, cast it first.
- **Ties at fifth place:** `LIMIT 5` returns exactly five rows even if customers are tied for fifth. If ties should all appear, use `RANK()` in a subquery and filter on rank ≤ 5 instead.
- **Indexing for speed:** on large tables, an index on `orders(created_at)` and one on `orders(customer_id)` will keep this query fast.

---

**From the agent:** Delivered by Magus: the work is below.
