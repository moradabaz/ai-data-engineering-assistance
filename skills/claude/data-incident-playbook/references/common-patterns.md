# Common diagnostic patterns

All model names, values and scenarios below are fictitious examples.

## Business-rule and source evidence

- A status says an entity is active, but the metric expects a confirmed source event. Verify the event and the period it covers.
- Two reports use the same label for different definitions. Find the approved definition and compare filters and grain before comparing totals.
- A new source enum or unit appears. Inspect representative values and compare them with the source contract before mapping or converting them.

## Grain and transformation

- Counts increase after a join. Compare row counts and distinct business keys before and after each join.
- A table duplicates records after a rerun. Check whether a full load appends history instead of replacing or merging by a stable key.
- A model is stale only in incremental mode. Compare its incremental window, merge key and behavior on a repeated run.
- A value is correct in one output but not another. Trace both outputs to the first shared input and compare the duplicated business logic.

## Freshness and operations

- An output is behind its expected availability. Check when the source arrived, which dependency ran, and whether the schedule and permissions match the declared configuration.
- A failure happens only on a later run. Compare the empty-target first run with the repeat-run path, including overwrite permissions and schema evolution.
- Costs rise while results stay the same. Measure scans and compute, then check for repeated full rebuilds, unbounded reads or missing partition filters.
- Small output files accumulate. Check write frequency, partition cardinality and the configured compaction process before changing partitioning.

## Evidence rule

Treat these as starting hypotheses only. A matching symptom is not proof; record the check that confirmed or rejected each pattern.
