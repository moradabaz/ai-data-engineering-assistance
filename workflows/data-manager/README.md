# Data Manager workflows

These workflows describe DEM's request intake, query boundaries and collaboration with Claude.

- [Data-query scope contract](data-query-scope-routing-contract/README.md): choose approved sources and definitions for direct answers and independent verification.
- [Data Request lifecycle](data-request-lifecycle/README.md): route requests from chat or forms through resolution and requester follow-up.
- [Triage, investigation and verification](triage-investigation-verification/README.md): agree on evidence and a scorecard before Claude can implement a permitted code change.
- [Event-driven failure response](event-driven-failure-response/README.md): alerts for failed DAGs, Step Functions, dbt tests or daily builds trigger investigation and a high-priority Data Request.

DEM is a Grok agent. It has read-only analytics access; the human owner retains final approval for merge and deployment.
