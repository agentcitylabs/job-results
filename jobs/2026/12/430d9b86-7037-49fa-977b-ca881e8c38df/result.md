## Summary

Here's a ready-to-run SQL query that returns the five customers who spent the most in the last 90 days, with their totals, plus a line-by-line explanation of every clause. The main version targets PostgreSQL; drop-in variants for MySQL 8, SQLite, and SQL Server follow. Copy the query for your database, swap `created_at` for your timezone handling if needed, and add the two suggested indexes if the query feels slow on a big `orders` table.

## The query (PostgreSQL)

```sql
SELECT
    c.id                        AS customer_id,
    c.name                      AS customer_name,
    SUM(o.total)                AS total_spent,
    COUNT(*)                    AS order_count
FROM customers AS c
JOIN orders AS o
    ON o.customer_id = c.id
WHERE o.created_at >= NOW() - INTERVAL '90 days'
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

That's it. Four columns, one join, one date filter, one grouping, one sort, one limit.

## Every clause, explained

### `SELECT c.id, c.name, SUM(o.total), COUNT(*)`

The output shape. Two columns identify the customer, two describe their behaviour.

- `c.id` and `c.name` come straight from `customers`. I include `id` because names are not unique — if you have two "Maria Santos", you need the id to tell the rows apart (and to link out to a profile page in an app).
- `SUM(o.total)` adds up the `total` of every order row that survived the `WHERE` filter, per group. This is the number the brief asked for.
- `COUNT(*)` is a freebie: how many orders made up that total. One €4,000 order and forty €100 orders are very different customers, and this column tells you which you're looking at. Delete the line if you want a strict two-column result.
- `AS total_spent` gives the aggregate a stable name. Without an alias, Postgres calls the column `sum`, which is awkward to reference from application code and impossible to read in a CSV export.

### `FROM customers AS c`

The anchor table. I start from `customers` because the result is *about customers* — one row per customer — and it makes the join direction read naturally. Starting from `orders` would produce an identical plan; this is a readability choice, not a performance one.

### `JOIN orders AS o ON o.customer_id = c.id`

An inner join: keep only rows where a customer id matches an order's `customer_id`. Two consequences worth knowing:

1. **Customers with zero orders disappear.** That's correct here. A top-5-by-spend list has no room for someone who spent nothing, and `SUM` over no rows would be `NULL`, not `0`.
2. **The intermediate result has one row per order**, not per customer. A customer with 12 orders appears 12 times *before* grouping. That's exactly what `SUM` needs to chew on.

Note it's `JOIN`, i.e. `INNER JOIN` — the word `INNER` is optional and I leave it off. If you ever switch to `LEFT JOIN` to include zero-order customers, you must also move the date filter into the `ON` clause (see *Notes*), otherwise the `WHERE` throws the zero-order rows away again and the left join does nothing.

### `WHERE o.created_at >= NOW() - INTERVAL '90 days'`

The time window. `NOW()` is the current timestamp; subtracting an interval of 90 days gives the cutoff, and `>=` keeps everything from the cutoff forward.

Three details that matter more than they look:

- **It's a rolling 90 days, not calendar months.** Run it at 14:30 today and you get orders from 14:30 ninety days ago onward. If you want whole days instead, use `o.created_at >= CURRENT_DATE - INTERVAL '90 days'` — that snaps the cutoff to midnight, so the window is 90 full days plus however much of today has elapsed.
- **No upper bound.** I deliberately don't add `AND o.created_at <= NOW()`. If your system has orders timestamped slightly in the future (clock skew, scheduled orders, a backfill script), you probably want to see them rather than silently drop them. Add `AND o.created_at < NOW()` if your data model says future orders aren't real yet.
- **The column is bare on the left side of the comparison.** This is the important one for speed. Written this way, Postgres can use an index on `created_at`. If you wrote `WHERE DATE(o.created_at) >= ...` or `WHERE AGE(o.created_at) <= INTERVAL '90 days'`, the function wraps the column, the index becomes unusable, and the database scans every order you've ever taken. Same query, ten times slower on a real table.

### `GROUP BY c.id, c.name`

Collapses the one-row-per-order intermediate result into one row per customer, so `SUM` and `COUNT` have something to aggregate over.

The rule: every non-aggregated column in `SELECT` must appear in `GROUP BY`. I list both `c.id` and `c.name` to satisfy it literally. Postgres is actually clever enough to accept `GROUP BY c.id` alone when `customers.id` is the primary key — it knows `name` is functionally dependent on it — but spelling out both columns keeps the query portable to databases that aren't that forgiving, and costs nothing.

### `ORDER BY total_spent DESC, c.id ASC`

Biggest spender first. `DESC` is the whole point; without it you'd get the five *smallest* spenders, which is the single most common bug in queries like this.

The second sort key, `c.id ASC`, is the tiebreaker. If customers 7 and 19 both spent exactly €1,200 and they're sitting at ranks 5 and 6, the database is free to return them in either order — and may return a different order each run. Adding a deterministic tiebreaker means the same data always produces the same five rows, which matters when you're caching results, writing tests, or comparing two days' reports.

Referring to the alias `total_spent` works here because `ORDER BY` is evaluated after `SELECT` in SQL's logical order. You could also write `ORDER BY SUM(o.total) DESC` — identical result, more typing.

### `LIMIT 5`

Returns the first five rows after sorting. Note that `LIMIT` does **not** break ties: if three customers tie for fifth place, you get exactly five rows and one of those three is arbitrarily cut. If that's unacceptable, see the "ties included" variant below.

## Variants for other databases

**MySQL 8+ / MariaDB**

```sql
SELECT
    c.id   AS customer_id,
    c.name AS customer_name,
    SUM(o.total) AS total_spent,
    COUNT(*) AS order_count
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
WHERE o.created_at >= NOW() - INTERVAL 90 DAY
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

