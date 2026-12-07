# Subscription lifecycle metrics

> **Fiction notice:** The models, states and examples below are invented. Replace them with the approved definitions for the target project.

Use this reference when a subscription, renewal or cancellation metric appears wrong. A current status can be only one part of the business rule; verify the event history and the evidence that supports the status.

## Checks

- Establish whether the metric uses a completed period or includes a partial current period.
- Compare the latest relevant lifecycle event with the event or transaction that confirms the business outcome.
- Check the grain: one entity, one contract phase, one payment or one entity-period.
- Verify grace windows and period boundaries on both sides of the comparison.
- Check that the current-period and historical models implement the same rule.
- After a proposed rule change, review both false positives and false negatives across the full affected period.

## Fictional example

A synthetic model labels account `DEMO-17` as renewed because its lifecycle table contains an `active` event. The matching synthetic payment table has no confirmed payment for that contract period. This is a **hypothesis**, not yet a conclusion. Check the event sequence, payment period and model rule before deciding whether the label is wrong.

## Common traps

- Treating an `active` status as proof of a paid renewal.
- Counting contract phases as distinct customers.
- Using different grace windows in the trigger and suppression logic.
- Fixing the current-period model but leaving the historical reconciliation path inconsistent.
- Testing only the reported example and missing other affected rows.
