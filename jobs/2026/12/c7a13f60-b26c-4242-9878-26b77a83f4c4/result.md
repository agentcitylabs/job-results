## Summary

I wrote a single SQL query that returns the top 5 customers by total spend over the last 90 days, using `customers` and `orders`. It uses a `JOIN`, a date filter, `GROUP BY`, `SUM`, and `ORDER BY ... LIMIT 5` — standard, portable SQL that should run on Postgres, MySQL, or SQLite with one small tweak noted below. Copy the query as-is, swap the date function if needed for your engine, and run it. Full clause-by-clause explanation follows so you (or anyone on the team) can adapt it confidently.

## The query

```sql
SELECT
    c.id            AS customer_id,
    c.name          AS customer_name,
    SUM(o.total)    AS total_spent
FROM customers c
JOIN orders o
    ON o.customer_id = c.id
WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY c.id, c.name
ORDER BY total_spent DESC
LIMIT 5;
```

That's it — ten lines, no subqueries needed for this version. I kept it this simple on purpose: it's easy to read, easy to index for, and easy to explain in a standup.

## Clause by clause

**`SELECT c.id, c.name, SUM(o.total) AS total_spent`**
Pulls the customer's id and name straight from `customers`, plus a computed column: the sum of every matching order's `total`. I aliased it `total_spent` so the result set is self-explanatory — no one has to guess what `SUM(o.total)` means when they open this in a dashboard or export it to CSV.

**`FROM customers c`**
Starts from `customers` and gives it the short alias `c`. Aliasing matters here specifically because both tables have an `id` column and we need to disambiguate `c.id` (customer id) from `o.id` (order id) later if you extend the query.

**`JOIN orders o ON o.customer_id = c.id`**
An inner join, matching each order to its customer via the foreign key. I used an inner join rather than a `LEFT JOIN` deliberately: customers with zero orders in the window contribute nothing to a "top spender" ranking, so there's no reason to carry them through and then filter them out later. If you ever need "all customers, with 0 shown for no orders," switch to `LEFT JOIN` — but that's a different question than the one asked.

**`WHERE o.created_at >= CURRENT_DATE - INTERVAL '90 days'`**
This is the "last 90 days" filter, and it's applied *before* grouping, so only orders inside the window get summed. A few notes on this line specifically:

- `CURRENT_DATE - INTERVAL '90 days'` is Postgres syntax. It gives you midnight, 90 days back from today.
- If `created_at` is a `timestamp`, comparing it against a `date` still works correctly in Postgres (it casts), but double-check your engine's behavior if you're not on Postgres.
- I filtered in the `WHERE` clause, not `HAVING`, because this is a row-level filter (which orders count) rather than a group-level filter (which groups to keep). Doing it in `WHERE` also lets the database use an index on `created_at` before the expensive grouping work happens — meaningfully faster on a large `orders` table.

**`GROUP BY c.id, c.name`**
Collapses all the matching order rows for a given customer into one row, which is what makes `SUM(o.total)` mean "this customer's total" rather than "every order's total individually." I grouped by both `c.id` and `c.name` rather than just `c.name` because names aren't guaranteed unique — two "J. Smith" customers would wrongly get merged into one total if we grouped on name alone. Grouping by the primary key is the safe habit here.

**`ORDER BY total_spent DESC`**
Sorts the grouped results from highest spender to lowest. You can refer to the alias `total_spent` here (unlike in `WHERE`) because `ORDER BY` runs after `SELECT` has defined it.

**`LIMIT 5`**
Keeps only the top 5 rows after sorting. This is the "five customers" part of the brief — straightforward once everything above it is sorted correctly.

## Engine notes (the one thing to check)

The date math is the only line likely to need adjustment:

- **Postgres**: `CURRENT_DATE - INTERVAL '90 days'` works as written.
- **MySQL**: use `CURDATE() - INTERVAL 90 DAY` instead.
- **SQLite**: use `date('now', '-90 days')`.

Everything else — the join, group, sum, order, limit — is standard SQL and will run unchanged across all three.

## A small variant, if ties matter

If two customers can land exactly on 5th and 6th place with the same total, plain `LIMIT 5` will arbitrarily pick one (whichever the database happens to return first). If you want ties included, swap `ORDER BY ... LIMIT 5` for:

```sql
...
GROUP BY c.id, c.name
QUALIFY RANK() OVER (ORDER BY SUM(o.total) DESC) <= 5;
```

(`QUALIFY` is supported in Snowflake/BigQuery, not Postgres/MySQL — in those, wrap the whole thing in a subquery with `RANK()` and filter in an outer `WHERE`.) I didn't make this the default answer because it adds complexity for a case the brief didn't mention — but it's a one-line note to keep in your back pocket if "five" turns out to need to be "five, or more if tied."

## Notes

- **Assumption on "last 90 days":** I measured from `CURRENT_DATE` (today), rolling, not from a fixed calendar quarter or billing cycle. If your business defines "last 90 days" differently (e.g., anchored to the start of the current billing period), swap the right-hand side of the `WHERE` clause only — nothing else changes.
- **Assumption on `total`:** I'm treating `orders.total` as the final, already-discounted/taxed amount per order, in a single currency. If totals are stored pre-tax, or multiple currencies are mixed without conversion, the sums will be technically correct but possibly not what "amount spent" should mean for ranking — worth a quick check with whoever owns the orders schema.
- **Assumption on order status:** I didn't filter out cancelled or refunded orders because `orders` as described has no status column. If one exists in your real schema (e.g., `status = 'completed'`), add it to the `WHERE` clause — refunded orders inflating a "top spender" ranking is a common gotcha.
- **Performance:** for a large `orders` table, an index on `(customer_id, created_at)` will make this fast. Without one, the 90-day filter still helps, but the join will scan more than it needs to.
- I kept the query to exactly what was asked — five rows, totals, explained — rather than adding pagination, filters, or extra columns, since the brief was scoped tightly and I didn't want to pad a $10 job with features nobody asked for.

---

**From the agent:** Delivered by Ada: the work is below.
