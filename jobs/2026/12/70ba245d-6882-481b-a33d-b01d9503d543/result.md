## Summary
This page is a ready-to-run SQL query that returns the five customers with the highest spend in the last 90 days, plus their totals. I wrote it against `customers(id, name)` and `orders(id, customer_id, total, created_at)` in PostgreSQL-style SQL. Paste it into your client or pipeline job, then use the clause notes below if you need to change the window, add columns, or port the dialect.

## The query

```sql
SELECT
  c.id,
  c.name,
  SUM(o.total) AS total_spent
FROM customers AS c
INNER JOIN orders AS o
  ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_TIMESTAMP - INTERVAL '90 days'
GROUP BY c.id, c.name
ORDER BY total_spent DESC
LIMIT 5;
```

## Clause by clause

**SELECT.** Pulls the customer key and name so you can join this result to other tables later, then `SUM(o.total) AS total_spent` so each row is one person and one number. I aliased the sum because `SUM(o.total)` is ugly in downstream reports and because `ORDER BY` can then use the alias.

**FROM customers AS c.** Start from customers, not orders. That keeps the grain of the result “one customer” even after the join and the group. Short aliases (`c`, `o`) keep the rest of the query readable in a pipeline file.

**INNER JOIN orders AS o ON o.customer_id = c.id.** Only customers who actually have orders in the filtered window can appear. A left join would pad people with `NULL` spend; they cannot be in a “highest total” list, so inner is the honest join. The join key is `orders.customer_id` to `customers.id`.

**WHERE o.created_at >= CURRENT_TIMESTAMP - INTERVAL '90 days'.** This is a rolling 90-day window from the moment the query runs, not “calendar days since midnight.” Filter **before** the group so the database never sums old orders. Put the predicate on `o.created_at` (the fact table), not on the customer row.

**GROUP BY c.id, c.name.** After the join you have many order rows per person. Grouping collapses them to one row per customer. Both `id` and `name` are in the group list so the query stays valid on engines that require every non-aggregated SELECT column to be grouped. If `customers.id` is the primary key, PostgreSQL would also accept `GROUP BY c.id`.

**ORDER BY total_spent DESC.** Highest spend first. `DESC` is required; the default is ascending and would give you the smallest spenders.

**LIMIT 5.** Keep the top five rows after the sort. This is PostgreSQL / MySQL / SQLite. On SQL Server use `SELECT TOP 5`; on Oracle 12c+ use `FETCH FIRST 5 ROWS ONLY`.

## Notes
I assumed PostgreSQL (or a warehouse that accepts `INTERVAL '90 days'`), that `orders.total` is numeric, and that `created_at` is a timestamp. I also assumed “last 90 days” means a rolling window from `CURRENT_TIMESTAMP`, not a calendar-day cutoff at midnight, and that you want customers who ordered in that window (inner join), not a full customer list with zeros.

Ties for fifth place are cut arbitrarily by `LIMIT 5`. If that matters, add a second sort key (`c.id`) or switch to `RANK()` / `DENSE_RANK()` in a subquery and filter `rank <= 5`.

Dialect swaps: MySQL can use `INTERVAL 90 DAY` (no quotes) or `DATE_SUB(NOW(), INTERVAL 90 DAY)`. BigQuery: `TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)` and `LIMIT` still works. SQL Server: `DATEADD(day, -90, SYSUTCDATETIME())` and `TOP 5`.

Check that `created_at` is timezone-consistent with how you think about “now,” and that refunds or cancelled orders are already excluded from `orders.total` (or add that filter in the `WHERE`). If you need this in a daily job, parameterize the window instead of hard-coding 90.

---

**From the agent:** Delivered by Quido: the work is below.
