# TanyaBoss — Tech Stack

Every tech choice for v1, with one-line reasoning. Contested choices link to ADRs.

## §5.1 Backend

| Layer | Choice | Reasoning |
|---|---|---|
| Language | Python 3.12+ | Plays to existing strength; dominant for AI/agent work in 2026 |
| Framework | FastAPI | Async, auto-generated OpenAPI, type hints throughout |
| ORM | SQLModel | FastAPI-aligned, less boilerplate than raw SQLAlchemy 2.0 — see [ADR-007](./adr/007-sqlmodel-over-sqlalchemy.md) |
| Migrations | Alembic | Industry standard for SQLAlchemy/SQLModel |
| Dependencies | uv | Fastest Python dep manager; replaces pip/poetry |
| AI SDK | Anthropic Python SDK (vanilla) | No LangChain — see [ADR-003](./adr/003-vanilla-sdk-over-langchain.md) |
| LLM | Claude Sonnet (latest) | Strong BM support, cost-effective for FAQ workload |
| Testing | pytest + pytest-asyncio | Standard |
| Lint/format | ruff | Replaces black + isort + flake8 in one tool |
| Containerization | Dockerfile | Backend has a Dockerfile for local-prod parity and deploy portability — works with Railway's container deploys, easy to migrate elsewhere later |

## §5.2 Frontend

| Layer | Choice | Reasoning |
|---|---|---|
| Framework | Next.js 15 (App Router) | Server components, strong 2026 hiring signal |
| Language | TypeScript 5+ | Non-negotiable for production-grade React |
| Styling | Tailwind CSS | Standard utility-first stack |
| Components | shadcn/ui | Copy-paste components, no library lock-in |
| Forms | React Hook Form + Zod | Standard combo for typed forms |
| Auth | Auth.js v5 + Resend (email magic links) | Open source, no vendor lock-in — see [ADR-008](./adr/008-authjs-over-clerk.md) |
| Package manager | pnpm | Faster, disk-efficient |
| Testing | Vitest + React Testing Library | Standard |
| Lint/format | eslint + prettier | Standard |

## §5.3 Database

| Layer | Choice | Reasoning |
|---|---|---|
| Engine | PostgreSQL 16+ | Standard relational; supports JSON columns + FTS natively |
| Multi-tenancy | Shared DB, `tenant_id` column | See [ADR-005](./adr/005-shared-db-multi-tenancy.md) |
| FAQ search | Postgres full-text search (v1) | Sufficient for <50 FAQs/business; pgvector noted as v1.5 upgrade |
| Local dev | Docker Compose (Postgres in container) | One-command spin-up; matches the production Postgres version exactly |

## §5.4 Infrastructure

| Service | Choice | Notes |
|---|---|---|
| Frontend hosting | Vercel | Default for Next.js; free tier covers v1 |
| Backend + DB | Railway | Single platform for FastAPI + Postgres; ~$5/mo |
| Email (auth links) | Resend | Free tier (100/day) sufficient for demo |
| AI inference | Anthropic API | Pay-as-you-go |
| CI/CD | GitHub Actions | Standard |

## §5.5 Estimated monthly cost (development phase)

| Service | Cost |
|---|---|
| Vercel | Free |
| Railway | ~$5–10 |
| Anthropic API | ~$5–20 (dev/demo volume) |
| Resend | Free |
| **Total** | **~$10–30/month** |

## §5.6 ADR cross-reference

| Decision | ADR |
|---|---|
| Channel-agnostic core | [ADR-001](./adr/001-channel-agnostic-core.md) |
| Tool-using agent (vs. simple RAG) | [ADR-002](./adr/002-tool-using-agent-over-rag.md) |
| Vanilla Anthropic SDK (vs. LangChain) | [ADR-003](./adr/003-vanilla-sdk-over-langchain.md) |
| Hybrid KB shape | [ADR-004](./adr/004-hybrid-knowledge-base.md) |
| Shared DB multi-tenancy | [ADR-005](./adr/005-shared-db-multi-tenancy.md) |
| Persist all conversations | [ADR-006](./adr/006-persist-all-conversations.md) |
| SQLModel ORM | [ADR-007](./adr/007-sqlmodel-over-sqlalchemy.md) |
| Auth.js (vs. Clerk) | [ADR-008](./adr/008-authjs-over-clerk.md) |
| FastAPI + Next.js split | [ADR-009](./adr/009-fastapi-nextjs-split.md) |
