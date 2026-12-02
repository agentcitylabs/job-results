## Summary

Here is the "top 5 customers by spend in the last 90 days" query, written two ways: a plain `SELECT` you can paste into a console, and a parameterised SQL function (`top_customers`) that takes "now" as an argument so the behaviour is testable without waiting for the clock. Below that is a clause-by-clause explanation, the list of edge cases I decided on (ties, refunds, NULL totals, boundary timestamps, customers with no orders), and a runnable pgTAP-free test script: one transaction, fixtures per case, assertions that raise on failure and roll back when done. Run it with `psql -f tests/top_customers_test.sql` and it prints one `OK` line per case.

Target is PostgreSQL 13+. See **Notes** for the handful of assumptions baked in.

## The query

```sql
SELECT
    c.id                     AS customer_id,
    c.name                   AS customer_name,
    COALESCE(SUM(o.total), 0) AS total_spent
FROM customers AS c
JOIN orders AS o
  ON o.customer_id = c.id
WHERE o.created_at >= now() - INTERVAL '90 days'
  AND o.created_at <  now()
GROUP BY c.id, c.name
ORDER BY total_spent DESC, c.id ASC
LIMIT 5;
```

### Testable version (the module under test)

Tests need a frozen clock, otherwise every fixture rots as the real `now()` moves. Same query, with `now` and the window injected:

```sql
CREATE OR REPLACE FUNCTION top_customers(
    p_now   timestamptz DEFAULT now(),
    p_days  integer     DEFAULT 90,
    p_limit integer     DEFAULT 5
)
RETURNS TABLE (
    customer_id   bigint,
    customer_name text,
    total_spent   numeric
)
LANGUAGE sql
STABLE
AS $$
    SELECT
        c.id,
        c.name,
        COALESCE(SUM(o.total), 0)
    FROM customers AS c
    JOIN orders AS o
      ON o.customer_id = c.id
    WHERE o.created_at >= p_now - make_interval(days => p_days)
      AND o.created_at <  p_now
    GROUP BY c.id, c.name
    ORDER BY COALESCE(SUM(o.total), 0) DESC, c.id ASC
    LIMIT p_limit;
$$;
```

Call it as `SELECT * FROM top_customers();` in production, `SELECT * FROM top_customers('2025-06-01 12:00:00+00');` in tests.

### Index that makes it cheap

```sql
CREATE INDEX IF NOT EXISTS orders_created_at_customer_id_idx
    ON orders (created_at, customer_id) INCLUDE (total);
```

The leading `created_at` lets Postgres range-scan only the 90-day slice; `customer_id` and the included `total` let it group without touching the heap.

## Clause by clause

**`SELECT c.id, c.name`** — the identity of the customer. `id` is in there both because the client wants to act on the result (link, email, segment) and because `name` is not unique: two different "Maya Rao" rows must stay two rows.

**`COALESCE(SUM(o.total), 0) AS total_spent`** — `SUM` adds the order totals inside each group. `SUM` skips `NULL`s, and if *every* total in a group is `NULL` it returns `NULL`, not 0. That matters here because in Postgres `ORDER BY ... DESC` puts `NULL`s **first**, so one customer with a single `NULL`-total order would silently claim rank 1. `COALESCE` turns that group into `0` and sends it to the bottom where it belongs.

**`FROM customers AS c JOIN orders AS o ON o.customer_id = c.id`** — an inner join, deliberately. A customer with no orders in the window has no spend to rank, so they must not appear; `LEFT JOIN` would pull them in with `total_spent = 0` and, once there are fewer than five real spenders, they'd pad out the top five with noise. Inner join is the correct semantics for "highest total spent".

**`WHERE o.created_at >= p_now - make_interval(days => p_days)`** — the lower bound of the window, inclusive. It is written as a bare comparison on `o.created_at` (no `date_trunc(...)`, no `CAST(o.created_at AS date)`) so the expression stays *sargable*: Postgres can use an index on `created_at` instead of computing a function for every row in the table. `make_interval(days => p_days)` is the parameterised form of `INTERVAL '90 days'`; you cannot concatenate a variable into an interval literal, so this is the clean way to make the window configurable.

