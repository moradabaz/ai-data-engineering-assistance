---
name: dbt-model-conventions
description: >-
  Follow the target repository's dbt model, testing, documentation and
  materialization conventions when planning or changing dbt models.
---

# dbt model conventions

This is a portable checklist. The target repository's current configuration and working examples are authoritative; project-specific layers, domains, names and exceptions belong in configuration or local documentation.

## Before changing a model

- Read the dbt project configuration, model documentation and nearby models in the target repository.
- Check the existing layers, naming patterns, materialization defaults, macros, tests, source definitions and exposure rules.
- Prefer established patterns. Do not introduce a new layer or style without a documented reason.

## Modeling rules

- Use `ref()` and `source()` for dbt dependencies instead of hard-coding relation names.
- Make materialization explicit when project defaults or folder conventions could be ambiguous.
- For incremental models, define a stable unique key, the incremental strategy, partitioning and bounded incremental logic. Explain deliberate full rebuilds.
- Reuse existing macros for repeated classification or business logic. Avoid duplicating metric definitions across models.
- Preserve the intended row grain and document joins that can multiply rows.
- Use project naming and CTE conventions. Add SQL comments for non-obvious business rules and incident-driven behavior.

## Sources, tests and documentation

- Document new sources and models with business context, relevant column definitions and freshness where it can be measured.
- Add tests that match the risk: generic column tests for structural properties, singular tests for cross-row business rules, and unit tests for genuinely complex model logic where the project uses them.
- Prioritize tests according to business and financial impact; do not copy the absence of tests in legacy code as a reason to omit new coverage.
- Reuse shared glossary definitions instead of redefining cross-model metrics.
- Update exposures or equivalent lineage declarations when a model supports a downstream report or application.
- Do not assume contracts, grants, tags or schema-naming behavior are enforced unless the target project proves it.

## Configuration

Use [`config.example.yaml`](config.example.yaml) for the target project paths and local convention sources. This skill contains no company-specific model names or repository paths.
