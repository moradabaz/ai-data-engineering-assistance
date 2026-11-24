# G. Tooling radar

## Problem
Keeping up with releases across the transformation tool, table format, query engine, cloud services and AI tooling takes time, and most news does not matter for a given stack.

## Trigger
Twice a week (`{{RADAR_CRON}}`).

## Tools (swappable)
An assistant agent with web search and fetch, the stack manifest, and read access to open diagnostics.

## Guardrails
- Publish only items that clear the bar: a security fix for a version in use, end of support, a release that fixes an open diagnostic, or a feature that removes real cost or toil. Otherwise send nothing.
- Suggestions only. Never changes versions or opens PRs.
- Every item links its source.

## Verification
- Versions are checked against the manifest (not assumed).
- Each suggestion names which open diagnostic or failure it would address.

## Failures
No notable failure yet. The key design choice is the publish bar tied to open diagnostics, so a run with nothing relevant correctly sends nothing.

## Impact
Short briefs only when relevant. Not quantified.

## Files
[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml)
