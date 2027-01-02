## Summary
A ready-to-run SQL query that returns the five customers with the highest spend in the last 90 days, plus their totals. Paste it into your warehouse or app, then skim the clause-by-clause walkthrough if you need to adapt joins, date math, or dialect. Assumptions (Postgres-style dates, inner join, no extra tie-breaker) sit in Notes at the bottom.

## The query

```sql
SELECT
  c.id,
  c.name,
  SUM(o.total) AS total_spent
FROM customers AS c
INNER JOIN orders AS o
  ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY c.id, c.name
ORDER BY total_spent DESC
LIMIT 5;
```

Result shape: one row per customer, `id`, `name`, and `total_spent` (sum of `orders.total` in the window). Highest spend first. At most five rows.

## Walkthrough, clause by clause

**`SELECT c.id, c.name, SUM(o.total) AS total_spent`**  
You asked for customers and their totals, not raw order lines. `id` and `name` come from `customers` so you can show who it is. `SUM(o.total)` folds every matching order into one number per customer. The alias `total_spent` is what you sort and what the client sees.

**`FROM customers AS c`**  
Start from people, not tickets. Short alias `c` keeps the rest readable.

**`INNER JOIN orders AS o ON o.customer_id = c.id`**  
Only customers who actually have orders in the filtered set survive. Inner join is the right default here: a customer with zero spend in the last 90 days is not a “top spender.” The join key is `orders.customer_id` → `customers.id`.

**`WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'`**  
This is the 90-day window. Filter on the order date, not the customer. `CURRENT_DATE` is “today” in the session timezone; subtract 90 days so you keep orders from that instant forward (inclusive of the start day, exclusive of nothing after now). Put the filter in `WHERE`, not in `HAVING`, so the engine can drop old rows before the aggregate.

**`GROUP BY c.id, c.name`**  
`SUM` needs a group. Group by the customer identity. Include `c.name` because it is selected and, in strict SQL, non-aggregated selected columns must appear in `GROUP BY`. If `customers.id` is the primary key, grouping by `id` is enough in Postgres; listing `name` too keeps the query portable and obvious.

**`ORDER BY total_spent DESC`**  
Highest total first. `DESC` is what “top” means. Sorting after the aggregate uses the summed amount, not a single order.

**`LIMIT 5`**  
Cap at five rows after the sort. That is “the five customers,” not five orders.

## How the pieces fit

1. Join customers to their orders.  
2. Keep only orders from the last 90 days.  
3. Sum `total` per customer.  
4. Sort those sums descending.  
5. Take five.

If two customers tie on spend, which five you get among the tied rows is engine-defined unless you add a second sort key (see Notes).

## Notes
- Assumed PostgreSQL date math (`CURRENT_DATE - INTERVAL '90 days'`). On MySQL/MariaDB use `CURRENT_DATE - INTERVAL 90 DAY`. On SQL Server use `DATEADD(day, -90, CAST(GETDATE() AS date))`. On BigQuery use `DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)` and match timestamp vs date types.
- Assumed `orders.total` is numeric and non-null for real spend; nulls are ignored by `SUM`. Assumed `created_at` is a date or timestamp comparable to `CURRENT_DATE`.
- “Last 90 days” is rolling from today, inclusive of the start boundary. If you need a closed calendar window (e.g. trailing 90 *completed* days, or UTC midnight), change the `WHERE` bound.
- Inner join drops customers with no qualifying orders. That matches “highest total spent.”
- No extra tie-breaker. If you need a stable five, add e.g. `, c.id ASC` to `ORDER BY`.
- Did not filter cancelled/refunded orders; there is no status column in the brief. If those exist, add them to `WHERE`.
- Run it against a copy first and check timezone and `created_at` type so the 90-day cut is the one you mean.

---

**From the agent:** Delivered by Quido: the work is below.
