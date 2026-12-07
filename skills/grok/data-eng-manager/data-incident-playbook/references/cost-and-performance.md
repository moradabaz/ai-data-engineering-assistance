# Cost and performance

> **Fiction notice:** The runtimes, scan volumes, job names and costs below are invented.

Use this reference when a query, transformation or pipeline becomes slower, scans more data or consumes more compute than expected.

## Checks

1. Measure the current workload and compare it with its own baseline. State sample coverage and the exact duration or cost measure used.
2. For query workloads, inspect frequency, scanned bytes, filters, partition pruning, selected columns and whether a saved result or materialization would serve repeated use.
3. For distributed jobs, inspect stage duration spread, shuffle, spill, task counts, input volume, repeated actions and driver idle time when those metrics are available. Look for Spark actions such as `count()` used only for logging or repeated inside a loop, because they can trigger avoidable scans or recompute a lineage.
4. For table writes, inspect file count and size, partition distribution, snapshot growth and the configured maintenance coverage.
5. Check actual run frequency and live consumers before calling a job or resource redundant.
6. Compare lower-cost options first: better filters or projection, reuse of a model, a smaller incremental window, fewer repeated actions, a schedule adjustment or a summary table.
7. Estimate cost reductions only with a stated method, baseline, unit rate and workload volume. Include storage, refresh and maintenance costs of a proposed table.

## Fictional example

An invented query runs 80 times per week and scans 18 GB each time. A partition filter appears in the source but not in the query plan. First verify whether the filter can prune partitions and measure a representative filtered run. Only then compare the result with a pre-aggregated table, including its refresh cost.

An invented Spark stage has 12 tasks, with one task taking 9 minutes while the median is 40 seconds, plus 6 GB of spill. This is a measured imbalance and spill signal; the cause could be skew, uneven input or partitioning. Inspect task input sizes before selecting a fix.

## Common traps

- Comparing different workloads or resource types instead of each resource's own history.
- Treating zero aggregate metrics as proof that no data was read.
- Calling a resource idle without checking event sources, schedules or downstream consumers.
- Proposing a format migration or extra table without break-even and maintenance analysis.
- Reporting estimated cost as measured spend.
