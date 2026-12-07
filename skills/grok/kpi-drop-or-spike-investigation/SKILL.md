---
name: kpi-drop-or-spike-investigation
description: >-
  Investigate a sharp change in a governed KPI before attributing it to a
  product, release or customer segment.
---

# KPI drop or spike investigation

Use the [governed metrics lookup](../governed-metrics-lookup/SKILL.md) to select the definition and source. Use [KPI numbers with source](../kpi-numbers-with-source/SKILL.md) for numeric reporting.

## Investigation

1. **Measure the change.** Define the current and comparison periods, value, absolute and percentage change, data freshness and coverage. Compare with the prior period and the same period in a prior year when available.
2. **Check for breaks in the series.** Consult the configured tracking-change, migration and known-data-issue registers. Identify delayed ingestion, frozen or corrupted sources, changed definitions and timezone changes.
3. **Decompose the change.** Break it down by configured dimensions such as geography, plan, product, channel, customer segment or platform version. Calculate each segment's contribution to the total change using a consistent definition. Use sensitive entity-level detail only when authorized and necessary.
4. **Check seasonality.** Use the configured holiday and business-calendar source for the affected regions. Compare like-for-like periods; do not assume a holiday or seasonal pattern explains the change without supporting data.
5. **Check releases and migrations.** Review production releases, migrations and announcements in the configured sources for the current period and comparison period. Treat timing as correlation, not causation.
6. **Check instrumentation.** Look for changes to event names, tracking coverage or logging that could alter the metric independently of user behavior.
7. **State a cause only when evidence supports it.** Otherwise say the cause cannot be separated from available data, list the evidence and gaps, and recommend the next check.

## Output

Lead with the measured change and source. Then summarize the segments that explain it, relevant calendar, release and tracking facts, and what remains unverified. Keep facts separate from hypotheses and cite sources for every number.

## Configuration

Use [`config.example.yaml`](config.example.yaml) for comparison windows, dimensions, tracking history, release sources, business calendars and terminology.
