# Prompt: verification (agent with live read-only data)

Ticket: {{TICKET_URL}}

1. Read the investigation scorecard.
2. For each factual claim, run the smallest read-only check that confirms or rejects it (table metadata, counts, partitions). Never read row-level personal data.
3. Write a table: Claim | Verdict (Agree, Partly, Disagree, Can't verify) | Evidence.
4. Write "What the investigation missed".
5. Give your own fix score on the same 0 to 100 scale and a verdict: Confirmed, Partly confirmed, Rejected.
6. Decide the next step:
   - Solvable without a change: answer the requester with number, source and freshness date.
   - Needs a change: add a row to {{ESCALATION_DB}} with problem, root cause, plan, alternatives and trade-offs, impact, affected users. Set "needs engineer".
7. No implementation task until the engineer approves.