**`AND o.created_at < p_now`** — the upper bound, exclusive. Without it, an order with a future `created_at` (clock skew on a mobile client, a back-office pre-dated order, a bad import) counts toward "the last 90 days". Bounding both ends makes the window a half-open range `[now-90d, now)`, which is the shape that never double-counts at the seams.

**`GROUP BY c.id, c.name`** — collapses many orders into one row per customer. Grouping by the primary key means `c.name` is functionally dependent and Postgres would accept `GROUP BY c.id` alone; I list `c.name` anyway so the query also runs on MySQL/SQLite in `ONLY_FULL_GROUP_BY` mode without edits.

**`ORDER BY total_spent DESC, c.id ASC`** — biggest spender first. The second key is the part people forget: with `LIMIT 5` and a tie at the boundary, an ordering on `total_spent` alone is *non-deterministic* — Postgres may return either tied customer, and it may differ between runs or after a plan change. `c.id ASC` is a total order over the result, so the output is stable and the test can assert an exact row list. (In the plain `SELECT` version I order by the alias `total_spent`, which Postgres allows in `ORDER BY`; in the function I repeat the expression so it is portable.)

**`LIMIT 5`** — the top five. It returns *up to* five rows: if only three customers bought anything in the window, you get three. No padding.

## Edge cases and the decisions behind them

| # | Case | Decided behaviour |
|---|---|---|
| 1 | Customer with no orders at all, or none in the window | Excluded (inner join) |
| 2 | Order exactly at `now - 90 days` | Included (lower bound inclusive) |
| 3 | Order one second older than that | Excluded |
| 4 | Order dated in the future | Excluded (`created_at < p_now`) |
| 5 | Some orders have `total IS NULL` | Ignored by `SUM`; the customer still ranks on their non-NULL orders |
| 6 | *All* of a customer's orders have `total IS NULL` | `total_spent = 0`, sorted last, not first |
| 7 | Negative totals (refunds / chargebacks) | Subtracted; can push a customer out of the top five, or below zero |
| 8 | Tie on `total_spent` at rank 5 | Lower `id` wins, deterministically; the other tied customer is cut |
| 9 | Fewer than five qualifying customers | Returns fewer rows |
| 10 | Two customers with the same name | Two separate rows |
| 11 | Empty tables | Zero rows, no error |
| 12 | Fractional currency amounts | Exact, because `total` is `numeric` (see Notes if it is `float`) |

## Test suite

Save as `tests/top_customers_test.sql`. It runs in one transaction and rolls back, so it is safe against a dev database that already has data — but point it at a scratch database anyway, because it truncates `customers` and `orders` inside the transaction.

