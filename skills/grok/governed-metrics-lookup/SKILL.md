---
name: governed-metrics-lookup
description: >-
  Select the governed model, definition, filters, units, scope and freshness
  for a requested metric before querying or reporting a number.
---

# Governed metrics lookup

Use this skill before answering a KPI, investigating a metric change or triaging a data request that depends on a metric.

## Lookup steps

1. Classify the request using the configured metric catalog: for example revenue, accounts, product usage, operations, partners or migrations.
2. Check whether the required source is available in the approved query layer. If the required data is not present, say so and route the work through the configured request process. Do not invent a proxy metric.
3. Find the canonical definition and model. Prefer governed marts and saved reports; use lower-level models only when the catalog permits them and explain why.
4. Record the model's grain, required joins, mandatory filters and exclusions, segment scope, units, period rules and freshness SLA.
5. Check for known caveats: duplicate “all” rows, snapshot-only dimensions, delayed ingestion, synthetic records, different currency scales or multiple valid definitions.
6. Return the selected source and definition with enough detail for a query author to apply them. If scope or definition is ambiguous, ask before selecting one.

## Rules

- Do not assume two similarly named KPIs use the same definition.
- State the metric scope and relevant filters explicitly, including whether the source has already applied exclusions.
- Convert units only using the configured unit rules. Preserve the source amount and conversion method for reproducibility.
- Use only configured, approved models. Never query secret columns or expose customer-level data unless explicitly authorized and necessary.
- A known mapping or exclusion list belongs in the configured catalog, not in this portable skill.

## Configuration

Use [`config.example.yaml`](config.example.yaml) to point to the metric catalog, model registry, approved sources, unit definitions and freshness rules.
