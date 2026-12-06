# ETL implementation plan

All environment-specific values are placeholders. Estimates are labeled as estimates.

## Summary

{{ENTITY_AND_BUSINESS_PURPOSE}}

## Source and target

- Source system and entity: {{SOURCE_ENTITY}}
- Verified schema/model: {{SOURCE_EVIDENCE}}
- Target layer and model: {{TARGET_MODEL}}
- Grain: {{GRAIN}}
- Merge key and uniqueness evidence: {{KEY_AND_CHECK}}
- Consumers and freshness need: {{CONSUMERS_AND_SLA}}

## Load strategy

- Initial history: {{INITIAL_LOAD_METHOD}}
- Ongoing load: {{ONGOING_LOAD_METHOD}}
- Why these differ or match: {{RATIONALE}}
- Checkpoint or bootstrap sequence: {{SEQUENCE}}

## Transformation and privacy

- Required casts, filters, joins or mappings: {{TRANSFORMATIONS}}
- Sensitive fields and handling: {{PRIVACY_TREATMENT}}
- Source access and limits: {{ACCESS_POLICY}}

## Operational plan

- Schedule and orchestration: {{SCHEDULE}}
- Idempotency and retries: {{RETRY_BEHAVIOR}}
- Freshness monitoring and alerting: {{MONITORING}}
- Maintenance: {{MAINTENANCE}}
- Cost estimate and assumptions: {{COST_ESTIMATE}}

## Files and validation

- Likely files to change: {{FILES}}
- Tests and checks: {{TESTS}}
- First-run validation: {{FIRST_RUN_CHECKS}}
- Repeat-run/idempotency validation: {{REPEAT_RUN_CHECKS}}
- Acceptance criteria: {{ACCEPTANCE_CRITERIA}}

## Risks and decisions

- Open owner decisions: {{DECISIONS}}
- Risks and mitigations: {{RISKS}}
- Estimated effort: {{EFFORT_ESTIMATE}}
- Implementation gate: {{GATE_AND_APPROVER}}
