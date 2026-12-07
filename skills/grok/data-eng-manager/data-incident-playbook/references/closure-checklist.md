# Incident and fix closure checklist

> **Fiction notice:** The checklist is generic; all sample values and references must be supplied by the target project.

Use this checklist to prepare a complete handoff or to review whether a proposed fix is ready for human review.

## Evidence and scope

- Reproduce the reported symptom with a bounded query or check.
- State the confirmed cause separately from hypotheses.
- Measure the affected grain, period and downstream consumers.
- Name evidence sources and anything not measured.

## Proposed fix and regression protection

- Describe the smallest change that addresses the confirmed cause.
- Search for parallel logic that implements the same rule.
- Include a regression test for the concrete failure and boundary cases.
- Identify data repair, backfill or reprocessing needs without performing them.

## Verification and rollout handoff

- Record before/after results from reproducible sources; label calculations and estimates.
- List affected models, reports, jobs and consumers.
- State required tests, rollout checks, success metrics and rollback considerations.
- Link the request, investigation and pull request using configured tracker fields.
- Stop before merge or deployment. The human approver makes those decisions.

## Fictional example

An invented fix changes how an incremental model selects late-arriving events. Its handoff should include a test with an event arriving outside the former lookback window, the affected period, before/after row counts, downstream reports to verify, and the next scheduled run that will confirm the behavior. The agent does not trigger a production run.
