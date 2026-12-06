# Investigation report template

All names and example values are placeholders. Keep real identifiers in the authorized request tracker only.

## Summary

- **Claim:** {{CLAIM}}
- **Outcome:** confirmed cause / definition mismatch / no issue / inconclusive
- **Confidence:** confirmed / probable / hypothesis / inconclusive
- **Fix score:** {{SCORE}} / 100
- **Largest risk:** {{RISK}}

## Evidence by stage

| Stage | Model or source | Check | Result | Freshness |
|---|---|---|---|---|
| {{STAGE}} | {{MODEL}} | {{CHECK}} | {{RESULT}} | {{DATA_AS_OF}} |

## Root cause and timeline

{{CAUSE_OR_HYPOTHESIS}}

First divergence: {{DATE_OR_UNKNOWN}}

Supporting change or run: {{SOURCE_OR_NOT_FOUND}}

## Consumers and blast radius

- Affected models or outputs: {{AFFECTED_SCOPE}}
- Consumer teams or dashboards: {{CONSUMERS_OR_UNKNOWN}}
- Reach: narrow / wide / unknown
- Historical data repair potentially needed: {{YES_NO_UNKNOWN}}

## Council perspective

- Useful independent observations: {{OBSERVATIONS}}
- Dissent or limitations: {{DISSENT_OR_NONE}}
- This input is advisory and does not set the score or gate.

## Data Engineering Manager (DEM) verification and joint decision

- Claims the Data Engineering Manager (DEM) verified: {{AGREEMENTS}}
- Disagreements or missed context: {{DISAGREEMENTS}}
- Joint fix score: {{SCORE}} / 100
- Critical blockers: {{BLOCKERS_OR_NONE}}
- Agreed plan: {{PLAN}}
- Gate: pass only with agent agreement, score at most 40 and no critical blocker.
- Human decision needed: {{DECISION_OR_NONE}}
