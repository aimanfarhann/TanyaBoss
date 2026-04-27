# TanyaBoss — Implementation Plan

4-week part-time build, ~15-20 hours/week. Each week has phases, not strict day boundaries — life happens.

## §6.1 Plan overview

| Week | Theme | Deliverable |
|---|---|---|
| Week 1 | Foundation | Repo, schemas, deployed scaffolding |
| Week 2 | Agent core | Working agent loop with tools, persisted conversations |
| Week 3 | Frontend | Customer chat + owner dashboard |
| Week 4 | Polish + demo | Edge-case testing, analytics, recording, resume bullets |

**Hard rule**: deploy infra (Vercel + Railway) by end of Week 1. Late-stage deployment surprises are the #1 cause of side-project death.

## §6.2 Week 1 — Foundation

### Phase 1A: Repo + tooling (Days 1-2)
- [ ] Initialize monorepo: `apps/api/`, `apps/web/`, root `package.json`
- [ ] Backend scaffolding: FastAPI, `uv` for deps, `ruff` config, `pytest` skeleton
- [ ] Backend `Dockerfile` for Railway deploy + reproducibility
- [ ] Root `docker-compose.yml` for local dev (FastAPI + Postgres)
- [ ] Frontend scaffolding: Next.js 15 App Router, TypeScript, Tailwind, shadcn/ui init
- [ ] `.env.example` + secret-management approach documented

### Phase 1B: Database + schemas (Days 3-4)
- [ ] SQLModel definitions for all 6 tables (per [03-data-model.md](./03-data-model.md))
- [ ] Alembic config + initial migration (`001_initial.py`)
- [ ] Seed script for 3 demo businesses with rich data:
  - Kopitiam Bestari (kopitiam-bestari) — traditional kopitiam
  - Mamak Setapak (mamak-setapak) — 24-hour mamak
  - Café 24 (cafe-24) — modern café
- [ ] ~10 FAQ entries per business (mix of BM/EN questions)

### Phase 1C: Auth + deploy (Days 5-7)
- [ ] Auth.js v5 + Resend integration on frontend
- [ ] Magic-link flow working locally (one demo owner per business)
- [ ] FastAPI session validation middleware
- [ ] Deploy to Vercel + Railway
- [ ] Verify live URLs work end-to-end (frontend can hit backend, backend can hit DB)

**Week 1 success criteria:**
- Live demo URL serving Next.js (even if just a "hello world" + login)
- Backend health endpoint reachable
- Database has all 6 tables and 3 seeded businesses
- One owner per business can log in via magic link

## §6.3 Week 2 — Agent core

### Phase 2A: System prompt + tools (Days 8-9)
- [ ] System prompt builder (`agent/system_prompt.py`)
- [ ] Tool: `lookup_business_info` (typed enum field, queries `businesses` table)
- [ ] Tool: `search_faqs` (Postgres FTS query, relevance scoring)
- [ ] Tool: `escalate_to_owner` (writes `escalations` row, updates conversation status)
- [ ] Unit tests for each tool independently

### Phase 2B: Agent loop (Days 10-11)
- [ ] Agent loop in `agent/runner.py` (vanilla Anthropic SDK)
- [ ] Tool registry + tool dispatcher
- [ ] Message persistence at every step (user, assistant, tool calls, tool results)
- [ ] Conversation resume from `customer_session_id`

### Phase 2C: API endpoint + integration tests (Days 12-14)
- [ ] `POST /api/chat/{tenant_slug}` endpoint
- [ ] `WebChannel` adapter wiring HTTP → agent loop
- [ ] Integration test: full happy-path conversation
- [ ] Integration test: escalation triggers correctly
- [ ] Manual smoke test against all 3 seeded businesses

**Week 2 success criteria:**
- `curl POST /api/chat/kopitiam-bestari` returns sensible answers
- Escalations show up in the database
- All tools have unit tests; happy-path + escalation have integration tests

