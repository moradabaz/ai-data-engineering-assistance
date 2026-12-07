# AI Data Engineering Assistance

![AI Data Engineering Assistance: Claude, Grok, Notion, GitHub, Jira and AWS](assets/readme-cover.png)

This repository documents how I use AI in my day-to-day data engineering work, and provides reusable workflows, prompts and configuration templates that others can adapt to their own projects.

It has two aims: show the workflows I use, including where I make decisions, and make the useful parts easy to reuse with different tools and platforms. Tool names and environment-specific values in reusable examples should be supplied through configuration rather than copied from a company environment.

Sensitive company details are anonymized. Environment-specific values use `{{PLACEHOLDERS}}`; invented resource, role and dataset examples are explicitly fictitious. The repository avoids publishing operational counts, costs and savings.

## Agents

- **DEM (Data Engineering Manager):** a Grok agent that handles data requests and coordinates investigation and verification.
- **DEA (Data Engineering Assistant):** a Grok agent that supports its owner with work and personal routines, including technical research and data engineering assistance.
- **Claude:** the coding agent that investigates requests and, after the agreed safety gate passes, can change code, run tests and open a pull request.

## Current workflows

| Workflow | What it covers |
|---|---|
| [Data request lifecycle with the Data Engineering Manager (DEM)](workflows/dem-request-lifecycle/) | How the Data Engineering Manager (DEM) receives requests, answers directly when it can, investigates with a coding agent, and follows approved changes through deployment and user confirmation. Includes an adaptable Jinja configuration example. |
| [Weekly observability collection and team review](workflows/d-weekly-analysis-and-briefing/) | How Claude analyzes infrastructure telemetry, DEA organizes the findings and prepares the Monday review with the Engineering team. |
| [Tool and technology radar](workflows/g-tooling-radar/) | How DEA checks current-stack releases and relevant candidate technologies. |
| [Triage, investigation and verification](workflows/e-triage-investigation-verification-loop/) | How the Data Engineering Manager (DEM) routes unresolved requests to the right coding-agent routine, independently verifies the findings, applies the agreed safety score and tracks an approved PR through deployment. |

The workflow index below includes active routines and reusable operating contracts. Each folder describes which values must be adapted before use.

## Agent profiles and custom skills

| Resource | Purpose |
|---|---|
| [Claude agent profile](agents/claude/README.md) | Included routines, custom skills, tools, handoffs and safety boundaries for Claude |
| [Grok agent profiles](agents/grok/README.md) | Separate profiles for the Data Engineering Manager (DEM) and Data Engineering Assistant (DEA) |
| [Data Incident Playbook](skills/claude/data-incident-playbook/SKILL.md) | Reusable first checks for common data and pipeline incidents |
| [Data Bug Deep Investigation](skills/claude/data-bug-deep-investigation/SKILL.md) | Evidence-based root-cause analysis and scorecard preparation |
| [Source-to-Lakehouse ETL Planning](skills/claude/source-to-lakehouse-etl-planning/SKILL.md) | Repository-grounded plan for a new ETL from a relational source |
| [Data Engineering PR Review skill](skills/grok/data-engineering-pr-review/SKILL.md) | Reusable three-level review reference; no current workflow invokes it |
| [Lakehouse Observability Analysis](skills/grok/lakehouse-observability-analysis/SKILL.md) | Evidence-based review of configured metrics, reliability and performance risks |
| [Data Request triage](skills/grok/data-requests/SKILL.md) | Decide when DEM should answer directly, ask for context or track and route a request |
| [Jira task management](skills/grok/jira-task-management/SKILL.md) | Manage approved engineering issues in a configurable Jira project |
| [Agent handoff](skills/grok/agent-handoff/SKILL.md) | Delegate to another agent while preserving human approval boundaries |
| [dbt docs before queries](skills/grok/dbt-docs-first-query/SKILL.md) | Check metric definitions and model documentation before querying |
| [Governed metrics lookup](skills/grok/governed-metrics-lookup/SKILL.md) | Select the governed source, scope, filters, units and freshness |
| [KPI numbers with sources](skills/grok/kpi-numbers-with-source/SKILL.md) | Return numbers with definitions and traceable sources |
| [KPI drop or spike investigation](skills/grok/kpi-drop-or-spike-investigation/SKILL.md) | Investigate metric changes using segments, releases and tracking evidence |
| [dbt model conventions](skills/grok/dbt-model-conventions/SKILL.md) | Follow project-specific dbt modeling and test conventions |
| [Data Incident Playbook](skills/grok/data-incident-playbook/SKILL.md) | Triage data incidents using evidence and modular diagnostic references; examples are fictional |

