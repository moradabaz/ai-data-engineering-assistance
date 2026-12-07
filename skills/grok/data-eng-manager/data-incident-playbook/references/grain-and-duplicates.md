# Grain and duplicate rows

> **Fiction notice:** Table names, keys, row counts and scenarios below are invented.

Use this reference when a total is inflated, an entity appears more than once, or a deduplication change could remove valid events.

## Checks

- State the intended grain in plain words and identify the key that represents it.
- Compare total rows, distinct keys and null-key counts before and after each join or aggregation.
- Inspect one-to-many relationships and event histories before joining them to a coarser-grain model.
- Choose a deterministic deduplication order and a stable tie-breaker.
- Check whether repeated rows are true duplicates or valid separate events, attempts or billing components.
- For incremental merges, confirm the match key is non-null and stable. Remember that null values may not match each other.
- Add a permanent uniqueness or business-rule test after a confirmed fix.

## Fictional example

An invented `fct_customer_month` has 2,400 rows for 1,200 customer-month keys after a join to a table with two contact channels per customer. If the count of distinct customer-month keys stays at 1,200, the join likely doubled the grain. Confirm the join relationship before deduplicating; dropping rows may discard valid channel data.

## Common traps

- Fixing duplicates with `DISTINCT` before identifying why the join multiplied rows.
- Deduplicating on a field that changes between repeated events.
- Using a non-deterministic `first()` or `min_by()` when ties are possible.
- Treating a repeated event as a duplicate when the intended grain includes the event attempt.
- Verifying that row count falls without checking that the distinct business key count remains correct.
