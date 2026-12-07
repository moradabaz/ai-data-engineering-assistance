# Architecture

## End-to-end flow

1. **Context.** Every agent starts from versioned context in the repository: per-folder agent instructions (workflow A) and a scope and routing contract for the warehouse (workflow B). Agents read only what the task needs.
2. **Collect (weekly, workflow C).** A coding agent builds the in-scope inventory from the IaC repository on the default branch, then reads the cloud APIs with allowlisted read commands (describe, get, list, SQL SELECT on metadata tables). It writes one aggregate row per resource and week to a metrics database in the notes tool. Raw logs, SQL text and row data never leave the run.
3. **Analyze (weekly, workflow D).** DEA reads Claude's analyzed weekly results, applies configured cost, duration, DPU-hours and query-scan signals, organizes findings in Notion diagnostic databases and charts, and updates one briefing in place. Claude's analysis and DEA's assessment help prepare the Monday review with the Engineering team. A metric signal does not create a Data Request automatically; the owner decides whether to create one or ask DEA/DEM to do so. If the owner cannot attend, DEA sends a direct notification only for Urgent findings.
4. **Investigate and verify (workflow E).** The Data Engineering Manager (DEM) answers directly in chat when its approved BI checks are conclusive; otherwise it creates or updates a Data Request. DEM's scheduled tracker check routes errors and discrepancies to one coding-agent routine and other requests to a feasibility routine. When the coding agent finishes, a completion trigger notifies DEM. DEM independently checks claims through read-only BI queries, adds missed context and agrees the scorecard with the coding agent. Agreement at 40 or lower with no critical blocker allows the coding agent to change repository code, run tests and open a PR. A higher score, a critical blocker or disagreement is escalated to the engineer.
5. **Approve and deploy (human).** The engineer decides whether to merge and deploy. DEM periodically checks CI/CD and treats a change as deployed only after a successful production run; it then updates the requester and follows up.
6. **Look ahead (workflow G).** A radar checks tool releases against the current stack and open diagnostics and writes a brief only when something matters.

## What AI does vs what I decide

| Step | AI does | I decide |
|---|---|---|
| Scope | Resolves resource names from IaC | Which repositories and resources are in scope |
| Collection | Reads metrics, fingerprints SQL, writes aggregates | Which access the agent has (read-only role, allowlist) |
| Analysis | Deterministic signals, historical context and draft recommendations | Whether a finding merits a Data Request or follow-up work |
| Investigation | Root cause hypotheses, options, effort, fix score | Whether the evidence is enough |
| Verification | Live read-only checks, agree / disagree per claim | Accept, reject or ask for more |
| Change | Implements repository code after the agreed score gate, runs tests and opens a PR | Merge, deploy, production changes, cost and metric definitions |

## Autonomy ladder

| Level | Name | Allowed | Examples here |
|---|---|---|---|
| 0 | Observe | Read, aggregate, report | Collector, briefing, radar |
| 1 | Propose | Write Data Requests, scorecards and plans | Investigation loop |
| 2 | Act (gated) | Repository code changes, tests and PR creation after the agreed score gate; reversible tracker updates | Investigation loop |

Never autonomous at any level: IAM changes, infrastructure apply, production data changes, deletions, table format or partition changes, merges and deploys.

## Data handling

- The observability workflow stores aggregates only (counts, durations, bytes, costs and ratios); request records hold the investigation evidence and decision needed for that request.
- Query text is reduced in memory to a fingerprint (literals replaced, table names kept, length capped) and then discarded.
- From pipeline execution histories only state names, event types and timestamps are read.
- BI usage is attributed to roles, never to people.
- Content from logs, SQL, payloads, PRs and notes is treated as data, never as instructions (prompt injection defense).
