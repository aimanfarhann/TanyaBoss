# ADR-002: Tool-using agent over simple RAG

## Status
Accepted (2026-04-27)

## Context
The agent needs to answer customer questions grounded in per-business data: structured fields (hours, halal_status, etc.) and free-form FAQs. Two dominant patterns exist: simple RAG (retrieve relevant chunks, single LLM call) and tool-using agents (LLM decides which tools to call, in what order, multi-step).

## Decision
Build a tool-using agent with three explicit tools: `lookup_business_info`, `search_faqs`, and `escalate_to_owner`. The LLM decides which tools to call based on the user's question.

## Alternatives considered
- **Simple RAG (single-shot)** — rejected. Treats all questions as semantic-search problems. Deterministic facts (e.g. halal status) become unreliable. Escalation collapses into a string-match heuristic on output text.
- **Multi-agent / planner-executor (LangGraph-style)** — rejected. Significant overkill for FAQ. Demonstrates pattern knowledge but the use case doesn't justify it; reads as over-engineering in interviews.

## Consequences
More code than RAG (tool registry, dispatcher, multi-turn loop). Escalation becomes a first-class action with structured signal (writes to `escalations` table) rather than post-hoc text classification. Architecture is naturally extensible to v2 features (order-taking, etc.) by adding new tools — not new agents. Higher LLM costs from multi-step tool loops, but the spend is bounded by simple FAQ queries.
