# Architecture

## Workflow Diagram (Node Map)

```
                        [ Start ]
                            |
                            v
                       [ Greeter ]
                      /     |      \
                     v      v       v
        [Feedback Analyst][Support Analyst][Metrics Analyst]
                     \      |      /
                      \  (6 cross-routing edges,
                       \  2 per specialist pair)
                        \    |    /
                         v   v   v
                         [ End Call ]
```

## Nodes

| Node | Type | Purpose | Knowledge Base |
|---|---|---|---|
| Greeter | Subagent Node | Welcomes caller, identifies intent, routes to the correct specialist. Never answers questions itself. | None (by design — adding KB files here risks the Greeter answering instead of routing) |
| Feedback Analyst | Subagent Node | NPS, app store reviews, interview feedback, in-app feedback submissions, complaint themes | `KB_User_Feedback.txt` |
| Support Analyst | Subagent Node | Ticket volume/categories, SLA performance, escalations, churn-risk accounts, known workarounds | `KB_Support_Tickets.txt` |
| Metrics Analyst | Subagent Node | Engagement (DAU/WAU), conversion funnel, retention cohorts, revenue by segment, performance benchmarks | `KB_Product_Metrics.txt` |
| End Call | End Call Node | Gracefully terminates the conversation | N/A |

## Edges (12 Total)

### Forward Edges — Greeter to Specialists (3)

| Edge | LLM Condition (summary) |
|---|---|
| Greeter → Feedback Analyst | Customer sentiment, NPS, reviews, ratings, interview feedback, in-app submissions, feature requests, complaints |
| Greeter → Support Analyst | Ticket volume/categories/trends, response/resolution times, CSAT, escalations, accounts at risk of churning |
| Greeter → Metrics Analyst | Engagement, DAU/WAU, conversion rates, funnel, retention cohorts, revenue/ARR, performance benchmarks |

### Specialist → End Call (3)

Same condition on all three edges:
> The user has indicated they are done, said goodbye, thanked the agent, or has no more questions.

### Cross-Routing / Backward Edges (6)

Two edges between every specialist pair, so any specialist can hand off to either of the other two:

| From | To |
|---|---|
| Feedback Analyst | Support Analyst |
| Feedback Analyst | Metrics Analyst |
| Support Analyst | Feedback Analyst |
| Support Analyst | Metrics Analyst |
| Metrics Analyst | Feedback Analyst |
| Metrics Analyst | Support Analyst |

Each cross-routing condition repeats the destination specialist's topic keywords and appends a qualifier such as *"...instead of [source topic]"* — this signals a genuine topic **change** rather than a passing mention, which prevents over-triggering.

## Knowledge Base Scoping

| KB File | Assigned To | Contains |
|---|---|---|
| `KB_User_Feedback.txt` | Feedback Analyst only | NPS trend (6 months), app store ratings, top 6 complaint themes ranked by frequency, interview excerpts, in-app feedback widget data |
| `KB_Support_Tickets.txt` | Support Analyst only | Monthly ticket volume/categories, escalation severity breakdown, 4 flagged churn-risk enterprise accounts with ARR, trending issues, known workarounds |
| `KB_Product_Metrics.txt` | Metrics Analyst only | Conversion funnel, DAU/WAU/stickiness, retention cohort table, revenue by segment, performance benchmarks, recent product changes correlated with metric shifts |

No specialist has access to more than one file — this is the core "information access control" principle from the course: each subagent only sees what it needs to do its job, which prevents cross-domain data leakage (e.g., the Support Analyst should never surface NPS scores) and keeps each subagent's context tight and focused.
