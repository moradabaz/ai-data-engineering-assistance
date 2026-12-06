# Daily churn anomaly monitor

## Trigger

Scheduled on weekdays at 07:15 UTC in the current example. Configure the timezone and schedule for your environment.

## Tools

- Read-only query interface: `{{BI_QUERY_TOOL}}`
- Curated data model: `{{CHURN_MODEL}}`
- Report destination: `{{REPORT_DESTINATION}}`
- Team alert channel: `{{TEAM_CHAT}}` (Slack in the public example)
- Follow-up routine: [Churn anomaly investigation](../churn-anomaly-investigation/README.md)

## What it does

The routine checks whether records classified as churned in the current period have evidence of a valid paid subscription covering that period. It publishes a dated summary, triggers the follow-up investigation when it finds a possible false churn, and sends a clean or alert status. A query or pipeline failure is reported as a failed check, never as a clean result.

It uses read-only data access. It does not repair records, change pipeline configuration or write code.

## Files

- [`prompt.md`](prompt.md): portable routine prompt.
- [`config.example.yaml`](config.example.yaml): schedule, data and tool mappings.
