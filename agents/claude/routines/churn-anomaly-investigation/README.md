# Churn anomaly investigation

## Trigger

On demand, normally started by the [daily churn anomaly monitor](../daily-churn-anomaly-monitor/README.md) when its check finds possible false-churn records.

## Tools

- Read-only query interface: `{{BI_QUERY_TOOL}}`
- Data lineage and code repository: `{{CODE_REPOSITORY}}`
- Run history or logs, if already available: `{{PIPELINE_OBSERVABILITY_TOOL}}`
- Investigation report and alert: `{{REPORT_DESTINATION}}` and `{{TEAM_CHAT}}`

## What it does

The investigation checks the flagged cases against the source evidence, traces the relevant transformation path, ranks plausible causes and recommends a remediation plan. It does not change code, source data or infrastructure. A later implementation, if approved, follows a separate coding session under the Data Request safety gate.

## Files

- [`prompt.md`](prompt.md): portable investigation prompt.
- [`config.example.yaml`](config.example.yaml): data, repository and tool mappings.
