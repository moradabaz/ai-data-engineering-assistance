# Airflow and Step Functions health check

## Trigger

DEA starts this read-only routine as part of its daily 08:30 morning briefing. It may also be run on demand through the configured trigger.

## Purpose

Check recent Airflow DAG runs and AWS Step Functions executions for failures, missing expected runs and durations that are unusual for that same DAG or state machine. Return a structured summary to DEA; do not send a separate briefing to the team.

## Access and sources

- Airflow run status and duration through the configured read-only metadata/API connection.
- AWS Step Functions execution status and duration through the configured read-only AWS profile and resource allowlist.
- Optional run-history or log summaries only when explicitly configured and authorized.

## Safety

The routine observes and reports. It does not trigger, retry, stop, redrive, clear or edit DAGs or state machine executions; it does not change schedules, permissions, infrastructure or production data. If a source is unavailable, report it as **Not measured**.

## Files

- [`prompt.md`](prompt.md): routine instructions.
- [`config.example.yaml`](config.example.yaml): access profile, resource scope, lookback and comparison settings.
