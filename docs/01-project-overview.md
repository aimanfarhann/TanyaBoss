# TanyaBoss — Project Overview

## Elevator pitch

TanyaBoss is an AI-powered FAQ assistant for Malaysian F&B businesses. Owners feed it their menu, hours, halal status, location, and FAQs. Customers chat with it on the business's website in Bahasa Malaysia or English. The agent answers from the knowledge base and **escalates to the owner** when it can't answer confidently — that's the "tanya boss" behaviour the name encodes.

## Who it's for

| Audience | Role |
|---|---|
| **F&B SME owner** | Sets up the knowledge base, reviews escalated questions, edits FAQs |
| **Customer** | Visits the business's site, asks questions in BM/EN, gets answers |

Typical owner: kedai kopi, café, mamak, restoran kecil — businesses that field the same WhatsApp/Instagram questions all day.

## Problem

F&B owners spend significant time answering repetitive questions ("buka tak hari ni?", "halal ke?", "ada parking?", "boleh delivery?"). Existing options are weak:

- **Generic chatbots** lack local context and natural BM/Manglish handling
- **Decision-tree flows** break the moment a customer phrases a question unexpectedly

TanyaBoss uses a tool-using LLM agent grounded in per-business data, so it answers naturally in BM/EN and explicitly hands off to the owner when uncertain — instead of hallucinating.

## Goals

This is a **portfolio/learning project**, not a startup.

1. **Resume signal** — demonstrate agentic AI patterns (tool use, escalation, conversation context) and modern full-stack practice (FastAPI + Next.js + Postgres)
2. **Skill expansion** — layer TypeScript/Next.js on top of an existing Python/Flask base
3. **Deployable demo** — a working URL that interview panels can poke at

Explicit non-goals: real paying customers, real F&B businesses using it in production, monetization.

## Scope

### In scope (v1)
- Tool-using AI agent with 3 tools: `lookup_business_info`, `search_faqs`, `escalate_to_owner`
- Web chat widget (mobile-first, embeddable iframe)
- Owner dashboard: KB CRUD, conversation review, escalations queue
- Multi-tenant: 3 seeded demo businesses (Kopitiam Bestari, Mamak Setapak, Café 24)
- Auth: magic-link login for owners
- All conversations persisted

### Out of scope (deferred)
- WhatsApp integration (channel-agnostic core makes this a v2 add)
- Order taking (state machines + payment + kitchen integration — different problem)
- Social media post generation
- Sales/analytics reports beyond basic counters
- Voice or image input
- Real billing/subscription for the SaaS itself
- Languages beyond BM and EN

## Timeline

4 weeks part-time. See [06-implementation-plan.md](./06-implementation-plan.md).

## Success criteria for v1

- ✅ Demo URL is live and functional
- ✅ All three demo businesses respond accurately to representative customer questions
- ✅ Escalation surfaces correctly in the admin dashboard when triggered
- ✅ Owner can edit KB and see changes reflected in the next conversation
- ✅ Repo root README explains how to run locally
- ✅ Resume bullet points written and tested in 1–2 mock interviews

## Roadmap beyond v1

Deferred deliberately, not forgotten:

| Item | Earliest version | Notes |
|---|---|---|
| WhatsApp Business API integration | v2 | Channel-agnostic core makes this additive |
| Order-taking flow | v2 | Requires state machine + payment + kitchen routing |
| Postgres RLS for tenant isolation | v1.5 | Defense-in-depth security upgrade |
| pgvector for FAQ semantic search | v1.5 | When any business exceeds ~50 FAQs |
| Languages beyond BM/EN | v2 | Mandarin, Tamil are obvious for Malaysia |
| Owner-facing analytics | v2 | Question frequency, peak hours, intent buckets |
