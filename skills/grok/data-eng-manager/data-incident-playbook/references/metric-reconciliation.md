# Metric and billing reconciliation

> **Fiction notice:** All names, amounts, models and scenarios below are invented.

Use this reference when a revenue, usage, balance or billing metric disagrees with a report or expected total.

## Checks

1. Write down the metric definition, period, grain, currency, sign convention and included statuses.
2. Trace the value from source events or transactions into the governed model. Verify the unit conversion at each boundary.
3. Check how adjustments, refunds, discounts, upgrades, credits and partial periods are represented.
4. Confirm deterministic selection when several events share a date or priority.
5. Compare the smallest affected sample with the complete affected period. Report the measured difference and coverage.
6. If two business definitions conflict, present both and request the configured owner's decision.

## Fictional example

An invented report shows `€120` for one customer-month while the model shows `€1.20`. A source-system change may have changed the unit from cents to whole currency units. Verify the source payload, model conversion and affected dates; do not multiply every row until the change boundary is confirmed.

## Common traps

- Mixing recurring revenue with one-time charges.
- Applying an adjustment twice in separate models.
- Using the latest plan snapshot to explain a historical period.
- Summing signed ledger entries without checking whether spend is stored as a negative value.
- Comparing totals with different customer or partner scopes.
