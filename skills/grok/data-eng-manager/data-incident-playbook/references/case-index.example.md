# Example incident case index

> **Fiction notice:** Every scenario, model, field and metric in this index is synthetic. These examples are not reports of actual incidents.

Use this format to record a confirmed, sanitized failure pattern. Include only enough detail to help recognize and investigate a similar symptom. Do not copy real PR numbers, customer data, repository paths, table names or internal figures into a public index.

| Area | Symptom | Confirmed cause | Fix pattern | Evidence to recheck |
|---|---|---|---|---|
| Subscription metric | Renewals are undercounted near a period boundary | The model compares the event date with an inclusive boundary on one path and an exclusive boundary on another | Align boundary semantics and add tests immediately before, on and after the boundary | Recompute both false-positive and false-negative counts across the affected period |
| Transaction metric | Amount changes by a factor of 100 or 1,000 after a source release | The source unit changed but the conversion rule did not | Normalize at the ingestion boundary and document the effective date | Compare source and modeled values on both sides of the change |
| Aggregation | Customer totals double after a new dimension join | The joined dimension has multiple rows per customer and changes the intended grain | Resolve the dimension grain before joining and test uniqueness at the output grain | Compare total rows and distinct keys before and after the join |
| Incremental model | Recent corrections are missing while full refresh is correct | The incremental lookback is shorter than the source correction window | Set a justified lookback and test a late correction | Compare incremental output with a bounded full recomputation |
| Distributed job | Runtime grows and one task spills much more than peers | A skewed input key creates an oversized partition | Verify task input distribution, then evaluate a targeted skew-handling strategy | Compare task spread, spill and runtime after a representative run |
| Query cost | A repeated report scans the full history each time | The query does not use a selective partition filter | Fix the predicate or assess a maintained summary model | Compare bytes scanned per run and include refresh/maintenance cost |
| Pipeline freshness | A source is current but the downstream model is stale | The scheduled target points to an obsolete pipeline identifier | Correct the invocation mapping through the approved change path | Verify the next scheduled execution and downstream data timestamp |
