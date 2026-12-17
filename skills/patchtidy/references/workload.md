# Compare two correct predicates

Optional second part of the offline walkthrough. Requires a SQLite CLI with support for `AS MATERIALIZED` and `.stats vmstep`. If unsupported, skip the measurement and say why. No package installation is needed for normal reviews.

## Workload

Use a fresh in-memory session for every run. Run the single query below with `sqlite3 -init /dev/null -batch -bail -cmd '.stats vmstep' ':memory:'` on macOS or Linux. Use the same CLI, options, and source rows for both variants. Before comparing costs, check each ordered result against the contract.

```sql
WITH RECURSIVE
  active(id) AS (VALUES (1)),
  seq(n) AS (
    VALUES (1)
    UNION ALL SELECT n + 1 FROM seq WHERE n < 32
  ),
  orders(store_id, order_id) AS (
    SELECT 1, n FROM seq UNION ALL SELECT 2, n FROM seq
  ),
  refunds(store_id, order_id) AS MATERIALIZED (
    SELECT 1, n FROM seq WHERE n % 2 = 0
    UNION ALL SELECT 2, n FROM seq WHERE n % 2 = 1
    UNION ALL SELECT 1, NULL
  )
SELECT o.order_id
FROM orders AS o
WHERE o.store_id = (SELECT id FROM active)
  AND NOT EXISTS (
    SELECT 1 FROM refunds AS r
    WHERE r.store_id = o.store_id AND r.order_id = o.order_id
  )
ORDER BY o.order_id;
```

**Variant B.** Replace only the final `AND NOT EXISTS (...)` expression, leaving the outer store filter and ordering intact.

```sql
AND o.order_id NOT IN (
  SELECT r.order_id FROM refunds AS r
  WHERE r.store_id = (SELECT id FROM active) AND r.order_id IS NOT NULL
)
```

## Read the result

- Test 32 and 256 orders per store by changing the upper bound on `n`. Run both stores by changing the value in `active` to 1 or 2. For store 1 expect every odd ID in ascending order. For store 2 expect every even ID. Check all IDs, since a count cannot reveal a store mix-up.
- Record SQLite version and VM steps per variant. If useful, inspect the plan with `EXPLAIN QUERY PLAN`. Automatic indexes and the optimizer can change the result across builds. Report differences, including cases where the proposed optimization loses or ties.
- VM steps measure SQLite virtual-machine instructions for this synthetic query, including data generation. They do not measure production latency, concurrent load, memory, or I/O. Prefer the simpler correct behavior when the performance evidence is inconclusive.
