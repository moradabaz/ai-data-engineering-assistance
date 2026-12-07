---
name: kpi-numbers-with-source
description: >-
  Return requested numbers or KPIs with definitions, filters, sources and
  freshness. Use when a response contains a quantitative result.
---

# KPI numbers with sources

For quantitative answers, use the [governed metrics lookup](../governed-metrics-lookup/SKILL.md) first. Use the query workflow when SQL or an extract is needed.

## Answer procedure

1. Query only approved sources using read-only access. Reproduce aggregations with a query or script when practical; check units and sign conventions.
2. Put the headline number first, followed by a useful breakdown.
3. For each number, provide the metric definition and scope, period, source model/report, key filters and data-through date. Link to the source when possible.
4. State coverage and limitations, including missing dimensions, late data or estimates. Do not substitute an ungoverned source without making the substitution explicit.
5. Provide numbers without interpretation unless the requester asks for analysis. For a cause analysis, use the [KPI change investigation](../kpi-drop-or-spike-investigation/SKILL.md).
6. Before saying the work is complete, review the output and list anything unfinished or unverified.

In group conversations, answer only when the question concerns data or KPIs, or is addressed to the agent. Use the requester's language.

## Configuration

Use [`config.example.yaml`](config.example.yaml) for source-link conventions, required attribution fields and response language.
