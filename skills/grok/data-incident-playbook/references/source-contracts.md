# Source contracts and schema changes

> **Fiction notice:** Fields, source names and values below are invented.

Use this reference when a source changes field names, types, enum values, units, timestamps, nullability or delivery timing.

## Checks

- Compare current source metadata and sample aggregates with the documented contract.
- Check for new enum values, unit changes, epoch seconds versus milliseconds, shifted timezones and changed null behavior.
- Locate the earliest layer where the unexpected value appears. Prefer correcting interpretation at the source boundary rather than repeating fixes downstream.
- Search downstream models for the same field or mapping and assess existing rows that need repair.
- Add a test or contract check that fails visibly when the source changes again. Use a warning only when the uncertainty is understood and documented.
- Check actual file or event landing time before attributing a late result to orchestration.

## Fictional example

An invented event source changes a timestamp from seconds to milliseconds. The staging model still parses it as seconds, placing new records far in the future. Compare raw-value magnitude on both sides of the change date, correct the conversion at ingestion, and quantify the historical range that needs repair.

## Common traps

- Treating a new enum as `Other` without alerting.
- Fixing the mart while leaving ingestion unchanged, so the next bootstrap reintroduces the issue.
- Trusting a documentation mapping without checking actual source values.
- Assuming a source field's unit from its name.
