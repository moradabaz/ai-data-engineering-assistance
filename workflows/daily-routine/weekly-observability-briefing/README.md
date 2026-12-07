# Weekly observability briefing and team review

## Why this workflow exists

The purpose is to save time otherwise spent manually reading logs, databases and charts, and to improve observability from week to week. DEA turns Claude's analyzed measurements into a consistent view of infrastructure health, performance and cost. The team can then decide which risks need investigation and whether performance work is worth prioritizing.

## Trigger and audience

DEA runs this stage weekly after Claude finishes the [weekly observability collector](../weekly-observability-collector/README.md). Every Monday at **11:00**, DEA notifies the owner to start the infrastructure call and review. The review is available to the whole Engineering team. Keep timezone and calendar details configurable.

## End-to-end flow

```mermaid
flowchart TD
    A[Claude analyzes logs and metrics] --> B[Weekly Raw Metrics database in Notion]
    B --> C{Are this week's results present and usable?}
    C -->|No| D[DEA reports missing or incomplete data]
    D --> E[Do not interpret missing data as normal]
    C -->|Yes| F[DEA applies configured cost, duration, DPU-hour and scan signals]
    F --> G[Review Claude's interpretation and resource history]
    G --> H[Assess expected benefit against effort, risk and ongoing cost]
    H --> I[Record act, watch or no-action recommendation]
    I --> J[Update structured Glue and Spark diagnostics]
    I --> K[Update Athena query and table diagnostics]
    J --> L[Refresh charts and the single briefing page]
    K --> L
    L --> M[Notify owner for the Monday 11:00 review with Engineering]
    L --> N[Owner requests a Data Request from DEA or DEM if needed]
    M --> O{Can the owner attend?}
    O -->|Yes| P[Review risks, costs, performance and options together]
    P --> Q[Owner makes the final decision]
    O -->|No| R[Directly notify the owner only about Urgent findings]
    R --> S[Keep Watch and OK findings documented for the next review]
```

## DEA's weekly steps

1. **Check the handoff.** Confirm Claude wrote results for the expected week and identify missing or incomplete sources before interpreting trends. If the dataset is missing, alert the owner and stop the normal analysis path.
2. **Read the analyzed source.** Use the weekly metrics and findings in Notion. The collector does the log analysis; DEA organizes its outputs and does not directly inspect cloud logs through this workflow.
3. **Check deterministic signals first.** Compare each resource with its own configured history and apply the configured rules for cost, duration, DPU-hours and Athena scan volume. Record the measured value, comparison period and rule that fired. A signal starts the review; it does not automatically mean work is needed.
4. **Assess relevance and value.** Review Claude's interpretation, add context from the diagnostic history, and decide whether the evidence supports acting, keeping the issue under watch or taking no action. Compare expected savings or reliability benefit with implementation effort, change risk, maintenance and recurring costs. A small saving may not justify a risky or broad ETL change; a repeated high-scan query may justify evaluating a summary or ad hoc table if its refresh, storage and maintenance costs still make sense.
5. **Update the diagnostic databases.** Organize the findings in the configured Notion databases, including separate views for compute/job diagnostics and query/table diagnostics. Preserve the deterministic signal, Claude's assessment, DEA's assessment and the resulting act/watch/no-action recommendation. Update existing matching records rather than creating duplicates.
6. **Refresh charts and one briefing.** Update the configured charts and the existing briefing page in place. Put urgent items first, then watch items, improvements, cost and performance trends, unresolved questions and data that was not measured.
7. **Record the outcome.** Keep the finding and its act/watch/no-action status in the diagnostic records. If you decide it needs investigation or a change, you create a Data Request or ask DEA/DEM to create one. Metric signals do not create Data Requests automatically.
8. **Prepare the Monday team review.** Notify the owner at 11:00 and make the call/review available to the whole Engineering team. Link the briefing and include urgent and watch items, relevant cost and performance trends, evidence, effort/benefit considerations, and decisions for discussion.
9. **Respect the owner's availability.** The owner has the final say. If the owner cannot take part, send a direct notification only for Urgent findings. Keep Watch and OK findings documented for the next review. Absence or silence is never approval.
10. **Send the routine summary.** When the owner can take part, send the concise summary with urgent items first and links to the briefing and review. If the owner cannot take part, notify directly only if an Urgent finding needs attention.

## Meeting purpose and decision boundary

The meeting is a shared review of infrastructure health and costs, not an automatic change window. DEA presents evidence, trends and candidate follow-ups. The Engineering team discusses the options; you make the final decision. If work is needed, you create a Data Request or ask DEA/DEM to create one. If you cannot attend, only Urgent findings are sent as direct notifications; other findings wait for the next review. Absence does not authorize action. This workflow does not modify jobs, tables, schedules, infrastructure or production data.

## Guardrails and verification

- Configured deterministic signals include cost, duration, DPU-hours and Athena scan volume. A signal triggers assessment; by itself it does not create a Data Request.
- An urgent label requires evidence of meaningful reliability, performance or cost impact, such as repeated failures, a material change against the resource's baseline, late or missing data, or rapid table degradation.
- Use Watch when a trend is relevant but its confidence, impact or effort/benefit does not justify immediate work; state what change would trigger escalation.
- Missing telemetry is surfaced as missing, never as a healthy result.
- Store aggregates only, label evidence on every claim, and identify computed figures and their method.
- A proposal should explain the evidence, affected resources, a simpler or cheaper alternative, possible impact, rollback, validation plan and success measure.
- Compare the value of a proposal with implementation and ongoing ownership costs. A small estimated saving, by itself, may not justify a broad or risky change.
- Re-measure improvements after the configured minimum runs or weeks; mark them verified only when the success measure meets its target.
- State when collection windows differ so week-over-week comparisons remain interpretable.

## Files

[`prompt.md`](prompt.md), [`briefing.template.md`](briefing.template.md), and [`config.example.yaml`](config.example.yaml). DEA applies the [Lakehouse Observability Analysis skill](../../../skills/grok/data-eng-assistant/lakehouse-observability-analysis/SKILL.md).
