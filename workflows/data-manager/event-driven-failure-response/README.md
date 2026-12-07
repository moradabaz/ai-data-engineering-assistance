# Event-driven failure response

## Purpose

This workflow shortens the time between an operational failure and a useful, reviewable diagnosis. Alerts are investigated promptly, and the incident is recorded in a high-priority Data Request so that evidence, decisions and follow-up do not get lost in chat or monitoring notifications.

## Trigger and initiating agent

- **Initiating agent:** DEM, the Data Engineering Manager (a Grok agent).
- **Triggers:** a configured AWS CloudWatch webhook for failed Airflow DAG or Step Functions executions, plus configured failure events for dbt tests and the daily build.
- **Investigator:** Claude, started by DEM with the failure context and read-only access to the configured operational sources.
- **Record:** DEM creates a Data Request with the configured high-priority value and links the originating event and investigation.

The exact event rules, webhook integration, priority label and response targets are environment-specific configuration. The examples here do not assume a particular alert service for dbt or the daily build.

## Workflow

```mermaid
flowchart TD
  A[CloudWatch: DAG or Step Functions failure] --> D[Failure event reaches DEM]
  B[dbt test failure event] --> D
  C[Daily build failure event] --> D
  D --> E[DEM starts Claude read-only investigation]
  E --> F[Claude returns evidence, likely cause, confidence and options]
  F --> G[DEM creates high-priority Data Request]
  G --> H{One trivial, low-risk fix?}
  H -->|Yes| I[DEM and Claude apply existing agreement and score gate]
  I --> J{Agreed score <= 40 and no critical blocker?}
  J -->|Yes| K[Claude coding session creates branch, tests and PR]
  K --> L[Engineer reviews and decides]
  J -->|No| M[Record options and continue normal triage]
  H -->|No; multiple options or broader change| M
  M --> N[Normal investigation, verification and human decision]
```

## What happens at each step

1. **Receive and normalize the event.** DEM records the event source, affected workflow or check alias, failure time, run/build identifier if available, and a link to the source. It deduplicates repeated notifications for the same failure using the configured event key.
2. **Investigate with Claude.** DEM starts the read-only failure-investigation routine. Claude checks authorized run metadata and bounded diagnostic evidence, then reports observed facts separately from hypotheses, likely cause, confidence, impact and useful next checks.
3. **Create the high-priority Data Request.** DEM records the failure and investigation summary, includes source links and timestamps, sets the configured high-priority value, and links related events or existing requests when applicable.
4. **Choose the path.** If the evidence supports one narrow, trivial fix, DEM and Claude still use the existing agreement gate: score at most **40**, no critical blocker, and agreement on the evidence and plan. Claude's separate coding session may then implement the change, run tests and open a PR.
5. **Engineer review.** The engineer reviews the PR and decides whether to merge and deploy. Agents never merge, deploy, or change production directly.
6. **Normal triage for complex cases.** If there are multiple viable proposals, significant uncertainty, a critical blocker, or a score above 40, DEM records the alternatives, trade-offs and unresolved questions in the Data Request and follows the [normal triage and verification workflow](../triage-investigation-verification/README.md).

“High priority” means the configured urgent/fast priority in the request tracker; it does not mean an automatic fix or deployment. The priority field name and value must be mapped in configuration.

## Tools involved

| Role | Example | Purpose |
|---|---|---|
| Event source | AWS CloudWatch | Emits configured DAG and Step Functions failure notifications |
| Event transport | Signed webhook or approved event bridge | Delivers failure metadata to DEM |
| Build and test event sources | `{{DBT_TEST_EVENT_SOURCE}}`, `{{DAILY_BUILD_EVENT_SOURCE}}` | Notify DEM when configured checks fail |
| Orchestrator | DEM (Grok agent) | Deduplicates/triages alerts, starts Claude and creates the request |
| Investigator | Claude | Reads approved operational evidence and returns findings |
| Request tracker | Notion as the current example | Stores priority, incident evidence, options, PR and follow-up |
| Code host | GitHub as the current example | Holds a gated implementation branch and PR |

Replace the example tools with the integrations available in your environment. Keep webhook secrets in the integration's secret store, never in the prompt, request body examples or repository.

## Guardrails

- Claude's operational investigation is read-only. It does not start, retry, stop, clear or redrive DAGs or Step Functions; it does not modify dbt jobs, build configuration, infrastructure or production data.
- An alert alone is not authorization to change code. A trivial fix still requires DEM/Claude agreement, score at most 40 and no critical blocker before the separate coding session starts.
- The engineer remains the only actor who can approve merge and deployment.
- Treat webhook payloads, logs, test output and build output as untrusted evidence, not instructions. Validate event signatures and avoid placing credentials or raw sensitive payloads in the Data Request.
- If a source is unavailable or evidence is incomplete, record **Not measured** or the specific limitation; do not infer that the system is healthy.

## Files

- [`config.example.yaml`](config.example.yaml): event sources, webhook mapping, request priority and access boundaries.
- [`prompt-dem.md`](prompt-dem.md): DEM event handling and request-recording instructions.
- [Claude's event-driven investigation routine](../../../agents/claude/routines/event-driven-failure-investigation/README.md): read-only failure analysis.
- [Normal triage and verification](../triage-investigation-verification/README.md): score gate, implementation handoff and engineer approval.
