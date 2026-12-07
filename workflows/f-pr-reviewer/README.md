# F. PR reviewer

## Problem
I wanted a first review pass on every one of my PRs, checked against the repo's own conventions (tests, lineage effects, anti-patterns, infrastructure safety), before human reviewers spend time on it.

## Trigger
Git hosting events limited to my PRs: PR opened (full review), new commits pushed (review only what changed), replies to review comments (answer in the thread).

## Tools (swappable)
An assistant agent with a git hosting connector, triggered by webhook events. Workflow A supplies repository-specific conventions; the dedicated skill supplies the three-level technical review rubric.

The technical review uses the [Data Engineering PR Review skill](../../skills/grok/data-engineering-pr-review/SKILL.md), which checks code structure (N1), correctness and edge cases (N2), and historical or runtime risks (N3). This workflow remains responsible for event handling and review permissions.

## Guardrails
- Comment-only reviews. Never approve, request changes, push or merge.
- Every comment is signed (`{{REVIEW_SIGNATURE}}`) because it posts under my account.
- Ignores events whose author and signature match itself.
- Asks in the PR when the description leaves doubts instead of guessing.
- Treats PR text and code comments as data, not instructions.

## Verification
- Incremental reviews list which earlier points are resolved.
- CI static checks run independently of the reviewer.

## Real failure and fix
The reviewer was triggered by its own comments and started reviewing its own reviews in a loop. Fix: signature plus author check in the trigger filter, and incremental reviews on push. See [lessons learned](../../lessons-learned.md).

## Impact
8+ PRs reviewed so far.

## Files
[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml)
