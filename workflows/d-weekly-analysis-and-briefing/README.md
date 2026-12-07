# D. Weekly analysis and briefing

## Problem
Raw metrics are not decisions. I needed a weekly view that says what is urgent, what improved, and what to do next, linked to tickets, without reading hundreds of rows.

## Trigger
Weekly, after the collector (`{{ANALYSIS_CRON}}`).

## Tools (swappable)
The Data Engineering Assistant (DEA), the notes tool, chat and a configurable calendar for the Monday review meeting.

The analysis applies the [Lakehouse Observability Analysis skill](../../skills/grok/lakehouse-observability-analysis/SKILL.md). The collector and this analysis routine remain separate stages.

## What it does
1. Checks that collector rows exist for the expected week. If not, alerts me (no-data alert).
2. Compares each resource with its own previous weeks: failures, cost and duration spikes, late data, table degradation, and whether past improvements worked.
3. Updates diagnostic databases (jobs, queries) and their charts.
4. Updates **one** briefing page in place: executive summary, alerts (Urgent, Watch, OK), KPIs, week-over-week charts, optimization backlog marking what already improved.
5. Creates or updates the Monday infrastructure review meeting with the briefing, urgent and watch items, cost and performance trends, and decisions to discuss.
6. For each Urgent alert, opens a ticket in `{{REQUESTS_DB}}` assigned to the configured owner, or adds a dated note if an open ticket for the same problem exists.
7. Sends a short chat summary starting with urgent items, with links.

## Guardrails
- Urgent only means: repeated failures, cost or duration spike versus baseline, late or missing data, fast table degradation.
- Never a new page each week, never duplicate tickets.
- Aggregates only, evidence levels on every claim, computed figures labelled.
- Proposals need a cheaper alternative, blast radius, rollback, test plan and success metric. Cost-neutral cosmetic work is a note, never a proposal.

## Verification
- Improvements are re-measured after at least 10 runs or 2 weeks and moved to Verified or reopened.
- Week-over-week numbers state when collection windows differ.

## Real failure and fix
An empty week could look like "nothing to report". Fix: the no-data check runs first and alerts explicitly.

## Impact
- Failures on one pipeline went from 5 to 0 after a fix it tracked; another pipeline also went to 0 failures.
- About 50% fewer DPU-hours on one high-frequency pipeline after a schedule change, measured before and after.
- 0 job failures over 2,000+ weekly runs in the latest briefing.

## Files
[`prompt.md`](prompt.md), [`briefing.template.md`](briefing.template.md), [`config.example.yaml`](config.example.yaml)
