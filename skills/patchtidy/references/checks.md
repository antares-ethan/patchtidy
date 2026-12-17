# Choose a probe that can change the verdict

Select the few checks that match the changed path. Use the repository's tests, type system, and conventions. This is a menu for investigation. It is safe to leave every line intact.

## Values, contracts, and clarity

- A fallback changed. Compare a valid empty value, zero, or false with an actually missing value. Test the documented default. Avoid rewriting every fallback expression.
- A mapper changed. Check order, multiplicity, precision, mutability, and error type at the consuming boundary. Verify an intended new field survives the repair. When deleting an adapter, account for lifetime, identity, instrumentation, and side effects.
- Two branches now normalize the same input. Find a valid input on which they disagree. Prefer the existing rule owner if the two contexts actually share a contract. Similar text alone is weak evidence.

## Stability under failure

- For a timeout after an external write, simulate a committed write with a lost response using a local fake. Count durable effects separately from attempts. A passing return value can hide a second charge or duplicate message. Avoid adding retries unless idempotence and a retry limit are established.
- For concurrent work, control completion order with a barrier or deferred result. Test older work finishing last, then a normal completion. Inspect final state, cancellation, and cleanup. A sleep that happened to pass is weak evidence.
- For caching, change one dimension at a time, such as tenant, locale, or authorization. Check a miss followed by success and two independent requests. Consider stale errors, memory bounds, invalidation, and isolation before sharing state.
- For resource ownership, force failure just after acquisition. Verify release count, error propagation, partial writes, and cancellation. Test the success path as well.

## Performance without guesswork

1. Identify the expensive operation and a plausible input distribution. Prefer deterministic counts such as queries, decodes, allocations, bytes, or visits when they directly measure the suspected cost. Compare the same version of the harness, same inputs, same output and side effects. Vary input size and include an unfavorable case, such as all unique keys.
2. For timing, keep release settings, lifecycle, machine, data, and cache state comparable. Separate cold from warm runs. Alternate candidates and repeat. Give the sample count, median and spread. If noise can explain the difference, say so. A few runs do not establish tail latency.
3. Record what you trade for the change. A new index can use more memory and can change first-match to last-match semantics. A batch can change ordering, failures, and permissions. Check these before keeping the edit. Fewer operations alone do not establish a wall-clock speedup.

## Architecture and deletions

Trace an actual dependency path before and after the change. Identify the owning layer and the local rule, build target, or consumer that is affected. A new import is not automatically a cycle. Distinguish runtime from type-only or test-only dependencies.

- If a new domain import pulls in an HTTP handler, trace the entry point that breaks. Reuse an existing domain helper or pass the smallest value across the existing boundary. Recheck the import graph or build rule and a consumer behavior.
- For parallel policy implementations, compare decisions for the same allowed input. Verify exceptions and lifecycle before consolidating. If the rules represent distinct requirements, keep them separate.
- For speculative layers or dead work, identify a demonstrable cost, unreachable path, or duplicated behavior. Check dynamic references, registration, and externally consumed APIs. Re-run the relevant build and contract tests. Skip deletion if reachability is uncertain.
- Defer a broad migration. Explain the triggering edge and the smallest compatible next step. A new interface, package, framework, or repository-wide style sweep needs a specific reason and user scope.

## Evidence quality

| Observation | Defensible conclusion |
| --- | --- |
| Baseline passes, incoming fails, revised passes on the same valid probe | Regression repaired for that case, subject to neighboring checks |
| All three fail in the same way | Existing failure or bad probe. Investigate setup before attribution. |
| Incoming differs from baseline exactly as requested | Protect the change in the neighboring test. |
| Incoming fails only during setup or the test was skipped | No behavioral conclusion. Identify the blocker. |
| A structural rule fails on the incoming graph and passes after repair | Report that rule and graph change. Test a consumer before claiming its behavior is preserved. |
| Only a printed patch or supplied trace is available | Label deductions as inspection or supplied observations. Never imply execution. |