Browse [skills by platform](skills/README.md). Examples in these resources are fictional. Use the Jinja placeholders in each config to adapt them. LLM Council is an external, advisory dependency of the deep-investigation skill.

## System overview

![Overview of the current AI workflows, showing the Grok agents DEM and DEA, Claude, Slack, Metabase, Notion, Jira, GitHub and AWS](assets/ai-workflow-overview.png)

*The diagram shows the current tool examples. Adapt integrations and access for your environment; the human owner retains final approval for merges and deployment.*

Context for every agent comes from versioned files: per-folder agent instructions (workflow A) and a scope and routing contract for the warehouse (workflow B).

## Workflows

| # | Workflow | Trigger | Tools (swappable) | Key guardrails | Outcome |
|---|---|---|---|---|---|
| A | [Repo agent context](workflows/a-repo-agent-context/) | Loaded by every coding session | Claude Code / Cursor / any agent that reads `AGENTS.md`-style files | Lineage first, surgical changes, never apply infra | Same conventions applied in every agent session |
| B | [Data query scope and routing contract](workflows/b-agent-scope-routing-contract/) | Data Engineering Manager (DEM) consults it for each data question and workflow E verification | Versioned YAML, user-context source, Metabase / semantic layer | Approved models only, read-only queries, clarify ambiguity, include freshness | DEM routes questions by intent and verified role/team context without exposing internal names |
| C | [Weekly observability collector](workflows/c-weekly-observability-collector/) | Weekly schedule | Claude Code, cloud CLI, notes tool via MCP | Read-only allowlisted commands, aggregates only, scope from IaC | Maintains a comparable weekly view and surfaces telemetry coverage gaps |
| D | [Weekly analysis and briefing](workflows/d-weekly-analysis-and-briefing/) | Weekly, after C | Data Engineering Assistant (DEA), notes tool, calendar, chat | One briefing updated in place, diagnostics, charts, Monday team review | Turns findings into a prioritized team review and owner-led follow-up decisions |
| E | [Triage, investigation and verification loop](workflows/e-triage-investigation-verification-loop/) | New data request or urgent alert | Triage agent, coding-agent routine, notes tool | Two independent scores, human approval before any change | Helps identify implementation risks for human review before a change proceeds |
| G | [Tool and technology radar](workflows/g-tooling-radar/) | Twice a week | Data Engineering Assistant (DEA), web search | Current-stack updates and candidate technologies; suggestions only | Skips runs with nothing relevant |

More: [architecture](docs/architecture.md), [guardrails](guardrails.md), [lessons learned](lessons-learned.md).

## Tools (all swappable)

| Role | What I use | Alternatives |
|---|---|---|
| Coding agent | Claude Code | Cursor agents, Codex, Aider |
| Assistant / scheduled agent | An agent platform with routines and MCP connectors | Any scheduler plus an LLM API |
| Agent-tool protocol | MCP (notes tool, git hosting) | Native APIs |
| Notes tool | Notion | Confluence, Coda, a database |
| Task and issue tracker | Jira | Linear, GitHub Issues |
| Warehouse stack | Object storage, Iceberg, serverless Spark, Athena, dbt | Snowflake, BigQuery, Databricks, Trino |
| IaC | Terraform | Pulumi, CDK |
| Calendar | A calendar service | Google Calendar, Outlook Calendar |

## Honest framing

- These are automations on a real platform, not a customer-facing LLM product.
- Agents can modify repository code and open a PR only when workflow E's agreed score gate passes. They never change infrastructure or production directly, merge or deploy.
- Data-platform access is read-only through allowlisted queries. A dedicated read-only role is the recommended setup.
- Examples are fictional; operational counts, costs and savings are not published.

## License

MIT, see [LICENSE](LICENSE).
