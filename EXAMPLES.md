# What the agent should be able to show

[PatchTidy](README.md) · [中文指南](README.zh-CN.md) · [Replay the Git example](https://antares-ethan.github.io/patchtidy/)

These examples use synthetic inputs. Each finding can be checked against an expected result. None estimates the change in a model’s defect detection rate.

## 1. Two green tests on the wrong snapshot

A planner uses a half-open range. The start day is included and the end day is excluded. The patch adds weekend filtering. The user asks for a review of **staged changes only**.

The same line in `days.py` has both staged and unstaged edits. The planner receives days `[3, 4]` and the range `[2, 4)`. The result should contain day 3 alone.

| Snapshot | Returned days | Existing tests |
| --- | --- | --- |
| HEAD | `[3]` | 2/2 passed |
| Staged | `[3, 4]` | 1/2 passed |
| Working tree | `[3]` | 2/2 passed |

The staged predicate includes `day <= end`. The working tree already has the strict upper bound. A test on disk would miss the bug. The staged version and working tree both return `[4, 7]` for days `[4, 5, 6, 7]` in `[4, 8)`, so the new weekend filter is worth preserving.

**Review outcome.** Report the boundary error and suggest `day < end` with the weekend filter intact. Leave the user’s files and index unchanged. In this case the staged files were exported into an isolated directory. File hashes and the original index matched before and after review.

[How to select a snapshot](skills/patchtidy/references/scope.md)

## 2. A refund hides every order

Use the [in-memory SQLite exercise](skills/patchtidy/references/walkthrough.md). Store 1 has orders 101, 102 and 103. Order numbers can repeat across stores. A refund with no order number applies to no order.

The submitted change adds this filter.

```sql
AND o.order_id NOT IN (SELECT order_id FROM refunds)
```

A missing order number changes the SQL comparison to unknown for otherwise unmatched rows. Even with nulls filtered out, a refund belonging to another store can hide a valid order. Match on both keys instead.

```sql
AND NOT EXISTS (
  SELECT 1 FROM refunds AS r
  WHERE r.store_id = o.store_id AND r.order_id = o.order_id
)
```

| Refunds as (store, order) | Submitted | Repaired |
| --- | --- | --- |
| None | 101, 102, 103 | 101, 102, 103 |
| (1, 102) | 101, 103 | 101, 103 |
| (1, 102), (1, NULL) | Empty | 101, 103 |
| (1, 102), (2, 101) | 103 | 101, 103 |
| (1, 102), (2, 101), (1, NULL) | Empty | 101, 103 |

**Reproduction.** Keep the exercise’s orders, store filter and sort order. Test each subset, including the empty set, of these seven refund records.

```text
(1, 101)  (1, 102)  (1, 103)  (2, 101)  (2, 103)  (1, NULL)  (2, NULL)
```

For each subset, start with `[101, 102, 103]` and remove an ID only when the exact pair `(1, ID)` appears. Compare the ordered lists. On SQLite 3.51.0 the submitted predicate disagreed in 98 of 128 cases. The revised predicate agreed in all 128.

[Optional comparison of two correct predicates](skills/patchtidy/references/workload.md)

## 3. One read per batch, one audit per item

A background worker processes a stream. The mapping is read-only and stable for one batch. Each item, including repeats, requires its own audit event. A separate project rule forbids the worker from loading UI code.

First, trace the actual import path. The new path `worker.invoice → batch.prices → screen → policy.label` passes through the UI. Importing the existing policy directly removes that dependency. Verify that importing the worker no longer loads `screen`, and compare the displayed prices.

Then, read the mapping on the first item and reuse it for the rest of that batch. Test both unique keys and a repeating sequence with zero and missing values.

| Items | Reads before | Reads after | Audits before and after |
| ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |
| 8 | 8 | 1 | 8 |
| 128 | 128 | 1 | 128 |

Order, duplicates, prices and audit counts matched. This measures calls only. If each read has a side effect or must see live updates, sharing the snapshot needs a different contract.

## When a check cannot run

One configuration test reported `OK (skipped=1)` because its interpreter was missing. Zero tests ran. The review left the setting unchanged and identified the missing check. With no changes in scope, the review also ended with no edits.
