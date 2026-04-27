# ADR-003: Vanilla Anthropic SDK over LangChain/LangGraph

## Status
Accepted (2026-04-27)

## Context
Tool-using agents (per ADR-002) can be built with abstraction frameworks (LangChain, LangGraph, Pydantic AI) or directly against the Anthropic Python SDK. Frameworks promise faster build but historically obscure agent behavior and make debugging harder.

## Decision
Use the Anthropic Python SDK directly. Build the tool loop, tool registry, and message-handling explicitly in `apps/api/src/agent/`.

## Alternatives considered
- **LangChain / LangGraph** — rejected. Heavy abstractions, fast-changing API surface, and a reputation problem among senior engineers ("LangChain debt"). Building it directly demonstrates that the patterns are understood, not just imported.
- **Pydantic AI** — rejected for v1. Newer (2024-2025), strong type-safety story, but smaller community. Worth revisiting in v2 if its abstractions stay clean.
- **OpenAI SDK + Claude via OpenRouter** — rejected. Adds a layer of indirection, doesn't capture Claude's native tool-use semantics cleanly.

## Consequences
More code in `agent/runner.py` than a LangChain equivalent (~150-300 lines vs. ~30). The code is explicit, debuggable, and exposes every step of the tool loop. Strong interview answer: "I built the loop directly so the behavior was inspectable; LangChain hides that and the debt has been well-documented." Slight cost: any future migration to a framework is a refactor, not a config change.
