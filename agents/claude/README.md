# Claude agent profile

This profile describes the Claude routines and custom skills included in this repository. Company-specific systems, datasets, identities and infrastructure values are represented by Jinja placeholders or clearly fictional examples.

In this profile, **Data Engineering Manager (DEM)** and **Data Engineering Assistant (DEA)** are separate Grok agents; Claude is the coding agent described here.

## Role

Claude investigates data issues and development requests, prepares evidence-based recommendations and, after the safety gate below passes, implements repository changes in a separate coding session. It does not merge pull requests or deploy to production.

## Included routines

| Routine | Trigger | Responsibility | Output |
|---|---|---|---|
| [Airflow and Step Functions health check](routines/orchestration-health-check/README.md) | Triggered daily by DEA at 08:30 | Reads recent Airflow DAG and AWS Step Functions execution status, compares duration against each workflow's configured baseline, and marks missing evidence. | Structured read-only health summary for DEA's morning briefing; never starts, retries or changes a run. |
| [Event-driven failure investigation](routines/event-driven-failure-investigation/README.md) | Started by DEM after a CloudWatch, dbt test or daily-build failure alert | Investigates the reported failure using the configured read-only operational sources, separates evidence from hypotheses and recommends next checks or a fix. | Findings and candidate options for a high-priority Data Request; implementation happens only through the existing score-gated coding handoff. |
| [Daily churn anomaly monitor](routines/daily-churn-anomaly-monitor/README.md) | Weekdays at `{{DAILY_CHECK_TIME}}` | Checks the current period for likely false churn signals using read-only evidence | Dated report and a concise status alert; starts the follow-up investigation when an anomaly is found |
| [Churn anomaly investigation](routines/churn-anomaly-investigation/README.md) | On demand, started by the daily monitor | Investigates flagged cases, traces the data path and ranks evidence-backed causes | Findings, confidence, remediation plan and a concise alert; no code or data changes |
| [Data Issue Investigation](../../workflows/data-manager/triage-investigation-verification/prompt-investigation.md) | DEM routes an unresolved error or discrepancy | Investigates the reported issue and prepares findings, a fix score and a proposed plan | Data Request update and handoff to DEM for independent verification |
| [Data Request Feasibility Review](../../workflows/data-manager/triage-investigation-verification/prompt-investigation.md) | DEM routes other requests that need investigation | Checks whether a proposed data asset or development is feasible and prepares options | Feasibility scorecard, risks and a proposed plan |

The two Data Request routines and their coordination with DEM are documented in the [triage, investigation and verification workflow](../../workflows/data-manager/triage-investigation-verification/README.md). The feasibility score measures readiness (higher is more ready). The fix score measures implementation difficulty and risk (lower is safer). They are different scales; do not use the feasibility score as permission to write code.

## Included custom skills

| Skill | When it is useful | Result |
|---|---|---|
| [Data Incident Playbook](../../skills/claude/data-incident-playbook/SKILL.md) | A reported symptom resembles a known data, pipeline or cost pattern | Focused first checks and a reusable diagnosis pattern |
| [Data Bug Deep Investigation](../../skills/claude/data-bug-deep-investigation/SKILL.md) | The issue crosses data layers or the first hypothesis does not explain the evidence | Root-cause report, risk assessment, fix score and proposed plan |
| [Source-to-Lakehouse ETL Planning](../../skills/claude/source-to-lakehouse-etl-planning/SKILL.md) | Separately invoked to plan a new relational-source ETL | A repository-grounded implementation plan; code is created in a separate session |

The LLM Council is an external dependency used as an advisory perspective during deep investigations. Its views and dissent are recorded, but it does not set the score, override blockers or decide whether code may be written.

## Data Request handoff and safety gate

1. DEM routes an eligible Data Request to the appropriate investigation routine.
2. Claude records evidence, uncertainties, the relevant scorecard and a proposed implementation plan when a change may be needed.
3. The LLM Council may provide another perspective. DEM then independently checks factual claims through the approved read-only BI interface and records agreements, disagreements and missed context.
4. If Claude and DEM agree on the evidence and plan, the agreed **fix score is 40 or lower**, and no critical blocker applies, DEM starts a fresh Claude coding session with that handoff.
5. That session may create a request-linked branch, modify repository code, run relevant tests and open a PR. It stops before merge or deployment.
6. If the score is above 40, a critical blocker applies or Claude and DEM disagree, coding stops and DEM presents the debate, evidence and options to the human decision-maker.

The human has the final say. Claude never merges, deploys or makes direct production or infrastructure changes. A merged PR is not considered deployed until the configured CI/CD system reports a successful production deployment.

## Tools and access

| Purpose | Current example | Reusable setting |
|---|---|---|
| Request record and shared handoff | Notion | `{{REQUEST_TRACKER}}` |
| Independent data checks by DEM | Metabase semantic layer | `{{BI_QUERY_TOOL}}` |
| Code and documentation | Git repository | `{{CODE_REPOSITORY}}` |
| Read-only data-platform inspection | SQL and cloud metadata interfaces | `{{READ_ONLY_DATA_INTERFACES}}` |
| Additional model perspectives | LLM Council project | `{{LLM_COUNCIL_ADAPTER}}` |
| Human-facing alerts | Slack as a privacy-preserving example | `{{TEAM_CHAT}}` |

All data-platform and production access is read-only. Repository write access is limited to the separate coding session after the safety gate passes. Store credentials outside prompts, reports and repository files.

## Scope and privacy

- The public templates do not contain real account, company, table, database, repository, cloud-resource, user, trigger or credential identifiers.
- Examples in the skills and prompts are fictitious. Replace environment-specific values through configuration.
- Metabase Dashboard Builder is outside the scope of this profile.
- Downloaded account or plugin skills are not included. LLM Council is referenced only as an external dependency.
