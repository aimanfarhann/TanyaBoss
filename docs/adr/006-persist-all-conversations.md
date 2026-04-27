# ADR-006: Persist all conversations, not just escalated ones

## Status
Accepted (2026-04-27)

## Context
The owner dashboard needs to show conversation history. The minimum viable approach is to persist only escalated conversations (the ones the owner needs to act on). The richer approach is to persist all conversations — including the ones the agent handled successfully.

## Decision
Persist every conversation and every message (user, assistant, tool calls, tool results). The owner dashboard surfaces the full list with the escalations queue as a filtered view.

## Alternatives considered
- **Persist only escalated conversations** — rejected. Owner can't see what the AI is doing well or badly when it doesn't escalate. Admin dashboard becomes thin: just an escalation queue. No way to evaluate AI quality without a separate analytics pipeline.
- **Persist conversations but not tool traces** — rejected. Tool calls and results are the most valuable debugging information. Storing them is cheap (JSONB column).

## Consequences
Storage grows with usage (negligible at v1 demo scale; revisit at production). Owner dashboard becomes a meaningful product surface — not just a complaint inbox. Tool traces are inspectable, which helps both the owner (verify accuracy) and the developer (debug agent behavior). Privacy implication: customer messages are stored, so a future production version would need clear retention policy + delete UX. Documented for future ADR amendment.
