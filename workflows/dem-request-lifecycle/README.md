# Data request lifecycle with DEM

This workflow describes how a data engineering manager agent handles requests, from the first question through investigation and follow-up. **DEM** means Data Engineering Manager. The examples use Slack, Notion, Metabase, GitHub and AWS as replaceable tool roles; adapt them to your own services.

## When it runs

Requests can arrive through a form, a direct message to DEM, a mention in the team chat, or an observability alert from another assistant. Requests that need investigation or engineering work are tracked in the team's request system. A chat question that DEM can answer with confidence from the BI tool is answered in chat and does not create a request.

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

The Mermaid source is in [`workflow.mmd`](workflow.mmd). GitHub renders the diagram below; other Mermaid viewers need version 11.3 or later for image nodes. Tool logos load as SVGs from Iconify's public API, so rendering the logos requires an internet connection.

```mermaid
flowchart LR
    requester["Requester<br/>Form · DM · team mention · alert"]

    slack@{ img: "https://api.iconify.design/logos/slack.svg", label: "Slack", pos: "b", h: 42, constraint: "on" }
    dem@{ img: "https://api.iconify.design/logos/grok.svg", label: "Grok · DEM", pos: "b", h: 42, constraint: "on" }
    metabase@{ img: "https://api.iconify.design/logos/metabase.svg", label: "Metabase", pos: "b", h: 42, constraint: "on" }
    notion@{ img: "https://api.iconify.design/logos/notion-icon.svg", label: "Notion · Data Request", pos: "b", h: 42, constraint: "on" }
    claude@{ img: "https://api.iconify.design/logos/anthropic-icon.svg", label: "Claude Code", pos: "b", h: 42, constraint: "on" }
    github@{ img: "https://api.iconify.design/logos/github-icon.svg", label: "GitHub · pull request", pos: "b", h: 42, constraint: "on" }
    aws@{ img: "https://api.iconify.design/logos/aws.svg", label: "AWS · production", pos: "b", h: 42, constraint: "on" }

    answer["Reply in chat<br/>No Data Request"]
    verify["DEM verifies findings<br/>and records omissions"]
    score{"Agreed scorecard<br/>≤ configured threshold<br/>No critical blocker?"}
    engineer["Human engineer<br/>Decision and approval"]
    followup["DEM tells requester<br/>when the fix should take effect"]
    resolved{"Resolved next day?"}
    close["Close the Data Request"]

    requester -->|request + context| slack
    slack -->|all intake paths| dem
    dem -->|check data| metabase
    metabase -->|clear answer| answer
    answer --> slack
    metabase -->|missing data · discrepancy · change| notion
    notion -->|incident or feasibility review| claude
    claude -->|completion trigger + findings| verify
    verify -->|compare evidence · agree| score
    score -->|safe to implement| github
    score -->|disagreement or blocker| engineer
    github -->|wait for human approval| engineer
    engineer -->|approved merge + deployment| aws
    aws -->|successful production run| followup
    followup --> resolved
    resolved -->|yes| close
    resolved -->|no · resume same request| notion

    classDef tool fill:#fff,stroke:#64748b,stroke-width:1.5px,color:#111827
    classDef human fill:#fff7ed,stroke:#c2410c,stroke-width:1.5px,color:#7c2d12
    classDef decision fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a
    class slack,dem,metabase,notion,claude,github,aws tool
    class engineer human
    class score,resolved decision
```

## Adapt it

Start with [`config.example.yaml`](config.example.yaml). It contains illustrative values only. Replace the tool roles, request states, score threshold, blockers and follow-up intervals with values confirmed for your project. Jinja placeholders are configuration points; changing a tool name alone does not create a connector or translate its API calls.

## Privacy when publishing

Use role names instead of employee names, synthetic examples instead of customer records, and generic resource identifiers instead of company infrastructure names. Review query examples, screenshots, metrics and incident descriptions for combinations that could identify an organization. Keep secrets and access identifiers out of templates.

## Evidence and scope

This is a documented workflow, not a turnkey integration. The current implementation depends on the selected chat, request tracker, BI, code-hosting and cloud tools and their permissions. The scorecard, safety rules and deployment checks must be implemented in the surrounding agent prompts and integrations.
