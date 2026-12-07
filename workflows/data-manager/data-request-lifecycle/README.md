# Data request lifecycle with DEM

This workflow describes how the **Data Engineering Manager (DEM)** handles requests, from the first question through investigation and follow-up. Alerts may come from the **Data Engineering Assistant (DEA)**. The examples use Slack, Notion, Metabase, GitHub and AWS as replaceable tool roles; adapt them to your own services.

## When it runs

Requests can arrive through a form, a direct message to the Data Engineering Manager (DEM), a mention in the team chat, or an observability alert from the Data Engineering Assistant (DEA). Requests that need investigation or engineering work are tracked in the team's request system. A chat question that DEM can answer with confidence from the BI tool is answered in chat and does not create a request.

## Workflow

1. **Understand the ask.** DEM checks the requester's role and team context, the semantic definitions, and any supplied dashboard or query. If the request is unclear, DEM asks the requester for the missing details.
2. **Try a read-only answer.** DEM identifies the relevant governed tables, using the semantic layer or asking the requester when needed, then checks the result with the BI query tool. If the answer or explanation is clear, DEM replies directly. If data is missing, a discrepancy remains, or a change is needed, DEM creates a request in `new` state.
3. **Delegate investigation.** Data errors and discrepancies go to the incident-investigation routine. New developments and other requests go to the feasibility-review routine. Both investigate and recommend; neither routine deploys a change.
4. **Verify and agree.** When the coding agent finishes, it notifies DEM. DEM independently checks the important claims with read-only BI queries, records agreements, disagreements and missed points, and discusses the scorecard with the coding agent.
5. **Choose the safe path.** Autonomous implementation is allowed only when the agreed score is at most `{{ autonomy.max_score }}` and no critical blocker applies. The blocker list is in the Jinja configuration. If the agents disagree, or a blocker applies, DEM sends the evidence, disagreement and options to the human engineer for a decision.
6. **Implement behind a pull request.** For an agreed safe change, the coding agent creates a branch linked to the request, edits code, runs tests and opens a pull request. DEM updates the request with progress and the pull request link, then waits for the engineer's approval and deployment.
7. **Confirm production.** DEM checks both the pull request merge and a successful production deployment run in the CI/CD system. A merge alone does not count as a deployment. DEM then tells the requester when the change should take effect, based on the next relevant job run.
8. **Close the loop.** The next day, DEM asks the requester whether the issue is resolved. If it is not, DEM resumes investigation on the same request and informs the engineer. If the requester confirms resolution, DEM closes an open request. If there is no reply after `{{ follow_up.working_days_before_final_notice }}` working days, DEM sends a final notice; after `{{ follow_up.working_days_after_final_notice }}` more working day without a reply, DEM closes the request and notifies the requester.

## Autonomy boundary

The scorecard's maximum score is configurable. Any critical blocker overrides the score and requires a human decision. Autonomous work can change code, run tests and open a pull request. Only the human engineer approves merges, production deployments and production changes.

## Tool flow

The editable Mermaid source is in [`workflow.mmd`](workflow.mmd). This diagram uses basic Mermaid flowchart syntax and tool names as text labels, without external images or icon packs.

```mermaid
flowchart LR
    intake["Slack: form, DM, team mention, or DEA alert"] --> dem["Data Engineering Manager (DEM): classify and clarify"]
    dem --> metabase["Metabase: read-only query"]
    metabase --> confident{"Can DEM answer confidently?"}

    confident -->|Yes| answer["Reply in the Slack conversation; no Data Request"]
    confident -->|No: more work needed| notion["Create a Data Request in Notion: New"]

    notion --> claude["Claude Code: incident investigation or feasibility review"]
    claude --> verify["DEM verifies findings and records omissions"]
    verify --> score{"Within the score limit and no critical blocker?"}

    score -->|Safe to implement| pr["Claude edits code, runs tests, opens a GitHub PR"]
    score -->|Disagreement or blocker| engineer["Human engineer decides"]
    pr -->|Wait for approval| engineer
    engineer -->|Approved merge and deployment| aws["AWS production deployment"]
    aws -->|Successful deployment run| followup["DEM tells requester when the fix should take effect"]
    followup --> resolved{"Resolved on next-day check?"}
    resolved -->|Yes| close["Close the Data Request"]
    resolved -->|No: resume the same request| notion
```

## Adapt it

Start with [`config.example.yaml`](config.example.yaml). It contains illustrative values only. Replace the tool roles, request states, score threshold, blockers and follow-up intervals with values confirmed for your project. Jinja placeholders are configuration points; changing a tool name alone does not create a connector or translate its API calls.

## Privacy when publishing

Use role names instead of employee names, synthetic examples instead of customer records, and generic resource identifiers instead of company infrastructure names. Review query examples, screenshots, metrics and incident descriptions for combinations that could identify an organization. Keep secrets and access identifiers out of templates.

## Evidence and scope

This is a documented workflow, not a turnkey integration. The current implementation depends on the selected chat, request tracker, BI, code-hosting and cloud tools and their permissions. The scorecard, safety rules and deployment checks must be implemented in the surrounding agent prompts and integrations.
