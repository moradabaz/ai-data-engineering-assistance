# G. Tool and technology radar

## Problem
Keeping up with releases across tools already in use takes time. New technologies may also be worth evaluating when they fit a real need, but most announcements are not relevant to the stack.

## Agent
The Data Engineering Assistant (DEA) runs the radar and prepares a concise brief for its owner.

## Trigger
Twice a week (`{{RADAR_CRON}}`).

## Tools (swappable)
DEA with web search and fetch, the stack manifest, and read access to open diagnostics.

## Coverage
- Check releases, security advisories and support status for tools in the configured stack manifest.
- Explore configured candidate technologies, such as DuckDB, and assess their fit against real workloads, open diagnostics and the current architecture.
- For a new technology, explain a concrete use case, maturity and compatibility, likely cost or toil, operational and security considerations, and a small validation step. Mark it as an option to evaluate, not an approved adoption.

## Guardrails
- Publish stack updates only when they address a security issue, end of support, an open diagnostic, or a credible cost or toil reduction.
- Publish a new technology only when it has a concrete fit or solves a documented need. Otherwise send nothing.
- Suggestions only. Never changes versions or opens PRs.
- Every item links to an official source where available.

## Verification
- Versions are checked against the manifest (not assumed).
- Each suggestion names the use case, open diagnostic or failure it would address, or says that no specific current need was found.

## Failures
No notable failure yet. The key design choice is the publish bar tied to open diagnostics, so a run with nothing relevant correctly sends nothing.

## Impact
Short briefs only when relevant. Not quantified.

## Files
[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml)