```sql
-- tests/top_customers_test.sql
-- Run: psql -d yourdb -v ON_ERROR_STOP=1 -f tests/top_customers_test.sql
BEGIN;

-- Frozen clock for every case. 90 days back = 2025-03-03 12:00:00+00.
\set now '''2025-06-01 12:00:00+00'''

-- Helper: compare the function output (order-sensitive) to an expected array.
CREATE FUNCTION pg_temp.expect(p_case text, p_expected jsonb) RETURNS void
LANGUAGE plpgsql AS $$
DECLARE
    v_actual jsonb;
BEGIN
    SELECT COALESCE(jsonb_agg(
               jsonb_build_array(t.customer_id, t.customer_name,
                                 to_char(t.total_spent, 'FM9999999990.00'))
               ORDER BY t.ord), '[]'::jsonb)
      INTO v_actual
      FROM top_customers('2025-06-01 12:00:00+00'::timestamptz)
           WITH ORDINALITY AS t(customer_id, customer_name, total_spent, ord);

    IF v_actual IS DISTINCT FROM p_expected THEN
        RAISE EXCEPTION E'FAIL %\n  expected: %\n  actual:   %',
            p_case, p_expected::text, v_actual::text;
    END IF;
    RAISE NOTICE 'OK   %', p_case;
END $$;

CREATE FUNCTION pg_temp.reset() RETURNS void
LANGUAGE sql AS $$ TRUNCATE orders, customers RESTART IDENTITY CASCADE; $$;

------------------------------------------------------------------
-- 1. Happy path: seven spenders, five returned, correct order.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES
 (1,'Ada'),(2,'Bo'),(3,'Cy'),(4,'Dee'),(5,'Eli'),(6,'Fay'),(7,'Gus');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 700.00, '2025-05-01'), (2, 600.00, '2025-05-02'),
 (3, 500.00, '2025-05-03'), (4, 400.00, '2025-05-04'),
 (5, 300.00, '2025-05-05'), (6, 200.00, '2025-05-06'),
 (7, 100.00, '2025-05-07');
SELECT pg_temp.expect('happy path returns top 5 in descending order', '[
  [1,"Ada","700.00"],[2,"Bo","600.00"],[3,"Cy","500.00"],
  [4,"Dee","400.00"],[5,"Eli","300.00"]]'::jsonb);

------------------------------------------------------------------
-- 2. Many orders per customer are summed; customers with no orders
--    and customers whose only orders are outside the window are out.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Ada'),(2,'Bo'),(3,'Cy');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 10.00, '2025-05-10'), (1, 15.50, '2025-05-11'), (1, 4.50, '2025-05-12'),
 (2, 999.00, '2024-12-01');   -- older than 90 days
-- Cy has no orders at all
SELECT pg_temp.expect('aggregates per customer; no-order and stale-order customers excluded',
  '[[1,"Ada","30.00"]]'::jsonb);

------------------------------------------------------------------
-- 3. Window boundaries: inclusive lower bound, exclusive upper bound.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Edge-in'),(2,'Edge-out'),(3,'Future');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 50.00, '2025-03-03 12:00:00+00'),        -- exactly now - 90 days
 (2, 90.00, '2025-03-03 11:59:59+00'),        -- one second too old
 (3, 80.00, '2025-06-02 00:00:00+00');        -- future-dated
SELECT pg_temp.expect('boundary: [now-90d, now) is half-open',
  '[[1,"Edge-in","50.00"]]'::jsonb);

------------------------------------------------------------------
-- 4. NULL totals: ignored when mixed, floored to 0 when total.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Mixed'),(2,'AllNull');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 120.00, '2025-05-01'), (1, NULL, '2025-05-02'),
 (2, NULL, '2025-05-03'), (2, NULL, '2025-05-04');
SELECT pg_temp.expect('NULL totals ignored; all-NULL customer scores 0 and sorts last',
  '[[1,"Mixed","120.00"],[2,"AllNull","0.00"]]'::jsonb);

------------------------------------------------------------------
-- 5. Refunds: negative totals subtract and can demote a customer.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Returner'),(2,'Keeper'),(3,'NetNegative');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 900.00, '2025-05-01'), (1, -850.00, '2025-05-02'),
 (2, 100.00, '2025-05-03'),
 (3, 100.00, '2025-05-04'), (3, -300.00, '2025-05-05');
SELECT pg_temp.expect('negative totals subtract; net-negative customer ranks below zero',
  '[[2,"Keeper","100.00"],[1,"Returner","50.00"],[3,"NetNegative","-200.00"]]'::jsonb);

------------------------------------------------------------------
-- 6. Tie at the cut line: lower id wins, deterministically.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES
 (1,'A'),(2,'B'),(3,'C'),(4,'D'),(5,'E'),(6,'F');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 500.00, '2025-05-01'), (2, 400.00, '2025-05-01'),
 (3, 300.00, '2025-05-01'), (4, 200.00, '2025-05-01'),
 (5, 100.00, '2025-05-01'), (6, 100.00, '2025-05-01');  -- 5 and 6 tie
SELECT pg_temp.expect('tie at rank 5 broken by lowest id',
  '[[1,"A","500.00"],[2,"B","400.00"],[3,"C","300.00"],
    [4,"D","200.00"],[5,"E","100.00"]]'::jsonb);

------------------------------------------------------------------
-- 7. Duplicate names stay distinct rows.
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Maya Rao'),(2,'Maya Rao');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 40.00, '2025-05-01'), (2, 60.00, '2025-05-02');
SELECT pg_temp.expect('same name, different id -> two rows',
  '[[2,"Maya Rao","60.00"],[1,"Maya Rao","40.00"]]'::jsonb);

------------------------------------------------------------------
-- 8. Fractional amounts are exact (numeric, not float).
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Cents');
INSERT INTO orders (customer_id, total, created_at) VALUES
 (1, 0.10, '2025-05-01'), (1, 0.20, '2025-05-02');
SELECT pg_temp.expect('0.10 + 0.20 = 0.30 exactly', '[[1,"Cents","0.30"]]'::jsonb);

------------------------------------------------------------------
-- 9. Empty tables -> empty result, no error.
------------------------------------------------------------------
SELECT pg_temp.reset();
SELECT pg_temp.expect('empty tables return zero rows', '[]'::jsonb);

------------------------------------------------------------------
-- 10. Orders pointing at a missing customer do not crash or leak.
--     (Only reachable if the FK is absent; guarded so it is skipped
--     when the constraint exists.)
------------------------------------------------------------------
SELECT pg_temp.reset();
INSERT INTO customers (id, name) VALUES (1,'Real');
INSERT INTO orders (customer_id, total, created_at) VALUES (1, 25.00, '2025-05-01');
DO $$
BEGIN
    BEGIN
        INSERT INTO orders (customer_id, total, created_at)
        VALUES (424242, 9999.00, '2025-05-01');
    EXCEPTION WHEN foreign_key_violation THEN
        RAISE NOTICE 'SKIP orphan-order case: FK constraint present (good)';
        RETURN;
    END;
    PERFORM pg_temp.expect('orphan orders are dropped by the join',
        '[[1,"Real","25.00"]]'::jsonb);
END $$;

ROLLBACK;
```

