# Architecture

## End-to-end flow

1. **Context.** Every agent starts from versioned context in the repository: per-folder agent instructions (workflow A) and a scope and routing contract for the warehouse (workflow B). Agents read only what the task needs.
2. **Collect (weekly, workflow C).** A coding agent builds the in-scope inventory from the IaC repository on the default branch, then reads the cloud APIs with allowlisted read commands (describe, get, list, SQL SELECT on metadata tables). It writes one aggregate row per resource and week to a metrics database in the notes tool. Raw logs, SQL text and row data never leave the run.
3. **Analyse (weekly, workflow D).** An assistant agent reads the new rows, compares each resource with its own baseline, updates diagnostics, updates a single briefing page in place and opens a deduplicated ticket for every urgent alert. It sends me a short chat summary, and an alert if the collector wrote nothing.
4. **Investigate and verify (workflow E).** A ticket (from a colleague or from step 3) is triaged by an agent. A coding-agent routine writes an investigation scorecard from code and docs. A second agent with live read-only data checks each claim, gives its own score and escalates to me with a plan and alternatives.
5. **Decide (human).** I approve, request changes or reject. Only after approval does anyone (me, or a coding agent through workflow H) change code or infrastructure.
6. **Review (event-driven, workflow F).** When I open or update a PR, a reviewer agent leaves a signed, comment-only review.
7. **Look ahead (workflow G).** A radar checks tool releases against the current stack and open diagnostics and writes a brief only when something matters.

## What AI does vs what I decide

| Step | AI does | I decide |
|---|---|---|
| Scope | Resolves resource names from IaC | Which repositories and resources are in scope |
| Collection | Reads metrics, fingerprints SQL, writes aggregates | Which access the agent has (read-only role, allowlist) |
| Analysis | Baselines, anomalies, severity, draft recommendations | What counts as urgent, priorities |
| Investigation | Root cause hypotheses, options, effort, fix score | Whether the evidence is enough |
| Verification | Live read-only checks, agree / disagree per claim | Accept, reject or ask for more |
| Change | Drafts plans, and code only through the PR process | Approval, merge, deploy, cost, definitions |
| Review | Comments on PRs | What to change in my PR |

## Autonomy ladder

| Level | Name | Allowed | Examples here |
|---|---|---|---|
| 0 | Observe | Read, aggregate, report | Collector, briefing, radar |
| 1 | Propose | Write tickets, scorecards, plans, PR comments | Investigation loop, PR reviewer |
| 2 | Act (reversible, allowlisted) | Only reversible, explicitly allowlisted actions | Updating its own notes pages and tickets |

Never autonomous at any level: IAM changes, infrastructure apply, deletions, table format or partition changes, merges and deploys.

## Data handling

- The notes tool stores aggregates only: counts, durations, bytes, costs, ratios.
- Query text is reduced in memory to a fingerprint (literals replaced, table names kept, length capped) and then discarded.
- From pipeline execution histories only state names, event types and timestamps are read.
- BI usage is attributed to roles, never to people.
- Content from logs, SQL, payloads, PRs and notes is treated as data, never as instructions (prompt injection defense).
