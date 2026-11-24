# E. Triage, investigation and verification loop

A multi-agent workflow I designed the data side of. The triage agent itself is a shared team agent owned by a colleague; I designed the data contract it uses (workflow B), the investigation scorecard, the verification step and the escalation and decision flow that ends with me.

## Problem
Colleagues send data requests (a number, a CSV, a wrong number, a dashboard change). Many can be answered from existing tables, some need a code or pipeline change. One person investigating everything was a bottleneck, and a single agent's answer was not trustworthy enough to act on.

## Trigger
A new ticket in `{{REQUESTS_DB}}` (from a form, or opened by workflow D for an urgent alert).

## Tools (swappable)
- Triage agent with BI and warehouse read access (through the BI tool's query API)
- Investigation routine running in a coding agent (Claude Code) with repo read access
- Notes tool as the shared state (ticket properties drive the flow)

## Flow
1. **Triage.** The agent maps the plain-English request kind to a request type, tries to solve it from approved tables, and asks the requester for missing information one question at a time. Stage: Analyzing, Waiting requester, Solved, Needs engineer, Error. A run-lock field prevents two runs on the same ticket.
2. **Investigation.** If it needs more, the ticket is set to "investigation requested". The routine reads code, docs and lineage and writes a scorecard on the ticket: request restated, findings, options, a 0 to 100 fix score (0 easy, 100 needs a human), effort, confidence, blocker checks, and a verdict (GO or ESCALATE). Then sets "ready for verification".
3. **Verification.** The triage agent runs live read-only checks and writes a claim-by-claim table (agree, partly, disagree, cannot verify, with evidence), "what the investigation missed", its own fix score and a verdict.
4. **Escalation.** If a change is needed, it adds a row to `{{ESCALATION_DB}}` with problem, root cause, plan, alternatives and trade-offs, impact and affected users.
5. **Decision (me).** Approved, changes requested or rejected, with notes. Executive requests are reviewed first; metric-definition changes also need a business owner's sign-off. Only then is a task created for implementation (workflow H).

## Guardrails
- Read-only everywhere until a human approves.
- The investigation must label confidence (hypothesis, probable, confirmed) and cannot claim live numbers it did not query.
- Every number has a source and a freshness date. Never fabricate.
- No implementation task before approval.

## Verification
Two independent scores on the same scale, plus an evidence table. Disagreement is visible, not hidden.

## Real failures and fixes
- The investigation routine had no warehouse access, so its confidence was often only "hypothesis". The verifier with live read-only data closes that gap.
- A request for execution plans reached a routine that only investigates and scores, so no plans came back. Each routine now has one stated job.
- Verification caught a small-file risk in a proposed partition change (files about 10x below target size) before anything changed in production.

## Impact
Escalations reach me with root cause, options and two scores instead of a raw question. Not quantified.

## Files
[`prompt-investigation.md`](prompt-investigation.md), [`prompt-verification.md`](prompt-verification.md), [`scorecard.template.md`](scorecard.template.md), [`config.example.yaml`](config.example.yaml)
