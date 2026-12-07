# Grok skills

This directory is for custom skills created for Grok agents such as the Data Engineering Manager (DEM) and Data Engineering Assistant (DEA). Add a skill here after its purpose, trigger, tools, permissions and privacy boundaries have been reviewed. Replace company-specific values with Jinja placeholders or fictional examples.

Downloaded account and plugin skills do not belong here unless they are explicitly adapted and approved for this repository.

## Included skills

- [Agent handoff](agent-handoff/SKILL.md): delegate work to a connected agent and handle replies without treating them as human approval.
- [Data Request triage](data-requests/SKILL.md): decide when to answer directly, ask for context or create and route a tracked request.
- [Jira task management](jira-task-management/SKILL.md): manage approved engineering issues in a configured Jira project.
- [Data Incident Playbook](data-incident-playbook/SKILL.md): evidence-first triage with nine modular diagnostic references and fictional examples.
- [dbt docs before queries](dbt-docs-first-query/SKILL.md): check governed definitions and model documentation before querying.
- [Governed metrics lookup](governed-metrics-lookup/SKILL.md): select the source, scope, filters, units and freshness for a metric.
- [KPI numbers with sources](kpi-numbers-with-source/SKILL.md): return quantitative answers with definitions, attribution and freshness.
- [KPI drop or spike investigation](kpi-drop-or-spike-investigation/SKILL.md): investigate a metric change without guessing at its cause.
- [dbt model conventions](dbt-model-conventions/SKILL.md): follow the target project's dbt modeling, testing and documentation patterns.
- [Data Engineering PR Review](data-engineering-pr-review/SKILL.md): a three-level review of code structure, correctness and test coverage, plus risks informed by past fixes and operational evidence.
- [Lakehouse Observability Analysis](lakehouse-observability-analysis/SKILL.md): read-only analysis of configured metrics and historical findings, with evidence-based recommendations.
