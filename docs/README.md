# TanyaBoss — Documentation

AI-powered FAQ assistant for Malaysian F&B businesses (cafés, restaurants, mamak). Customers ask questions in BM/EN, the agent answers from each business's knowledge base, and escalates to the owner ("tanya boss") when it can't answer confidently.

**Status**: v1 in development · Portfolio/learning project · 4-week scope · Not aiming for paying users

## Doc index

### Foundation
- [01-project-overview.md](./01-project-overview.md) — what we're building, who it's for, scope in/out
- [05-tech-stack.md](./05-tech-stack.md) — every tech choice with reasoning + cost estimate

### Architecture
- [02-architecture.md](./02-architecture.md) — channel-agnostic core, agent loop, multi-tenant strategy
- [03-data-model.md](./03-data-model.md) — full schema for every table
- [04-agent-design.md](./04-agent-design.md) — tools, escalation criteria, system prompt approach

### Planning
- [06-implementation-plan.md](./06-implementation-plan.md) — week-by-week build plan

### Architecture Decision Records
- [adr/](./adr/) — one record per major decision (context · decision · alternatives · consequences)

## Conventions

- **Decisions get ADRs.** If something architecturally consequential changes, write an amendment ADR rather than silently editing.
- **Docs are source of truth.** Where chat history and docs disagree, docs win.
- **Cross-references** use the form `see [doc-name §section]` or link directly.
