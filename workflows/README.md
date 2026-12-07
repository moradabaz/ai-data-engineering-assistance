# Workflows

The workflows are organized by the agent that owns the work. Reusable coding-session context is kept under `shared` because it applies across agents.

## Data Manager

DEM is the Data Engineering Manager, a Grok agent. It answers data questions when read-only evidence is conclusive and coordinates tracked investigation otherwise.

- [Data-query scope contract](data-manager/data-query-scope-routing-contract/README.md): approved models, metric definitions, freshness and query boundaries.
- [Data Request lifecycle](data-manager/data-request-lifecycle/README.md): request intake, direct answers, tracking, deployment confirmation and requester follow-up.
- [Triage, investigation and verification](data-manager/triage-investigation-verification/README.md): Claude's investigation, DEM's independent checks and the shared score gate.
- [Event-driven failure response](data-manager/event-driven-failure-response/README.md): CloudWatch, dbt test and daily-build failures trigger Claude investigation and a high-priority Data Request.

## Daily routines

DEA is the Data Engineering Assistant, a Grok agent. Its scheduled routines prepare concise updates for its owner and the Engineering team.

- [Morning engineering briefing](daily-routine/morning-engineering-briefing/README.md): daily at **08:30**; Jira, linked branches/PRs, relevant Gmail and Claude's read-only Airflow/Step Functions check.
- [Weekly observability collection](daily-routine/weekly-observability-collector/README.md): DEA triggers Claude to collect and analyze configured telemetry.
- [Weekly observability briefing](daily-routine/weekly-observability-briefing/README.md): DEA organizes diagnostics, charts and the Monday team review.
- [Tool and technology radar](daily-routine/tooling-radar/README.md): sourced updates on current tools and candidate technologies.

## Shared

- [Repository agent context](shared/repo-agent-context/README.md): instructions and repository-map guidance for coding agents across sessions.