## §6.4 Week 3 — Frontend

### Phase 3A: Customer chat widget (Days 15-17)
- [ ] Public chat page at `/chat/[slug]`
- [ ] Chat UI components: message list, input box, typing indicator, loading state
- [ ] `customer_session_id` cookie management (anonymous, per-tenant scoped)
- [ ] Mobile-first layout — must look good on phone
- [ ] Embeddable iframe build (separate route at `/embed/[slug]`)

### Phase 3B: Owner dashboard — KB editor (Days 18-19)
- [ ] Dashboard layout with nav (KB · Conversations · Escalations · Settings)
- [ ] KB editor: structured fields form (RHF + Zod validation)
- [ ] FAQ CRUD: list, create, edit, delete

### Phase 3C: Owner dashboard — conversations + escalations (Days 20-21)
- [ ] Conversation list page (paginated, filterable by status)
- [ ] Conversation detail view with full message trace (tool calls collapsible)
- [ ] Escalations queue with resolve action + owner notes
- [ ] Generate TS types from FastAPI OpenAPI for typed API client

**Week 3 success criteria:**
- A customer can have a full chat on the live URL on a phone
- An owner can log in, edit their KB, and see live conversations
- Escalations queue is functional

## §6.5 Week 4 — Polish + demo prep

### Phase 4A: Edge-case hardening (Days 22-23)
- [ ] Run full evaluation suite (per [04-agent-design.md §4.10](./04-agent-design.md))
- [ ] Fix top 3-5 issues by impact
- [ ] BM/EN/Manglish smoke testing across all 3 businesses
- [ ] Adversarial testing: prompt injection, abuse, off-topic

### Phase 4B: Owner analytics (Day 24)
- [ ] Owner dashboard home: questions today, escalations open, top FAQ tags
- [ ] Simple charts (recharts is fine; nothing fancy)

### Phase 4C: Demo prep (Days 25-28)
- [ ] Repo root `README.md` (run locally + architecture summary)
- [ ] Refine demo data — make Kopitiam Bestari feel real
- [ ] Screen recording: 90-second demo walkthrough
- [ ] Resume bullet points (3-5) drafted and reviewed
- [ ] LinkedIn post draft (optional but recommended for visibility)

**Week 4 success criteria:**
- Eval suite passes targets (§4.10)
- Demo URL is polished enough to send to a hiring manager unprompted
- Resume bullets are written, tested in 1-2 mock interviews

## §6.6 Risks + contingencies

| Risk | Likelihood | Mitigation |
|---|---|---|
| Auth.js v5 + FastAPI integration eats more time than expected | Medium | Fallback: replace magic link with simple email+password for v1; ADR amendment |
| Anthropic API rate limits during testing | Low | Use Haiku for unit/integration tests, Sonnet only for manual smoke + eval |
| Postgres FTS recall is poor on BM queries | Medium-High | Pre-built shortlist of synonyms per business; OR fast-track pgvector to v1 |
| Week 3 frontend balloons | High | Cut conversation list, keep only escalations queue + KB editor |
| Week 4 squeezed by life events | Medium | Cut analytics; demo recording + resume bullets are non-negotiable |

## §6.7 "When you fall behind" protocol

If at end of Week N you haven't hit success criteria:

1. **Don't compress the next week.** Compressing creates burnout, not throughput.
2. **Cut from the back, not the middle.** Drop Week 4 polish before cutting Week 2 core.
3. **Re-run the scope conversation.** With your assistant (or solo), reduce v1 explicitly.
4. **Document the cut.** Add an ADR amendment so the cut is intentional, not silent decay.

## §6.8 Definition of "v1 done"

- Live URL works on mobile + desktop
- All three demo businesses respond accurately to representative questions
- Escalation surfaces correctly when triggered
- Owner can edit KB and see updates in next conversation
- Eval suite hits §4.10 targets
- README explains how to run locally
- 3-5 resume bullet points are written and tested
