# Weekly observability collection and analysis

## Why this workflow exists

Manually inspecting cloud logs and query history takes time, so infrastructure issues and cost changes can go unnoticed between investigations. This weekly routine automates the first analysis pass, saves time, and improves observability by maintaining a traceable view of resource behavior, performance and cost. It gives the team evidence to decide whether a performance task or deeper investigation is worthwhile.

## Trigger and owner

The Data Engineering Assistant (DEA) starts Claude's collector once a week using the configured schedule (`{{COLLECTOR_CRON}}`). Claude performs the evidence collection and analysis before DEA's organization and briefing stage in the [weekly observability briefing](../weekly-observability-briefing/README.md).

## Flow

```mermaid
flowchart TD
    A[DEA starts the weekly routine] --> B[Claude inventories all Terraform-declared data infrastructure]
    B --> C[Claude checks configured telemetry across the inventory]
    C --> D[Claude ranks resources by measured cost and consumption]
    D --> E[Prioritize Glue, Athena, Kinesis, Lambda and the BI-tool EC2 host]
    E --> F[Deep-dive the highest-cost or highest-consumption Glue jobs using Spark UI evidence]
    F --> G[Analyze anomalies, skew, spill and possible over-provisioning]
    G --> H[Assess whether to act, watch or take no action]
    H --> I[Write weekly aggregates and findings to the Notion metrics database]
    I --> J[DEA receives the completed dataset for the weekly briefing]
    C --> X[Unavailable or incomplete source]
    X --> Y[Mark that area Not measured and record the limitation]
    Y --> I
```

## Collector steps

1. **Inventory the data infrastructure.** Read all data-related infrastructure declarations in Terraform from the default repository branch without checking out or changing a branch. Resolve resource names from configuration and record unresolved declarations as coverage gaps.
2. **Review the full inventory.** Check the configured telemetry for the declared data infrastructure so the weekly view reflects the whole data-platform scope, not only the priority services. Stay within the configured sampling and log-size budgets and make coverage limits visible.
3. **Rank by cost and consumption.** Use measured or clearly labelled estimated cost and resource-consumption evidence to select where to spend the deeper-analysis budget. Missing cost data is `Not measured`, not zero. Keep Glue, Athena, Kinesis, Lambda and the configured EC2 instance hosting the BI tool (Metabase in this example) in the focus scope.
4. **Deep-dive the highest-priority Glue jobs.** Select them by cost and resource consumption. Inspect available Spark UI summaries for task-duration imbalance, skew, disk spill, executor or driver idle time, and signs that allocated capacity may exceed the workload. Compare each job with its own history and use more than one indicator before calling a condition an anomaly or over-provisioning.
5. **Analyze the other focus services.** Examine Athena query frequency and bytes scanned, Kinesis throughput and freshness, Lambda usage and errors, and available utilization and cost evidence for the BI-tool EC2 host. Other declared data-infrastructure resources remain in scope and may receive deeper analysis when their measured cost or consumption warrants it.
6. **Analyze evidence.** Separate measured facts from inferences and hypotheses; compare each resource with its own history where available. Mark unavailable metrics `Not measured` rather than inferring that the resource is healthy.
7. **Separate signals from recommendations.** Report deterministic metric signals such as cost, duration, DPU-hours and Athena scan volume. Claude explains what a signal may mean and whether it appears worth acting on, monitoring or leaving alone. Compare expected savings with implementation effort, risk, maintenance and any recurring costs; a threshold crossing alone does not justify a change.
8. **Write the weekly dataset.** Store aggregate measurements and the evidence-based collector report in the configured Notion metrics database (`{{METRICS_DB}}`). This is the handoff dataset for DEA; DEA later organizes it into diagnostic databases, charts and a briefing.
9. **Report coverage and gaps.** State which inventory areas were checked, sampled or not measured, and why. Do not treat missing telemetry as a healthy result.

## Tools (swappable)

- Claude Code as the collector and first-pass analyst.
- Read-only cloud and query interfaces for the configured resource inventory.
- Notion through an integration connector as the weekly metrics store.

## Guardrails

- Read only resources declared in the configured inventory; use allowlisted read operations. A dedicated read-only role with explicit deny on writes is recommended.
- If authentication fails, stop and record only the error class. Never retry with other credentials.
- Fingerprint SQL in memory by replacing literals, retain only the detail needed for analysis, and discard raw SQL. Read only state names, event types and timestamps from execution histories.
- Store aggregates only. Do not write raw log lines, row data, personal identifiers or secrets to Notion.
- Respect configured budgets for jobs, logs, log sizes and query-history sampling. After two failed attempts, mark the check `Not measured` and continue.
- Delete temporary scratch files at the end of the run.

## Evidence and handoff

Label each claim as **Measured**, **Inferred**, **Hypothesis** or **Not measured**. Label calculations and estimates, include the method, and identify source limitations. Claude supplies the analyzed evidence; DEA structures it for review. Neither stage changes infrastructure or production data.

## Lesson learned

Parsing a very large event log inside the agent took over 20 minutes. A deterministic extractor now writes small per-run summaries for the agent to analyze. See [lessons learned](../../../lessons-learned.md).

## Files

[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml), and [`metrics_row.schema.yaml`](metrics_row.schema.yaml).
