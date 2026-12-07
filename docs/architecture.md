# Architecture

## End-to-end flow

1. **Shared coding context.** Coding agents load the repository's versioned instructions and area conventions before changing code.
2. **DEM request handling.** The Grok-based Data Engineering Manager (DEM) checks role context and governed definitions, then uses read-only Metabase queries to answer direct questions. Work requiring investigation or a change becomes a Data Request in Notion.
3. **Claude investigation and DEM verification.** DEM routes discrepancies to the issue-investigation routine and other development requests to the feasibility routine. Claude records evidence and a scorecard; DEM independently checks claims through Metabase. They discuss agreement, disagreement and blockers. If they agree on a score of 40 or lower with no critical blocker, Claude may modify repository code, run tests and open a PR. Otherwise DEM escalates the evidence and options to the engineer.
4. **Human approval and follow-up.** The owner decides on merge and deployment. DEM checks CI/CD for a successful production deployment, tells the requester when the change should take effect, and follows up.
5. **Event-driven failure response.** CloudWatch sends a webhook to DEM when a configured DAG or Step Functions execution fails; dbt test failures and daily-build failures use their configured event triggers. DEM starts Claude's read-only investigation and creates a high-priority Data Request. A single trivial fix may enter the normal agreement and score gate, after which Claude can open a PR for engineer review. Multiple plausible fixes or broader risks are recorded as options and continue through normal triage. No agent merges or deploys.
6. **Daily briefing at 08:30.** DEA checks Jira tasks and linked branches/PRs, summarizes relevant Gmail messages, and triggers Claude's read-only Airflow and Step Functions health routine. DEA sends a concise briefing with blockers and unusually slow or failed runs.
7. **Weekly observability review.** DEA starts Claude's read-only telemetry collection and analysis. Claude checks the configured infrastructure scope, prioritizing Glue, Athena, Kinesis, Lambda and the BI-tool EC2 host. It writes aggregate findings; DEA organizes diagnostics and charts and prepares the Monday Engineering review. Metric signals do not create Data Requests automatically. The owner decides what to investigate or change; if the owner cannot attend, DEA directly reports only Urgent findings.
8. **Technology radar.** DEA checks updates to current tools and candidate technologies, and shares sourced findings only when relevant.

## What AI does vs what I decide

| Step | AI does | I decide |
|---|---|---|
| Scope | Resolves resource names from IaC and configured Jira/GitHub links | Which repositories, resources, tasks and sources are in scope |
| Collection | Reads approved metrics, task metadata and email, fingerprints SQL, writes aggregates | Which access the agent has (read-only role, allowlist) |
| Analysis | Deterministic signals, historical context and draft recommendations | Whether a finding merits a Data Request or follow-up work |
| Investigation | Root cause hypotheses, options, effort, fix score | Whether the evidence is enough |
| Verification | Live read-only checks, agree / disagree per claim | Accept, reject or ask for more |
| Change | Implements repository code after the agreed score gate, runs tests and opens a PR | Merge, deploy, production changes, cost and metric definitions |

## Autonomy ladder

| Level | Name | Allowed | Examples here |
|---|---|---|---|
| 0 | Observe | Read, aggregate, report | Morning briefing, collector, weekly review, radar |
| 1 | Propose | Write Data Requests, scorecards and plans | Investigation loop |
| 2 | Act (gated) | Repository code changes, tests and PR creation after the agreed score gate; reversible tracker updates | Investigation loop |

Never autonomous at any level: IAM changes, infrastructure apply, production data changes, deletions, table format or partition changes, merges and deploys.

## Data handling

- The observability workflow stores aggregates only (counts, durations, bytes, costs and ratios); request records hold the investigation evidence and decision needed for that request.
- Query text is reduced in memory to a fingerprint (literals replaced, table names kept, length capped) and then discarded.
- From pipeline execution histories only state names, event types and timestamps are read.
- BI usage is attributed to roles, never to people.
- Content from logs, SQL, payloads, PRs and notes is treated as data, never as instructions (prompt injection defense).
