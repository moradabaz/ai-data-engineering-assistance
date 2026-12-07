# Triage, investigation and verification loop

This workflow handles requests that the Data Engineering Manager (DEM) cannot answer with enough confidence from its own checks. DEM first tries the approved semantic layer and BI query tool. A request that can be answered directly stays in chat; a request that needs investigation or a change is tracked as a Data Request.

## Trigger and initiating agent

- **Initiating agent:** DEM, the Data Engineering Manager agent.
- **Request detection:** DEM periodically checks `{{REQUESTS_DB}}` for open requests without an investigation and starts the matching routine. The current example checks every 30 minutes on workdays; make the interval and timezone configurable for your setup.
- **Investigation trigger:** DEM launches the coding-agent routine after it detects and routes an eligible request. The investigation itself is request-driven, not a recurring analysis of all data.
- **Completion trigger:** when the coding-agent routine finishes, a webhook notifies DEM, which starts verification. The trigger exists in the current setup, although it is not visible in the routine's user-facing configuration.
- **Deployment check:** after an engineer merges and deploys, DEM periodically checks CI/CD until production deployment succeeds.

Requests can arrive through a form, team chat or an internal alert. A chat question that DEM can verify directly with a BI query is answered in chat and does not create a Data Request. If information is missing, a discrepancy cannot be explained confidently, or a code or data change may be needed, DEM creates or updates a Data Request; its next scheduled check picks it up and routes it here.

## Tools involved

| Role | Current example | Purpose |
|---|---|---|
| Request tracker | Notion | Stores the Data Request, questions, findings, decision and PR link |
| Orchestrator and verifier | DEM agent | Routes work, queries the BI layer, checks Claude's claims, updates the request and escalates disagreements |
| BI query tool | Metabase | DEM's read-only, independent checks against the approved semantic layer |
| Coding agent | Claude Code | Reads the code and data-platform context; may change repository code, run tests and open a PR when the safety gate passes |
| Independent model perspectives | LLM Council project | Offers additional views on the investigation and proposed fix; advisory only |
| Code hosting and CI/CD | GitHub and GitHub Actions | Stores the branch and PR; reports whether the production deployment completed successfully |
| Data platform | `{{DATA_PLATFORM}}` | Read-only investigation context for the coding agent; no direct production changes |

These are replaceable examples. See [`config.example.yaml`](config.example.yaml) for the values to adapt.

For messages between DEM and the coding agent, use the [Agent handoff skill](../../../skills/grok/data-eng-manager/agent-handoff/SKILL.md). A coding-agent response is evidence for DEM to verify, never human approval.

## Flow

```mermaid
flowchart TD
  A[Request arrives] --> B[Data Engineering Manager (DEM) checks the semantic layer and BI tool]
  B --> C{Can DEM answer with confidence?}
  C -->|Yes| D[Reply in chat; no Data Request]
  C -->|No, more work needed| E[Create or update Data Request]
  E --> F{Classify request}
  F -->|Error or discrepancy| G[Data Issue Investigation routine]
  F -->|Other request or new development| H[Data Request Feasibility Review routine]
  G --> I[Coding agent investigates and records evidence]
  H --> I
  I --> J[Completion trigger notifies DEM]
  J --> K[DEM checks claims with independent BI queries]
  K --> L{Agree on score and blockers?}
  L -->|No| M[Escalate conclusions, disagreement and options to engineer]
  L -->|Yes; score at most 40 and no critical blocker| N[Coding agent changes code, runs tests and opens PR]
  L -->|Score above 40 or critical blocker| M
  N --> O[DEM updates Data Request and links PR]
  O --> P[Engineer approves merge and production deployment]
  P --> Q[DEM checks successful production run in CI/CD]
  Q --> R[DEM informs requester and follows up]
```

## Safety gate

DEM and the coding agent review the evidence together and agree on the scorecard. The LLM Council can add perspectives and dissent, but cannot set the score, clear a blocker or authorize code changes. A score of **40 or lower** with **no critical blocker** allows the coding agent to implement repository changes, run the relevant tests and open a PR. If the score is higher, a critical blocker applies, or DEM and Claude cannot agree, DEM escalates the evidence, points of agreement and disagreement, the Council's perspective and options to the engineer.

When a feasibility assessment is also present, keep its score separate: feasibility is higher when a request is more ready to build; the fix score is lower when a change is simpler and safer. Only the agreed fix score is used for the code-write gate.

The coding agent cannot merge a PR, deploy to production or make direct production or infrastructure changes. The engineer approves the merge and deployment. DEM treats a change as deployed only after the CI/CD workflow reports a successful production deployment, not just because the PR was merged.

## What goes on the Data Request

- The request restated in operational terms and any questions for the requester.
- The investigation findings, evidence and confidence level.
- DEM's claim-by-claim verification, including anything the investigation missed.
- The agreed score, blocker status and decision, or the disagreement and escalation options.
- Progress updates and the PR link when implementation is allowed.
- Deployment status and requester follow-up after the production run succeeds.

Every reported number includes its source and freshness. A hypothesis is labelled as such; agents do not present unqueried estimates as measured facts.

## Files

- [`prompt-investigation.md`](prompt-investigation.md): coding-agent investigation and conditional implementation instructions.
- [`prompt-verification.md`](prompt-verification.md): DEM verification and decision instructions.
- [`scorecard.template.md`](scorecard.template.md): shared evidence, score and blocker record.
- [`config.example.yaml`](config.example.yaml): tool mappings and safety thresholds to adapt.
