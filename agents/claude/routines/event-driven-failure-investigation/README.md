# Event-driven failure investigation

## Trigger

DEM starts this routine when a configured failure event arrives: an Airflow DAG or AWS Step Functions failure delivered through the CloudWatch webhook, a dbt test failure, or a daily-build failure.

## Purpose

Use the event context to quickly establish what failed, what the available evidence supports, and whether there is one narrow remediation or several options that need normal engineering triage. Return findings to DEM so it can create or update a high-priority Data Request.

## Access and boundaries

- Read only the configured run metadata, test/build result and authorized diagnostic sources.
- Do not start, retry, stop, clear or redrive executions; do not change schedules, code, infrastructure or production data during investigation.
- Separate facts, hypotheses and unknowns. Include timestamps, source links, confidence and limitations.
- If one simple fix appears likely, describe it and its risks. Do not treat the event as permission to edit code. Implementation can happen only in a separate coding session after the existing DEM/Claude agreement gate passes.
- Never merge or deploy. The engineer reviews and decides.

## Output to DEM

Return a concise structured report containing: event identity, affected resource/check alias, observed status and time, evidence, likely cause and confidence, impact, whether one narrow fix or multiple options are indicated, recommended next step, and any missing evidence.

## Files

- [`prompt.md`](prompt.md): read-only failure investigation instructions.
- [`config.example.yaml`](config.example.yaml): authorized event context and evidence sources.