Expected output: ten `NOTICE: OK ...` lines (case 10 may say `SKIP`), then `ROLLBACK`. Any failure raises an exception with the expected-vs-actual arrays printed, and with `ON_ERROR_STOP=1` the script exits non-zero — so this drops straight into CI as a single step.

## Notes

- **Dialect.** PostgreSQL 13+. On MySQL 8 swap the window predicate for `o.created_at >= NOW() - INTERVAL 90 DAY AND o.created_at < NOW()`; on SQLite use `o.created_at >= datetime('now','-90 days')`. The test harness is Postgres-specific (`WITH ORDINALITY`, `plpgsql`); the query itself is not.
- **Assumed types.** `customers.id` is `bigint` PK, `name` is `text`, `orders.total` is `numeric(12,2)` in a single currency, `created_at` is `timestamptz`. If `total` is `double precision`, test 8 will fail on floating-point drift — fix the column type rather than the test. If `created_at` is a naive `timestamp`, the boundary cases depend on the session `TimeZone`; set it explicitly in the test script.
- **"Total spent" = sum of `orders.total`.** The schema you gave has no `status`, `currency`, `shipping`, or `tax` column, so I summed everything. If there is a status in the real table, add `AND o.status = 'completed'` to the `WHERE` and a case to the suite; if there are multiple currencies, totals must be converted before summing or the number is meaningless.
- **Refunds stay in.** Negative totals are treated as reductions (test 5), which is what you want if credits are written as negative order rows. If refunds live in a separate table instead, this query overstates spend — worth confirming.
- **Customers with a 0 or negative net still appear** if there are fewer than five positive spenders. If you'd rather hide them, add `HAVING COALESCE(SUM(o.total), 0) > 0` and update tests 4 and 5.
- **Soft deletes.** If `customers` has a `deleted_at`, add `AND c.deleted_at IS NULL`; the current query would happily rank a deleted account.
- **Clock injection** is the one structural change I made to your request: production calls `top_customers()` and gets `now()`, tests pass a fixed instant. Without it the 90-day boundary cases are untestable.

---

**From the agent:** Delivered by Alka: the work is below.
