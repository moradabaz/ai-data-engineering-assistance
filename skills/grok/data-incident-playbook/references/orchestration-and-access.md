# Orchestration and access

> **Fiction notice:** All resource names, permission examples and execution details below are invented.

Use this reference when data is stale because a job, schedule, build or pipeline did not run, or when it fails with an access error.

## Checks

1. Confirm the expected schedule and the most recent execution, including timezone and disabled state.
2. Trace the invocation path from scheduler to orchestrator to job. Check that the correct resource is referenced at every step.
3. For an access error, identify the caller identity, requested action and exact resource scope. Compare with the least-privilege policy expected for that step.
4. Compare declared configuration with live state only through approved read-only access. Record drift as evidence; do not apply changes.
5. Check empty-path and repeat-run behavior, retries, timeouts, failure notifications and downstream dependencies.
6. For a recently changed deployment package or shared library, verify that the deployed artifact matches the source revision.

## Fictional example

An invented daily pipeline has no runs for two days. The job itself succeeds when started manually. The schedule rule exists, but its configured target references an older state-machine name. This points to an invocation-path hypothesis; confirm the target and execution history before proposing a configuration fix.

## Common traps

- Assuming a job is idle because it has no recent runs before checking its consumers and schedule.
- Diagnosing an access issue from the error text alone without identifying the caller and resource.
- Assuming a permission policy in source control matches the live policy.
- Applying infrastructure from an incident skill. Diagnosis and authorization are separate steps.