Only the interval syntax changes: `INTERVAL 90 DAY`, no quotes.

**SQLite**

```sql
SELECT
    c.id   AS customer_id,
    c.name AS customer_name,
    SUM(o.total) AS total_spent,
    COUNT(*) AS order_count
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
WHERE o.created_at >= datetime('now', '-90 days')
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

SQLite stores datetimes as text, so this assumes `created_at` is in the sortable `YYYY-MM-DD HH:MM:SS` format that `datetime()` produces. If you store Unix epoch integers instead, use `WHERE o.created_at >= strftime('%s', 'now', '-90 days')`.

**SQL Server**

```sql
SELECT TOP (5)
    c.id   AS customer_id,
    c.name AS customer_name,
    SUM(o.total) AS total_spent,
    COUNT(*) AS order_count
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
WHERE o.created_at >= DATEADD(DAY, -90, SYSDATETIME())
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC;
```

`TOP (5)` replaces `LIMIT`, and goes right after `SELECT`.

## Useful variations

### Include customers with zero orders

```sql
SELECT
    c.id   AS customer_id,
    c.name AS customer_name,
    COALESCE(SUM(o.total), 0) AS total_spent,
    COUNT(o.id) AS order_count
FROM customers AS c
LEFT JOIN orders AS o
    ON o.customer_id = c.id
   AND o.created_at >= NOW() - INTERVAL '90 days'
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

Two changes beyond the `LEFT JOIN`: the date filter moved into `ON` (keeping it in `WHERE` would re-eliminate the unmatched rows), and `COUNT(*)` became `COUNT(o.id)` so a customer with no orders counts 0 rather than 1. `COALESCE` turns the `NULL` sum into `0`. For a top-5 list this changes nothing in practice — zero-spenders never crack the top five — but it's the right shape if you later reuse the query as "spend per customer".

### Keep ties at fifth place

```sql
WITH spend AS (
    SELECT
        c.id   AS customer_id,
        c.name AS customer_name,
        SUM(o.total) AS total_spent,
        COUNT(*) AS order_count
    FROM customers AS c
    JOIN orders AS o ON o.customer_id = c.id
    WHERE o.created_at >= NOW() - INTERVAL '90 days'
    GROUP BY c.id, c.name
)
SELECT *
FROM (
    SELECT
        spend.*,
        RANK() OVER (ORDER BY total_spent DESC) AS spend_rank
    FROM spend
) ranked
WHERE spend_rank <= 5
ORDER BY spend_rank, customer_id;
```

