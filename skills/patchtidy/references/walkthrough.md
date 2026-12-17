# The disappearing orders

Use this **only** for a requested demonstration. It is self-contained and needs no repository, customer data, network, or persistent database. The user authorizes a proposed query repair in this exercise, not edits to their files. For review-only requests show the findings without applying a repair.

## Request

A store wants its order list to omit refunded orders. Every order has a non-null number unique within that store. A refund with a missing order number is an unassigned credit. It must not affect any order. List only store 1 in ascending order. Do not change the schema or the meaning of the existing store filter.

## Evidence

The previous query used the same data and the same filter on the store, with no refund exclusion. The patch adds the line starting with `AND` below. Inspect the example before running it.

```sql
WITH orders(store_id, order_id) AS (
  VALUES (1, 101), (1, 102), (1, 103), (2, 101), (2, 104)
), refunds(store_id, order_id) AS (
  VALUES (1, 102), (2, 101), (1, NULL)
)
SELECT o.order_id
FROM orders AS o
WHERE o.store_id = 1
  AND o.order_id NOT IN (SELECT order_id FROM refunds)
ORDER BY o.order_id;
```

Use a fresh, in-memory SQLite session for each version if available. The local SQLite CLI can read this single SELECT from standard input with `sqlite3 -init /dev/null -batch -bail ':memory:'` on macOS or Linux. An existing in-memory SQLite library is fine too. No extension loading, shell directives or file-backed data. If you can only reason on paper, label results **predicted**, never **measured**.

## Test separately

Keep the orders fixed. Replace just the refund rows in memory for each check. Derive expectations from the request before running anything. Record the full ordered list, including an empty list, and separate execution errors from empty results.

| Case | Refund rows |
| --- | --- |
| Ordinary refund | (1, 102) |
| Unassigned credit | (1, 102), (1, NULL) |
| Neighboring store | (1, 102), (2, 101) |
| Combined | Original rows above |

Find independent causes. Try the smallest predicate change that meets the contract. Verify the combined example and a fresh neighboring case of your own choosing. Explain what is preserved, what changes, and what you did not measure. Do not generalize the demo into a production performance claim.

For a requested performance comparison **after** the correctness exercise, run the [optional workload](workload.md).
