# Grok agent profiles

This folder documents two distinct agents that share a platform but have different responsibilities. Their examples use generic tool roles and Jinja placeholders so readers can map them to their own environment.

| Profile | Main responsibility |
|---|---|
| [Data Engineering Manager (DEM)](dem/README.md) | Handles data-question triage, Data Requests, investigation coordination and verification. |
| [Data Engineering Assistant (DEA)](dea/README.md) | Supports its owner with work and personal routines, including observability analysis, PR reviews and technology research. |

Schedules, connector names, project identifiers, access scopes and notification destinations belong in each deployment's configuration. The profile describes behavior and boundaries; it does not provision integrations.
