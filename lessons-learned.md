# Lessons learned

Real failures from running these workflows, and what I changed.

## 1. Parsing a 142 MB Spark event log inside the agent took over 20 minutes
**What happened.** During the first deep review, the agent downloaded and parsed a large event log itself. With a slow parser and a flaky network it took over 20 minutes for one log and burned tokens on work that needs no reasoning.

**Fix.** Split extraction from reasoning. A deterministic extractor (a small function or job) parses each finished run's event log into a JSON summary of a few KB (per stage: tasks, p50, p90, max duration, max/median ratio, shuffle, spill, GC). The agent reads only these summaries and table metadata. Raw logs are removed by a storage lifecycle rule, so the agent never needs delete rights. I also added per-run budgets: a maximum number of logs per job and a maximum log size unless the job is flagged.

## 2. The PR reviewer triggered itself in a loop
**What happened.** The reviewer posts under my account and is triggered by PR comment events. Its own review comments were new comment events, so it started reviewing its own reviews.

**Fix.** Every comment is signed with a fixed signature, and the trigger ignores events whose body contains that signature or whose author and content match the bot. On new commits it reviews only what changed and marks earlier points as resolved, instead of re-reviewing everything.

## 3. Silence is not "all good": the no-data alert
**What happened.** The weekly analysis depends on the collector having written rows. If the collector fails (expired session, network), an analysis that finds no new rows could report "nothing to flag".

**Fix.** The analysis checks first that rows for the expected week exist. If there are none, or the collector reported a failure, it alerts me explicitly instead of producing an empty briefing.

## 4. An agent without data access can only produce hypotheses
**What happened.** The investigation routine reads code and docs but has no live warehouse access. Its scorecards were often marked "confidence: hypothesis", and some claims (file counts, table sizes, live partition spec) were estimates.

**Fix.** A second agent with live read-only access verifies each claim and writes an agree / partly / disagree table with evidence, plus its own score on the same scale. Two independent scores and an evidence table make the escalation much easier for me to decide on. A related gap: a request for execution plans reached a routine that only investigates and scores, so no plans came back. Each routine now has one stated job, and requests are routed to the routine that can actually answer them.

## 5. Verification caught a small-file risk before a production change
**What happened.** An observability finding proposed adding a day partition to the largest event table to cut query scans. The investigation said GO.

**Fix / outcome.** The verifier measured the live table (rows per day, bytes per row, current partition spec) and computed that a day partition next to the existing hash buckets would produce files about 10x smaller than the target size, a small-file problem. It also suggested a cheaper first step (add a direct date filter in the heaviest dbt readers and measure bytes scanned). No production change was made before this was resolved.

## 6. Smaller lessons
- Compare a resource only with its own baseline, never with the average of different resources.
- Account-wide cost totals include resources that are not yours. Attribute cost per declared resource and state the method.
- Cloud aggregate metrics can report zero bytes read for jobs that do read data. A zero proves nothing.
- Evidence expires (snapshots, logs). Record it in the notes tool when you see it.
