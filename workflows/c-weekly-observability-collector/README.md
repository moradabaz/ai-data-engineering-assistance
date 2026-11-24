# C. Weekly observability collector

## Problem
Jobs that fail silently, cost creep, slow pipelines and degrading tables (small files, unexpired snapshots) were found late, usually when someone complained about a number. Checking the cloud console by hand "when I suspected something" did not scale.

## Trigger
Weekly schedule (`{{COLLECTOR_CRON}}`), before the weekly analysis (workflow D).

## Tools (swappable)
- Claude Code as the collector agent
- Cloud CLI (read-only) for jobs, query history, streams, storage, functions, builds, pipelines and schedules
- Notes tool through MCP (Notion here) as the metrics store

## What it does
1. Builds the in-scope inventory from the IaC directory on the default branch (read with `git show` / `ls-tree`, no checkout). Resolves names from variables; unresolved names are skipped and reported once.
2. Reads, for declared resources only: job runs (count, failures, duration, DPU-seconds), query history samples (bytes scanned, runtime, fingerprint, role), stream throughput and freshness, storage size and growth, function and build errors, pipeline executions and durations.
3. Writes one aggregate row per resource and week to `{{METRICS_DB}}`, with the evidence level of each figure.

## Guardrails
- Read-only access through allowlisted read commands (describe, get, list, SELECT on table metadata). A dedicated read-only role with explicit deny on writes is recommended.
- If authentication fails, stop and record only the error class. Never retry with other credentials.
- SQL is fingerprinted in memory (literals replaced, table names kept, max 300 chars) and discarded. Only state names, event types and timestamps are read from execution histories.
- Aggregates only. No raw log lines, row data or identifiers in the notes tool.
- Budgets: max jobs per run, logs per job, log size, query-history sampling minutes. A step failing twice is recorded as Not measured.
- Scratch folder deleted at the end of the run.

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