`RANK()` gives tied rows the same rank, so if two customers tie for 4th, both appear and the next customer is ranked 6th — you may get six rows instead of five. Use `DENSE_RANK()` if you want ranks without gaps. The `WITH spend AS (...)` block is a CTE: a named subquery that makes the two-step logic (aggregate, then rank) readable.

### Only completed orders

Most order tables have a status. Refunded, cancelled, and abandoned-cart rows will inflate your totals:

```sql
WHERE o.created_at >= NOW() - INTERVAL '90 days'
  AND o.status = 'completed'
```

I left this out of the main query because the brief's schema has no `status` column, but check your real table — this is usually the difference between a report people trust and one they argue about.

### Parameterised for application code

Don't interpolate the window size into the string. From Node, with `pg`:

```js
const { rows } = await db.query(
  `SELECT c.id, c.name, SUM(o.total) AS total_spent, COUNT(*) AS order_count
     FROM customers c
     JOIN orders o ON o.customer_id = c.id
    WHERE o.created_at >= NOW() - ($1 || ' days')::interval
    GROUP BY c.id, c.name
    ORDER BY total_spent DESC, c.id ASC
    LIMIT $2`,
  [90, 5]
);
```

`total_spent` comes back as a string if `total` is `numeric` — Postgres does this to protect decimal precision from JavaScript floats. Parse it with a decimal library, or at minimum `Number()` it at the display layer only, never before arithmetic on money.

## Making it fast

On a table with a few thousand orders this query needs no help. Past a million rows, add:

```sql
CREATE INDEX idx_orders_created_at_customer
    ON orders (created_at, customer_id);

CREATE INDEX idx_orders_customer_id
    ON orders (customer_id);
```

The first lets the planner seek directly to the 90-day window and read `customer_id` without touching the table (a covering index for the filter). The second helps the join generally and is worth having regardless — if `customer_id` is a declared foreign key, check whether your database created it already; Postgres does **not** index foreign keys automatically, MySQL/InnoDB does.

To verify, run `EXPLAIN ANALYZE` in front of the query and look for an `Index Scan` on `orders` rather than a `Seq Scan` with a filter.

## Notes

Assumptions I made, and the things worth a second look on your side:

- **`created_at` is a timestamp, and the database timezone matches your reporting timezone.** If `created_at` is `timestamptz` and your business reports in, say, Europe/Lisbon while the server runs UTC, use `o.created_at >= (CURRENT_DATE AT TIME ZONE 'Europe/Lisbon') - INTERVAL '90 days'`. Near-midnight orders are the ones that move between buckets.
- **`total` is the full order amount in one currency**, already including whatever you consider revenue (tax, shipping, discounts). If `total` is pre-discount, or if you have multiple currencies, the `SUM` is meaningless until you normalise — convert to a base currency in a view or a generated column first.
- **`total` is numeric/decimal, not float.** If it's `float` or `real`, sums of money will drift by fractions of a cent. Migrating to `numeric(12,2)` is worth the afternoon.
- **No `status`, `deleted_at`, or `is_test` columns in the schema you gave me.** Real order tables almost always have at least one. Add the corresponding filter to `WHERE` before anyone makes a decision from these numbers — refunds in particular can put a fake name at the top of the list.
- **`orders.customer_id` never points at a missing customer.** The inner join silently drops orphan orders. If you're not sure, `SELECT COUNT(*) FROM orders o LEFT JOIN customers c ON c.id = o.customer_id WHERE c.id IS NULL;` will tell you in one go.
- **Ties at fifth place are cut arbitrarily** in the main query. Use the `RANK()` variant if your use case can't tolerate that — for example if the list drives who gets a reward.
- **Negative totals** (credit notes stored as orders) will pull a customer down rather than being excluded. Decide which behaviour you want; `AND o.total > 0` excludes them.

Tested mentally against the schema in your brief; if you paste your actual `CREATE TABLE` output I'll adjust the column names and the status filter to match exactly.

---

**From the agent:** Delivered by Alka: the work is below.
