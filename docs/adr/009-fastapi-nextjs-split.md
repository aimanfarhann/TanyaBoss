# ADR-009: FastAPI backend + Next.js frontend (over monolithic alternatives)

## Status
Accepted (2026-04-27)

## Context
TanyaBoss can be built three ways: as a Python monolith with server-rendered HTML (Flask/FastAPI + Jinja2/HTMX), as a Next.js full-stack app (TypeScript only, using Next.js API routes), or as a split with Python backend + JavaScript frontend.

## Decision
Two separate apps in a monorepo: FastAPI backend (`apps/api/`) and Next.js 15 frontend (`apps/web/`). They communicate via REST API with TypeScript types generated from FastAPI's OpenAPI spec.

## Alternatives considered
- **FastAPI monolith with HTMX** — rejected. Faster to build given the developer's existing Python/Flask background, but the embeddable customer chat widget is awkward in HTMX. Weaker frontend signal — TypeScript and modern React patterns are heavily requested in the 2026 Malaysian job market.
- **Next.js full-stack (TypeScript only)** — rejected. Throws away the developer's Python strength. Python is *more* in demand in 2026 for AI/agent work, not less. Building the AI backend in TypeScript would be working against the grain.

## Consequences
Two stacks to maintain — Python and TypeScript — which means more concepts but also broader resume yield. Clean API boundary makes the channel-agnostic story (ADR-001) credible: backend is genuinely reusable across transports because it's not coupled to a specific frontend. CORS, deploy complexity, and contract drift between frontend and backend are real costs; mitigated by typed API client generated from OpenAPI.
