# H. Agent team operating model

## Problem
When several agents write code for a team, without rules you get PRs nobody asked for, agents reviewing their own work, unclear ownership and changes merged without a human.

## Trigger
Every change written by an agent.

## Tools (swappable)
A task board, a coding agent (Claude Code cloud sessions on the latest model), a PR review bot, git hosting.

## Flow
1. An owner asks for a change; a coordinating agent opens a task card (project, agent, owner, reviewer).
2. The agent writes a plan on the card. A plan-review agent (never a human at this step) approves it. No coding session before approval.
3. The coding session runs on a branch from the integration branch; the PR is linked on the card. Session and prompt are tagged with the card number for token accounting.
4. The review bot must report 0 findings on the current HEAD, and every thread must be resolved.
5. The plan-review agent re-reviews, then the human reviewer named on the card reviews.
6. A single human approver merges and deploys. An owner never merges their own agent's PR.

## Guardrails
- Agents work only on cards they created or that were assigned to them through their owner's coordinator.
- Agents never merge, deploy, change vendors or budgets, or clone repos locally.
- Never paste secrets in prompts, environment variables, cards or chat.
- Agents never message humans directly except through the owner's coordinator.
- Default reasoning effort is high, never the maximum.

## Verification
Bot review clean on the current HEAD, resolved threads, plan review, human review, single approver.

## Rule that came from practice
A reply to a review thread is not a resolution, and an old clean bot pass does not count if a later pass found more. "Ready for human review" means 0 findings on the current HEAD and every thread resolved.

## Impact
Agent-written changes follow one auditable path. Not quantified.

## Files
[`prompt.md`](prompt.md), [`config.example.yaml`](config.example.yaml)
