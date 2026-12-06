# AI Data Engineering Assistance

This repository documents how I use AI in my day-to-day data engineering work, and provides reusable workflows, prompts and configuration templates that others can adapt to their own projects.

It has two aims: show the workflows I use, including where I make decisions, and make the useful parts easy to reuse with different tools and platforms. Tool names and environment-specific values in reusable examples should be supplied through configuration rather than copied from a company environment.

Everything here is anonymized and portable. Company names, resource names, identifiers and figures were removed or replaced with `{{PLACEHOLDERS}}`, so each workflow can be adapted to any team with a similar stack. Impact is reported only as rounded, relative numbers.

## Current workflows

| Workflow | What it covers |
|---|---|
| [Data request lifecycle with DEM](workflows/dem-request-lifecycle/) | How DEM receives requests, answers directly when it can, investigates with a coding agent, and follows approved changes through deployment and user confirmation. Includes an adaptable Jinja configuration example. |

The other existing workflow folders are being reviewed and generalized. Their current contents may still describe a particular environment.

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
    INV["E. Investigation routine<br/>(coding agent)"]
    VER["E. Verifier / triage agent<br/>(live read-only data)"]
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
  COL -->|aggregates only| MET
  MET --> ANA
  ANA -->|update in place| BRF
  ANA -->|urgent alert, deduplicated| REQ
  REQ --> INV
  INV -->|scorecard + fix score| REQ
  WH -->|read-only checks| VER
  REQ --> VER
  VER -->|verdict + second score| ESC
  ESC --> HUMAN
  GIT -->|PR opened / pushed| PRR
  PRR -->|comment-only review| GIT
  RAD -->|short brief| HUMAN
  ANA -->|chat summary| HUMAN
  HUMAN -->|approve / reject / change| ESC
```

Context for every agent comes from versioned files: per-folder agent instructions (workflow A) and a scope and routing contract for the warehouse (workflow B). The team rules for agents that write code are in workflow H.

## Workflows

| # | Workflow | Trigger | Tools (swappable) | Key guardrails | Impact (rounded, relative) |
|---|---|---|---|---|---|
| A | [Repo agent context](workflows/a-repo-agent-context/) | Loaded by every coding session | Claude Code / Cursor / any agent that reads `AGENTS.md`-style files | Lineage first, surgical changes, never apply infra | Same conventions applied in every agent session |
| B | [Agent scope and routing contract](workflows/b-agent-scope-routing-contract/) | Read by data agents before any query | YAML in the repo, warehouse SQL engine | Approved databases only, scan limit, refuse out-of-scope | Text-to-SQL agent answers from the right table, with freshness |
| C | [Weekly observability collector](workflows/c-weekly-observability-collector/) | Weekly schedule | Claude Code, cloud CLI, notes tool via MCP | Read-only allowlisted commands, aggregates only, scope from IaC | Weekly baseline over 2,000+ job runs |
| D | [Weekly analysis and briefing](workflows/d-weekly-analysis-and-briefing/) | Weekly, after C | Assistant agent, notes tool via MCP, chat | One page updated in place, deduplicated tickets, no-data alert | Failures on one pipeline went from 5 to 0; about 50% fewer DPU-hours on another after a schedule change it proposed and verified |
| E | [Triage, investigation and verification loop](workflows/e-triage-investigation-verification-loop/) | New data request or urgent alert | Triage agent, coding-agent routine, notes tool | Two independent scores, human approval before any change | Caught a small-file risk before a production change |
| F | [PR reviewer](workflows/f-pr-reviewer/) | PR opened, new commits, replies | Git hosting events, assistant agent | Comment-only, signed, ignores its own comments | 8+ PRs reviewed so far |
| G | [Tooling radar](workflows/g-tooling-radar/) | Twice a week | Assistant agent, web search | Publish only if it clears the bar, suggestions only | Skips weeks with nothing relevant |
| H | [Agent team operating model](workflows/h-agent-team-operating-model/) | Every agent-written change | Coding agent, review bot, task board | Plan review, bot review clean, human review, single approver merges | Agent PRs follow one auditable path |

More: [architecture](docs/architecture.md), [guardrails](guardrails.md), [lessons learned](lessons-learned.md).

## Tools (all swappable)

| Role | What I use | Alternatives |
|---|---|---|
| Coding agent | Claude Code | Cursor agents, Codex, Aider |
| Assistant / scheduled agent | An agent platform with routines and MCP connectors | Any scheduler plus an LLM API |
| Agent-tool protocol | MCP (notes tool, git hosting) | Native APIs |
| Notes tool | Notion | Confluence, Coda, a database |
| Warehouse stack | Object storage, Iceberg, serverless Spark, Athena, dbt | Snowflake, BigQuery, Databricks, Trino |
| IaC | Terraform | Pulumi, CDK |
| Review bot | Cursor Bugbot or similar | Any PR review bot |

## Honest framing

- These are automations on a real platform, not a customer-facing LLM product.
- Agents observe, investigate and propose. They never change infrastructure, never merge and never delete.
- Access is read-only through allowlisted read commands. A dedicated read-only role is the recommended setup.
- Numbers are rounded and relative on purpose.

## License

MIT, see [LICENSE](LICENSE).
