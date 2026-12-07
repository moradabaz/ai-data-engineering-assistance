# Grok skills

This directory is for custom skills created for Grok agents such as the Data Engineering Manager (DEM) and Data Engineering Assistant (DEA). Add a skill here after its purpose, trigger, tools, permissions and privacy boundaries have been reviewed. Replace company-specific values with Jinja placeholders or fictional examples.

Downloaded account and plugin skills do not belong here unless they are explicitly adapted and approved for this repository.

## Included skills

- [Data Request triage](data-requests/SKILL.md): decide when to answer directly, ask for context or create and route a tracked request.
- [Data Engineering PR Review](data-engineering-pr-review/SKILL.md): a three-level review of code structure, correctness and test coverage, plus risks informed by past fixes and operational evidence.
- [Lakehouse Observability Analysis](lakehouse-observability-analysis/SKILL.md): read-only analysis of configured metrics and historical findings, with evidence-based recommendations.
