# ADR-004: Hybrid knowledge base (structured fields + FAQ table)

## Status
Accepted (2026-04-27)

## Context
F&B businesses have two kinds of facts: universal structured fields (hours, halal_status, address, etc.) that every business has, and free-form questions that vary per business ("Boleh booking untuk birthday?"). Choosing one shape over the other forces a design tradeoff.

## Decision
Hybrid: structured columns on the `businesses` table for universal fields, plus a `faqs` table for free-form Q&A pairs. The agent has two retrieval tools — one per shape (`lookup_business_info`, `search_faqs`).

## Alternatives considered
- **Pure structured (typed columns for everything)** — rejected. Every new question type would require a schema migration. Fragile.
- **Pure unstructured (one FAQ table for everything, semantic search across all)** — rejected. Deterministic facts (halal status, opening hours) shouldn't go through fuzzy search. The agent should be able to look them up exactly.
- **Single tool, internally routed** — rejected. Splitting tools makes the agent's reasoning more legible — the LLM picks the right tool based on the question's shape, which is cleaner than a single tool with internal branching.

## Consequences
Two tools instead of one (slight prompt overhead). KB editor in admin dashboard has two surfaces (structured form + FAQ CRUD). Schema is more constrained but more reliable. Easy to extend: new universal fields = column addition; new domain-specific FAQs = no schema change.
