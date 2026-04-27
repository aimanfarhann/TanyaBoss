# TanyaBoss

AI-powered FAQ assistant for Malaysian F&B businesses (cafés, restaurants, mamak). Customers ask questions in BM/EN, the agent answers from each business's knowledge base, and escalates to the owner ("tanya boss") when it can't answer confidently.

## Status

v1 documentation locked · Implementation begins Phase 1A.

## Project documentation

All architecture and design docs live in [`docs/`](./docs/). Start with [`docs/README.md`](./docs/README.md) for the index.

Key docs:

- [Project overview](./docs/01-project-overview.md) — what + who + scope
- [Architecture](./docs/02-architecture.md) — channel-agnostic core, agent loop
- [Data model](./docs/03-data-model.md) — schemas
- [Agent design](./docs/04-agent-design.md) — tools, escalation, prompts
- [Tech stack](./docs/05-tech-stack.md) — every choice with reasoning
- [Implementation plan](./docs/06-implementation-plan.md) — week-by-week
- [Architecture Decision Records](./docs/adr/) — one record per major decision

## Getting started

Implementation has not begun. The repo will gain `apps/api/` (FastAPI) and `apps/web/` (Next.js) in Phase 1A.

## License

TBD.
