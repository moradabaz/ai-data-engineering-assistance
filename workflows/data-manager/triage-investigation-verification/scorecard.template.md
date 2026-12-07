# Shared investigation scorecard

**Data Request:** {{REQUEST_URL}}

**Request type:** {{REQUEST_TYPE}}

**Updated:** {{DATE}}

## Request

- Ask:
- Who needs it and why:
- Grain and period:
- Refresh expectation:
- Consumers:
- Open questions:

## Investigation findings

| Finding or claim | Evidence and source | Confidence (hypothesis / probable / confirmed) | Notes |
|---|---|---|---|
| {{FINDING}} | {{SOURCE_AND_FRESHNESS}} | {{CONFIDENCE}} | {{NOTES}} |

Relevant code and documentation paths: `{{REPOSITORY_PATHS}}`

## Data Engineering Manager (DEM) verification

| Claim | Verdict (Agree / Partly agree / Disagree / Cannot verify) | Read-only check and evidence | Source freshness |
|---|---|---|---|
| {{CLAIM}} | {{VERDICT}} | {{CHECK_AND_RESULT}} | {{FRESHNESS}} |

**What the investigation missed:** {{MISSED_CONTEXT_OR_NONE}}

## Joint assessment

| Dimension | Weight | Assessment | Score | Evidence / rationale |
|---|---:|---|---:|---|
| Data availability | 25 | {{ASSESSMENT}} | {{SCORE}} | {{EVIDENCE}} |
| Definition clarity | 20 | {{ASSESSMENT}} | {{SCORE}} | {{EVIDENCE}} |
| Implementation effort | 25 | {{ASSESSMENT}} | {{SCORE}} | {{EVIDENCE}} |
| Risk and reach | 15 | {{ASSESSMENT}} | {{SCORE}} | {{EVIDENCE}} |
| Verification ease | 15 | {{ASSESSMENT}} | {{SCORE}} | {{EVIDENCE}} |
| **Weighted total** | **100** | | **{{SCORE}}** | |

**Agreed score:** {{SCORE}} / 100 (0 = straightforward and low risk; 100 = requires substantial human judgment)

**Effort:** {{EFFORT}}

**Biggest risk:** {{RISK}}

## Critical blockers

| Blocker | Applies? | Evidence and consequence |
|---|---|---|
| Source or required access unavailable | {{YES_NO}} | {{DETAILS}} |
| Privacy, security or compliance approval needed | {{YES_NO}} | {{DETAILS}} |
| Conflicting or undefined business metric | {{YES_NO}} | {{DETAILS}} |
| Unapproved infrastructure or material cost | {{YES_NO}} | {{DETAILS}} |
| Existing solution or duplicate request | {{YES_NO}} | {{DETAILS}} |
| Request lacks essential information | {{YES_NO}} | {{DETAILS}} |
| Other critical blocker | {{YES_NO}} | {{DETAILS}} |

## Decision

- **Agent agreement:** {{AGREE / DISAGREE}}
- **Gate:** {{PASS only if agreed score <= 40 and no critical blocker; otherwise STOP}}
- **Next step:** {{ANSWER / IMPLEMENT AND OPEN PR / ESCALATE}}
- **Reason and options:** {{RATIONALE}}
- **Engineer decision, if needed:** {{PENDING / APPROVED / CHANGES REQUESTED / REJECTED}}
- **PR:** {{PR_URL_OR_NOT_APPLICABLE}}
- **Deployment:** {{PENDING / SUCCESS / FAILED}} — {{CI_CD_RUN_LINK_OR_NOT_APPLICABLE}}
- **Requester update / follow-up:** {{STATUS}}
