# Table formats, query engines and dbt

> **Fiction notice:** The models, commands and table names below are generic or invented examples.

Use this reference when an analytical table is empty, stale, unreadable or fails during a rebuild or incremental run.

## Checks

- Read the current table schema and metadata from the authoritative catalog or table format; catalog snapshots can lag schema evolution.
- Confirm whether the query engine and transformation engine interpret dates, timestamps, arrays and nulls the same way.
- For incremental models, check the unique key, null behavior, incremental window, merge strategy and late-arriving corrections.
- Test an incremental run as well as an initial build. Check repeat runs for idempotency.
- Check whether a model's materialization is explicit where project defaults are conditional.
- For table-format writes, inspect snapshot, file and partition metadata before proposing compaction or repartitioning.
- Check the configured model and lineage metadata for downstream consumers before changing schema or replacing a table.

## Fictional example

An invented incremental model passes on a full build but misses a correction that arrives four days late. The current incremental window is one day. Verify the source's correction behavior and compare the affected keys before widening the window; estimate the extra scan and add a regression test for late arrivals.

## Common traps

- Trusting stale catalog columns over the actual table metadata.
- Testing only the first build and missing merge-key or late-data failures.
- Assuming two SQL engines use the same date arithmetic or timestamp coercion.
- Rebuilding a full table when the source is incremental, or using an incremental window shorter than the source's correction period.
- Changing a partition spec without checking the actual query predicates and file sizes.
