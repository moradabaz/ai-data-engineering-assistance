# C. Weekly observability collector

## Problem
Jobs that fail silently, cost creep, slow pipelines and degrading tables (small files, unexpired snapshots) were found late, usually when someone complained about a number. Checking the cloud console by hand "when I suspected something" did not scale.

## Trigger
The Data Engineering Assistant (DEA) starts the Claude collector on the configured weekly schedule (`{{COLLECTOR_CRON}}`), before its analysis in workflow D.

## Tools (swappable)
- Claude Code as the collector agent
- Cloud CLI (read-only) for jobs, query history, streams, storage, functions, builds, pipelines and schedules
- Notes tool through MCP (Notion here) as the metrics store

## What it does
1. Builds the in-scope inventory from the IaC directory on the default branch (read with `git show` / `ls-tree`, no checkout). Resolves names from variables; unresolved names are skipped and reported once.
2. Reads, for declared resources only, the configured cloud logs and metrics for Glue and Spark jobs, Spark UI stages, Athena queries, Lambda functions, Kinesis streams, storage, builds and orchestration. The report covers runtime, cost, data traffic, cluster behavior, failures and scan patterns.
3. Writes aggregate weekly measurements and a concise collector report to `{{METRICS_DB}}`. The report labels evidence and highlights patterns for DEA to organize, chart and prioritize in workflow D.

## Guardrails
- Read-only access through allowlisted read commands (describe, get, list, SELECT on table metadata). A dedicated read-only role with explicit deny on writes is recommended.
- If authentication fails, stop and record only the error class. Never retry with other credentials.
- SQL is fingerprinted in memory (literals replaced, table names kept, max 300 chars) and discarded. Only state names, event types and timestamps are read from execution histories.
- Aggregates only. No raw log lines, row data or identifiers in the notes tool.
- Budgets: max jobs per run, logs per job, log size, query-history sampling minutes. A step failing twice is recorded as Not measured.
- Scratch folder deleted at the end of the run.

## Handoff to DEA
- DEA reads the collector report and aggregate rows, updates the diagnostic records and charts, and prepares the weekly infrastructure review.
- The collector supplies evidence; DEA organizes findings and prepares decision points. Neither stage applies infrastructure changes.

## Verification
- Every value is labelled Measured, Inferred, Hypothesis or Not measured.
- The analysis step (D) alerts if no rows were written for the expected week.
- Each resource is compared only with its own baseline.

## Real failure and fix
Parsing a 142 MB event log inside the agent took over 20 minutes. Fix: a deterministic extractor writes small per-run summaries and the agent reads those. See [lessons learned](../../lessons-learned.md).

## Impact
A weekly, traceable baseline over 2,000+ job runs across 100+ declared jobs, which made the improvements in workflow D measurable.

## Files
[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml), [`metrics_row.schema.yaml`](metrics_row.schema.yaml)
