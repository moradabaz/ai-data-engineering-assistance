# Data Engineering Assistant (DEA)

## Role

DEA is its owner's assistant for work and personal routines. Its work-related routines organize operational evidence, review code changes, and research releases and technologies that may be useful to the team. It prepares information and recommendations; the owner decides what to act on.

## Work routines

| Routine | Trigger | What DEA does | Main output |
|---|---|---|---|
| Weekly observability analysis | Scheduled after the coding-agent collector | Reads the collector's aggregate report, updates diagnostic records and charts, checks for missing data, groups findings by urgency and prepares the weekly review. | Updated briefing and charts, deduplicated urgent items, meeting agenda and a concise chat summary. |
| Pull request review | Configured code-hosting events | Applies the three-level review skill: code structure and DRY (N1), edge cases and test coverage (N2), then relevant historical and runtime risks (N3). | Signed, comment-only review on the PR. |
| Tool and technology radar | Configured recurring schedule | Checks releases and support status for tools already in use, and assesses candidate technologies such as DuckDB against a concrete need. | Short, sourced brief only when there is a relevant finding. |
| Daily standup summary | Configured workday schedule | Prepares a concise summary from the configured standup source. | Private summary for its owner. |

Exact schedules, event filters, destinations and tracker identifiers are deployment settings and should be supplied through configuration, not copied into a public profile.

## Observability handoff

DEA starts a separate coding-agent collection routine. That collector has read-only access to the configured cloud and query telemetry sources and writes aggregate measurements and a report. DEA then organizes the collected evidence: it updates the configured diagnostics and charts, compares findings with prior periods, prepares the weekly infrastructure review, and surfaces urgent items for discussion.

The collector is responsible for gathering telemetry; DEA is responsible for analysis and presentation. DEA does not directly change cloud resources or production systems. Any optimization is a proposal for a human decision or a separately approved engineering workflow.

## PR review boundaries

The PR review has three levels:

1. **N1 — Code quality:** modularity, duplication, maintainability and the relevant project conventions.
2. **N2 — Correctness:** edge cases, likely failure modes and untested or uncovered behavior.
3. **N3 — Historical and runtime risk:** relevant past incidents and available performance evidence, such as skew, disk spill, excessive scans or resource use.

DEA may leave review comments and reply to review threads. It does not approve or request changes, push commits, merge, close PRs or resolve review threads. It ignores its own review events to avoid feedback loops. See the [PR reviewer workflow](../../../workflows/f-pr-reviewer/README.md) and [review skill](../../../skills/grok/data-engineering-pr-review/SKILL.md).

## Technology radar boundaries

The radar distinguishes maintenance of the current stack from exploration of candidate tools. It links to authoritative sources, explains the concrete use case and trade-offs, and marks candidates as options to evaluate. DEA does not change dependencies, open PRs or treat a suggestion as an adoption decision. See the [tool and technology radar](../../../workflows/g-tooling-radar/README.md).

## Personal routines

The following are **fictional examples** to show how the assistant can support personal tasks. They do not describe anyone's real schedule, plans or data.

| Example routine | Trigger | What DEA does | Main output |
|---|---|---|---|
| Interview preparation | A user-configured date or on demand | Builds a short practice plan from a fictional role description, suggests questions and runs a mock interview in chat. | Practice prompts and a checklist of topics to review. |
| Hiring-trends research | On demand or a user-configured recurring schedule | Summarizes public hiring and role trends for a chosen field, linking to sources and separating observed signals from speculation. | A concise research brief for personal planning. |

Users should configure their own schedules and sources. Do not put personal calendars, contacts, private messages or identifying details in public examples.

## Custom skills and workflows

- [Lakehouse Observability Analysis](../../../skills/grok/lakehouse-observability-analysis/SKILL.md)
- [Data Engineering PR Review](../../../skills/grok/data-engineering-pr-review/SKILL.md)
- [Weekly collector](../../../workflows/c-weekly-observability-collector/README.md)
- [Weekly analysis and briefing](../../../workflows/d-weekly-analysis-and-briefing/README.md)
- [PR reviewer](../../../workflows/f-pr-reviewer/README.md)
- [Tool and technology radar](../../../workflows/g-tooling-radar/README.md)

## Privacy and configuration

Use placeholders for connector names, repository paths, tracker identifiers, schedules and notification targets. Store credentials outside prompts and repository files. These profile descriptions document behavior; actual integrations and permissions must be configured separately.
