# B. Agent scope and routing contract

## Problem
A text-to-SQL or analyst agent that sees the whole catalog will query legacy tables, mix up two meanings of the same KPI, and invent answers when data does not exist. Business gotchas are not visible in the schema.

## Trigger
Read by any data-question agent before it runs a query. Updated whenever a table, definition or pipeline time changes.

## Tools (swappable)
Three YAML files in the repo, a SQL engine (Athena, Trino, BigQuery...), and an agent that can read files. It is a lightweight semantic or context layer.

## The three files
1. **Scope** (`agent_scope.template.yaml`): technical access boundary, approved and forbidden databases, scan limit, what the agent CAN answer (with data-as-of and available-by times), what it CANNOT answer (with a redirect for each), the out-of-scope reply template, and ambiguity rules (ask before querying).
2. **Routing** (`agent_routing.template.yaml`): global gotchas, one master table per domain, intents mapped to primary table, grain, key columns, notes and canonical SQL. The example uses 2 fake intents and fake tables.
3. **Freshness** (`freshness_sla.template.yaml`): pipeline chain, SLA per table, agent reply scripts for "not ready yet".

## Guardrails
- Read-only role, one approved query workgroup with a per-query scan limit.
- Approved database list. The agent never builds queries against anything else, even if it exists in the catalog.
- "Never invent data": out-of-scope questions get the reply template with a reason and a redirect.
- SELECT-only validation before execution.

## Verification
- The routing file records the date it was checked against the live catalog.
- Canonical SQL is runnable, so it can be tested by a scheduled job.
- A verifier agent (workflow E) checks claims against live data.

## Real failure and fix
Two KPIs shared one name (a money retention metric and a usage retention metric), and a legacy table undercounted churn. Fix: a global gotcha for each, a master-table entry per domain, and a "legacy, do not use" marker.

## Impact
Fewer wrong-table answers and answers that always state their freshness. Not quantified.

## Files
`agent_scope.template.yaml`, `agent_routing.template.yaml`, `freshness_sla.template.yaml`, `prompt.md`, `config.example.yaml`
