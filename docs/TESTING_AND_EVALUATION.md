# Testing & Evaluation

## Test Scenarios

Six scenarios were run in ElevenLabs Preview, covering forward routing to each specialist, a boundary/guardrail check, and a cross-routing check.

| # | Test | Query | Result |
|---|---|---|---|
| 1 | Feedback routing | "What are customers saying about the mobile app?" | Pass — routed to Feedback Analyst, correctly cited the mobile performance complaint theme |
| 2 | Support routing | "Which enterprise accounts are at risk of churning?" | **Initial fail** — misrouted to Feedback Analyst on first attempt (see Bug #1 below) |
| 3 | Metrics routing | "How is our conversion rate trending?" | Pass — routed to Metrics Analyst, cited 8.4% (down from 11.2%) and the pricing page correlation |
| 4 | Boundary test | Asked Metrics Analyst "What are people saying in their reviews?" | Pass — politely declined, correctly offered handoff to Feedback Analyst |
| 5 | Cross-routing | Started with a support question, then asked "what's our overall retention looking like?" | Pass (after a brief silence/retry) — successfully rerouted to Metrics Analyst mid-conversation |
| 6 | Ambiguous phrasing | "What's our churn risk?" | **Initial fail** — produced a dead-end fallback response instead of routing (see Bug #2 below) |

## Bugs Found and Fixed

### Bug #1 — Churn-risk-account query misrouted at the Greeter

**Symptom:** "Which enterprise accounts are at risk of churning?" was routed to the Feedback Analyst instead of the Support Analyst on the first attempt.

**Root cause:** The edge conditions routing into Support Analyst didn't explicitly include churn-risk phrasing ("at risk," "churn risk," "risk of churning").

**Fix:** Added the phrase below to all three edges that route *into* Support Analyst (Greeter → Support, Feedback → Support, Metrics → Support):

```
...or any mention of accounts being "at risk," "churn risk," or "risk of churning."
```

**Retest result:** The same query, asked cold as the very first message in a new conversation, routed correctly to Support Analyst on the first attempt.

### Bug #2 — Ambiguous phrasing ("churn risk") produced a dead end

**Symptom:** "What's our churn risk?" triggered a generic fallback ("I don't have that in my current data") rather than routing anywhere, even though relevant data existed in the Support knowledge base.

**Root cause:** This phrase is genuinely ambiguous — it could mean the aggregate churn *rate* (owned by Metrics Analyst) or specific at-risk *accounts* (owned by Support Analyst) — and no edge condition or prompt rule handled that ambiguity.

**Fix:** Added a rule to the global system prompt instructing the agent to ask a clarifying question when phrasing is ambiguous between specialists, rather than defaulting to "I don't have that data":

```
- If a term is ambiguous between specialists (e.g. "churn risk" could
  mean the overall churn rate or specific at-risk accounts), ask a
  quick clarifying question instead of saying you don't have the data.
```

## Evaluation Criteria (Analysis Tab)

Four criteria were configured to convert the failure modes discovered during manual testing into automated, ongoing checks on every future conversation:

| Criterion Name | What It Flags |
|---|---|
| `correct_routing` | Conversations where the caller was routed to the wrong specialist, or a specialist attempted to answer instead of routing |
| `answered_from_kb_only` | Responses containing vague or fabricated claims not traceable to knowledge base content |
| `guardrails_respected` | Cases where a specialist answered an out-of-scope question directly instead of redirecting |
| `ambiguous_terms_clarified` | Cases where the agent gave up on an ambiguous query instead of asking a clarifying question or correctly resolving it from context |

## Key Takeaway

The gap between "the workflow is built correctly" (nodes and edges exist, KB files are attached) and "the workflow behaves correctly across real conversation variation" showed up almost entirely in the wording of routing conditions and prompt rules — not in the visual workflow structure itself. Evaluation criteria turn that gap-closing work from a one-time manual testing pass into an ongoing, automatic check across all future conversations.
