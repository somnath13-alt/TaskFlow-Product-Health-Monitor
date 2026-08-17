# TaskFlow Product Health Monitor

A multi-agent voice AI system built in ElevenLabs that lets a PM/TPM query user feedback, support ticket data, and product metrics out loud — instead of manually cross-referencing three separate dashboards to answer questions like "which enterprise accounts are at risk of churning?" or "how's our conversion rate trending?"

The system uses ElevenLabs' Workflow Builder with orchestration: a non-answering Greeter node routes callers to one of three domain specialists based on intent, each specialist is scoped to its own knowledge base, and specialists can seamlessly hand off to each other mid-conversation when the caller changes topics.

---

## The Problem

TaskFlow (fictional project management SaaS, 9,764 customers, $14.88M ARR) is experiencing growing pains: support tickets up 25% month-over-month, NPS down from 45 to 38, mobile usage down 15%, and free-to-paid conversion down from 11.2% to 8.4%. The data needed to diagnose this lives across three disconnected sources — user feedback, Zendesk ticket analytics, and product metrics — and answering a cross-cutting question normally takes 30–60 minutes of manual dashboard work.

## The Solution

A 5-node, 12-edge orchestrated voice agent:

| Node | Role |
|---|---|
| **Greeter** | Identifies intent, routes only — never answers directly |
| **Feedback Analyst** | NPS, app reviews, interview feedback, in-app submissions — empathetic tone |
| **Support Analyst** | Ticket volume/categories, escalations, churn-risk accounts — operational tone |
| **Metrics Analyst** | Engagement, conversion funnel, retention, revenue — crisp, data-driven tone |
| **End Call** | Gracefully terminates the conversation |

**12 edges:** 3 forward (Greeter → each specialist), 3 to End, and 6 cross-routing edges so a caller can change topics mid-conversation without hanging up and calling back.

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full node/edge breakdown and knowledge base scoping table.

## System Prompts

All global and subagent system prompts are documented in [`docs/SYSTEM_PROMPTS.md`](docs/SYSTEM_PROMPTS.md).

## Testing & Evaluation

Manual test scenarios, two real routing bugs found and fixed during testing, and the automated Analysis-tab evaluation criteria are documented in [`docs/TESTING_AND_EVALUATION.md`](docs/TESTING_AND_EVALUATION.md).

## Knowledge Base

Three scoped, synthetic knowledge base files live in [`knowledge_base/`](knowledge_base/) — one per specialist, with no file shared across more than one subagent, enforcing information access control by design.

## Tech Stack

- **ElevenLabs Conversational AI** — Workflow Builder, subagent orchestration, LLM-condition routing
- **Knowledge Base (RAG)** — scoped per-specialist retrieval
- **Analysis Tab** — automated conversation evaluation criteria

## Key Design Principles

- **Greeter never answers** — its only job is intent detection and routing, which keeps routing accuracy high and prevents the caller from getting "stuck" with a partial answer.
- **Knowledge base scoping** — each specialist only has access to the data it needs, so a support-ticket question can never leak marketing-adjacent or metrics-adjacent detail.
- **Guardrails with explicit handoff language** — when a specialist is asked something out of scope, it names the correct specialist rather than giving a dead-end "I can't help with that."
- **Ambiguity handling** — phrases like "churn risk" can plausibly mean either an aggregate rate (Metrics) or specific at-risk accounts (Support). Rather than guessing or failing silently, the agent is instructed to ask a clarifying question.
