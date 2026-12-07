# AI Data Engineering Assistance

This repository documents how I use AI in my day-to-day data engineering work, and provides reusable workflows, prompts and configuration templates that others can adapt to their own projects.

It has two aims: show the workflows I use, including where I make decisions, and make the useful parts easy to reuse with different tools and platforms. Tool names and environment-specific values in reusable examples should be supplied through configuration rather than copied from a company environment.

Everything here is anonymized and portable. Company names, resource names, identifiers and figures were removed or replaced with `{{PLACEHOLDERS}}`, so each workflow can be adapted to any team with a similar stack. Impact is reported only as rounded, relative numbers.

## Agent names

- **Data Engineering Manager (DEM):** handles data requests and coordinates investigation and verification.
- **Data Engineering Assistant (DEA):** supports its owner with work and personal routines, including technical research and data engineering assistance.

## Current workflows

| Workflow | What it covers |
|---|---|
| [Data request lifecycle with the Data Engineering Manager (DEM)](workflows/dem-request-lifecycle/) | How the Data Engineering Manager (DEM) receives requests, answers directly when it can, investigates with a coding agent, and follows approved changes through deployment and user confirmation. Includes an adaptable Jinja configuration example. |
| [Triage, investigation and verification](workflows/e-triage-investigation-verification-loop/) | How the Data Engineering Manager (DEM) routes unresolved requests to the right coding-agent routine, independently verifies the findings, applies the agreed safety score and tracks an approved PR through deployment. |

The other existing workflow folders are being reviewed and generalized. Their current contents may still describe a particular environment.

## Agent profiles and custom skills

| Resource | Purpose |
|---|---|
| [Claude agent profile](agents/claude/README.md) | Included routines, custom skills, tools, handoffs and safety boundaries for Claude |
| [Grok agent profiles](agents/grok/README.md) | Separate profiles for the Data Engineering Manager (DEM) and Data Engineering Assistant (DEA) |
| [Data Incident Playbook](skills/claude/data-incident-playbook/SKILL.md) | Reusable first checks for common data and pipeline incidents |
| [Data Bug Deep Investigation](skills/claude/data-bug-deep-investigation/SKILL.md) | Evidence-based root-cause analysis and scorecard preparation |
| [Source-to-Lakehouse ETL Planning](skills/claude/source-to-lakehouse-etl-planning/SKILL.md) | Repository-grounded plan for a new ETL from a relational source |
| [Data Engineering PR Review](skills/grok/data-engineering-pr-review/SKILL.md) | Three-level code, correctness and historical performance-risk review |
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

```mermaid
flowchart LR
  subgraph Sources["Data platform (read-only for agents)"]
    IAC["IaC repo<br/>(Terraform)"]
    CLOUD["Cloud APIs<br/>(jobs, queries, streams,<br/>storage, pipelines)"]
    WH["Warehouse<br/>(curated marts)"]
    GIT["Git hosting<br/>(PR events)"]
  end

  subgraph Agents["AI agents"]
    COL["C. Observability collector<br/>(coding agent, weekly)"]
    ANA["D. Analysis and briefing<br/>(assistant agent, weekly)"]
    DEM["Data Engineering Manager (DEM)<br/>request triage and verification"]
    INV["E. Issue investigation or feasibility<br/>(coding-agent routine)"]
    PRR["F. PR reviewer<br/>(event-driven)"]
    RAD["G. Tooling radar<br/>(twice a week)"]
  end

  subgraph Notes["Notes tool (system of record)"]
    MET["Weekly raw metrics DB"]
    BRF["Infra briefing page"]
    REQ["Data requests DB"]
    ESC["Escalation / decision DB"]
  end

  HUMAN(("Data engineer<br/>(decides)"))

  IAC -->|scope inventory| COL
  CLOUD -->|describe/get/list, SELECT| COL
  ANA -->|starts weekly collection| COL
  COL -->|aggregates only| MET
  MET --> ANA
  ANA -->|briefing and charts| BRF
  ANA -->|urgent alert, deduplicated| REQ
  REQ --> DEM
  DEM -->|route after scheduled check| INV
  INV -->|findings; completion trigger| DEM
  DEM -->|read-only verification| WH
  DEM -->|joint scorecard and progress| REQ
  DEM -->|disagreement, score above 40, or blocker| ESC
  INV -->|after score gate: code, tests, PR| GIT
  GIT -->|deployment status| DEM
  ESC --> HUMAN
  GIT -->|PR opened / pushed| PRR
  PRR -->|comment-only review| GIT
  RAD -->|short brief| HUMAN
  ANA -->|Monday review meeting| HUMAN
  ANA -->|chat summary| HUMAN
  HUMAN -->|approve merge / deploy| GIT
```

Context for every agent comes from versioned files: per-folder agent instructions (workflow A) and a scope and routing contract for the warehouse (workflow B). The team rules for agents that write code are in workflow H.

## Workflows

| # | Workflow | Trigger | Tools (swappable) | Key guardrails | Impact (rounded, relative) |
|---|---|---|---|---|---|
| A | [Repo agent context](workflows/a-repo-agent-context/) | Loaded by every coding session | Claude Code / Cursor / any agent that reads `AGENTS.md`-style files | Lineage first, surgical changes, never apply infra | Same conventions applied in every agent session |
| B | [Data query scope and routing contract](workflows/b-agent-scope-routing-contract/) | Data Engineering Manager (DEM) consults it for each data question and workflow E verification | Versioned YAML, user-context source, Metabase / semantic layer | Approved models only, read-only queries, clarify ambiguity, include freshness | DEM routes questions by intent and verified role/team context without exposing internal names |
| C | [Weekly observability collector](workflows/c-weekly-observability-collector/) | Weekly schedule | Claude Code, cloud CLI, notes tool via MCP | Read-only allowlisted commands, aggregates only, scope from IaC | Weekly baseline over 2,000+ job runs |
| D | [Weekly analysis and briefing](workflows/d-weekly-analysis-and-briefing/) | Weekly, after C | Data Engineering Assistant (DEA), notes tool, calendar, chat | One briefing updated in place, charts, deduplicated tickets, Monday review meeting | Failures on one pipeline went from 5 to 0; about 50% fewer DPU-hours on another after a schedule change it proposed and verified |
| E | [Triage, investigation and verification loop](workflows/e-triage-investigation-verification-loop/) | New data request or urgent alert | Triage agent, coding-agent routine, notes tool | Two independent scores, human approval before any change | Caught a small-file risk before a production change |
| F | [PR reviewer](workflows/f-pr-reviewer/) | PR opened, new commits, replies | Git hosting events, assistant agent | Comment-only, signed, ignores its own comments | 8+ PRs reviewed so far |
| G | [Tool and technology radar](workflows/g-tooling-radar/) | Twice a week | Data Engineering Assistant (DEA), web search | Current-stack updates and candidate technologies; suggestions only | Skips runs with nothing relevant |
| H | [Agent team operating model](workflows/h-agent-team-operating-model/) | Every agent-written change | Coding agent, review bot, task board | Plan review, bot review clean, human review, single approver merges | Agent PRs follow one auditable path |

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
| Review bot | Cursor Bugbot or similar | Any PR review bot |

## Honest framing

- These are automations on a real platform, not a customer-facing LLM product.
- Agents can modify repository code and open a PR only when workflow E's agreed score gate passes. They never change infrastructure or production directly, merge or deploy.
- Data-platform access is read-only through allowlisted queries. A dedicated read-only role is the recommended setup.
- Numbers are rounded and relative on purpose.

## License

MIT, see [LICENSE](LICENSE).
