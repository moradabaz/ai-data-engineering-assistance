# AI Data Engineering Assistance

![AI Data Engineering Assistance: Claude, Grok, Notion, GitHub, Jira and AWS](assets/readme-cover.png)

This repository documents how I use AI in my day-to-day data engineering work, and provides reusable workflows, prompts and configuration templates that others can adapt to their own projects.

It has two aims: show the workflows I use, including where I make decisions, and make the useful parts easy to reuse with different tools and platforms. Tool names and environment-specific values in reusable examples should be supplied through configuration rather than copied from a company environment.

Sensitive company details are anonymized. Environment-specific values use `{{PLACEHOLDERS}}`; invented resource, role and dataset examples are explicitly fictitious. The repository avoids publishing operational counts, costs and savings.

## Agents

- **DEM (Data Engineering Manager):** a Grok agent that handles data requests and coordinates investigation and verification.
- **DEA (Data Engineering Assistant):** a Grok agent that supports its owner with work and personal routines, including technical research and data engineering assistance.
- **Claude:** the coding agent that investigates requests and, after the agreed safety gate passes, can change code, run tests and open a pull request.


## System overview

![Overview of the current AI workflows, showing the Grok agents DEM and DEA, Claude, Slack, Metabase, Notion, Jira, GitHub and AWS](assets/ai-workflow-overview.png)

*The diagram shows the current tool examples. Adapt integrations and access for your environment; the human owner retains final approval for merges and deployment.*

Context for every agent comes from versioned files: shared repository instructions and DEM's data-query scope contract.

## Current workflows

| Workflow | What it covers |
|---|---|
| [DEM request and investigation flow](workflows/data-manager/) | Grok's Data Engineering Manager handles intake, direct Metabase answers, Data Requests, Claude investigation, independent verification and follow-up. |
| [Event-driven failure response](workflows/data-manager/event-driven-failure-response/) | CloudWatch, dbt test and daily-build failure alerts reach DEM, which asks Claude to investigate and records the incident in a high-priority Data Request. |
| [DEA daily morning briefing](workflows/daily-routine/morning-engineering-briefing/) | At 08:30 daily, DEA checks Jira, linked branches/PRs, relevant Gmail and Claude's read-only Airflow/Step Functions status report. |
| [DEA weekly observability review](workflows/daily-routine/weekly-observability-briefing/) | Claude analyzes infrastructure telemetry; DEA organizes findings and prepares Monday's Engineering review. |
| [DEA technology radar](workflows/daily-routine/tooling-radar/) | DEA checks current-stack releases and relevant candidate technologies. |

See the [workflow index](workflows/README.md) for all routines and shared templates.

## Agent profiles and custom skills

| Resource | Purpose |
|---|---|
| [Claude agent profile](agents/claude/README.md) | Included routines, custom skills, tools, handoffs and safety boundaries for Claude |
| [Grok agent profiles](agents/grok/README.md) | Separate profiles for the Data Engineering Manager (DEM) and Data Engineering Assistant (DEA) |
| [Data Incident Playbook](skills/claude/data-incident-playbook/SKILL.md) | Reusable first checks for common data and pipeline incidents |
| [Data Bug Deep Investigation](skills/claude/data-bug-deep-investigation/SKILL.md) | Evidence-based root-cause analysis and scorecard preparation |
| [Source-to-Lakehouse ETL Planning](skills/claude/source-to-lakehouse-etl-planning/SKILL.md) | Repository-grounded plan for a new ETL from a relational source |
| [Data Engineering Manager (DEM) skills](skills/grok/data-eng-manager/README.md) | Request intake, analytics, incident triage, Jira tasks, handoffs and dbt conventions |
| [Data Engineering Assistant (DEA) skills](skills/grok/data-eng-assistant/README.md) | Observability analysis and the reusable PR-review reference |

Browse [skills by platform](skills/README.md). Examples in these resources are fictional. Use the Jinja placeholders in each config to adapt them. LLM Council is an external, advisory dependency of the deep-investigation skill.


## Workflows

| Group | Workflow | Trigger | Lead agent and tools | Key guardrails |
|---|---|---|---|---|
| Shared | [Repository agent context](workflows/shared/repo-agent-context/) | Loaded at each coding session | Coding agent and repository files | Targeted, surgical changes; never apply infrastructure |
| Data Manager | [Data-query scope contract](workflows/data-manager/data-query-scope-routing-contract/) | Each data question or investigation verification | DEM, semantic layer and Metabase | Approved models and read-only queries |
| Data Manager | [Request lifecycle](workflows/data-manager/data-request-lifecycle/) | Form, chat, or DEA alert | DEM, Slack, Metabase, Notion, Jira and GitHub | Direct answers stay in chat; investigation work is tracked |
| Data Manager | [Triage and verification](workflows/data-manager/triage-investigation-verification/) | An unresolved Data Request | DEM and Claude | Score at most 40, no critical blocker, agent agreement; human merges/deploys |
| Data Manager | [Event-driven failure response](workflows/data-manager/event-driven-failure-response/) | CloudWatch webhook, dbt test failure or daily build failure | DEM, Claude and the Data Request tracker | Read-only diagnosis; trivial fixes still require the agreed score gate and engineer review; multiple options follow normal triage |
| Daily routine | [Morning engineering briefing](workflows/daily-routine/morning-engineering-briefing/) | Daily at 08:30 | DEA; Jira, GitHub, Gmail; Claude checks Airflow and Step Functions | Read-only; missing sources are reported, not treated as healthy |
| Daily routine | [Weekly observability collection](workflows/daily-routine/weekly-observability-collector/) | Weekly | DEA triggers Claude; AWS telemetry and aggregate store | Read-only allowlist; aggregates only |
| Daily routine | [Weekly observability briefing](workflows/daily-routine/weekly-observability-briefing/) | Weekly after collection; Monday team review | DEA, notes tool, calendar and chat | No automatic Data Requests; owner decides follow-up |
| Daily routine | [Technology radar](workflows/daily-routine/tooling-radar/) | Twice a week | DEA and web research | Sourced suggestions only; no automatic adoption |

More: [architecture](docs/architecture.md), [guardrails](guardrails.md), [lessons learned](lessons-learned.md).

## Tools (all swappable)

| Role | What I use | Alternatives |
|---|---|---|
| Coding agent | Claude Code | Cursor agents, Codex, Aider |
| Assistant / scheduled agent | An agent platform with routines and MCP connectors | Any scheduler plus an LLM API |
| Agent-tool protocol | MCP (notes tool, git hosting) | Native APIs |
| Notes tool | Notion | Confluence, Coda, a database |
| Task and issue tracker | Jira | Linear, GitHub Issues |
| Email | Gmail (read-only in the morning briefing) | Outlook, another approved mail connector |
| Orchestration monitoring | Airflow and AWS Step Functions through Claude's read-only routine | Other orchestrators and workflow engines |
| Warehouse stack | Object storage, Iceberg, serverless Spark, Athena, dbt | Snowflake, BigQuery, Databricks, Trino |
| IaC | Terraform | Pulumi, CDK |
| Calendar | A calendar service | Google Calendar, Outlook Calendar |

## Honest framing

- These are automations on a real platform, not a customer-facing LLM product.
- Claude can modify repository code and open a PR only when DEM and Claude agree on the scorecard, the score is at most 40 and no critical blocker applies. Agents never change infrastructure or production directly, merge or deploy.
- Data-platform access is read-only through allowlisted queries. A dedicated read-only role is the recommended setup.
- Examples are fictional; operational counts, costs and savings are not published.

## License

MIT, see [LICENSE](LICENSE).
