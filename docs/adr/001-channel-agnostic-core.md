# ADR-001: Channel-agnostic core architecture

## Status
Accepted (2026-04-27)

## Context
TanyaBoss's primary channel for v1 is web chat. WhatsApp is on the roadmap for v2. Telegram, voice, and other transports are plausible v3 considerations. The agent's job — answer F&B FAQs grounded in a per-business KB and escalate when uncertain — is identical regardless of transport. Coupling the agent to web chat would force a rewrite when WhatsApp arrives.

## Decision
The agent core is transport-independent. Channels are pluggable adapters that produce a normalized `ChannelMessage` and consume a normalized `AgentResponse`. The `run_agent()` interface knows nothing about HTTP, webhooks, or specific channel quirks.

## Alternatives considered
- **WhatsApp-first build** — rejected. Meta Business API verification, BSP fees, and webhook complexity slow the v1 build significantly. Web is faster to ship and demonstrate.
- **Web-first with WhatsApp bolted on later via shared utilities** — rejected. "Shared utilities" tend to leak channel-specific assumptions; refactoring later is more expensive than designing the abstraction up front.
- **Direct coupling, accept rewrite later** — rejected. The "I'll refactor later" pattern almost never happens in a portfolio project.

## Consequences
Adds an abstraction layer (`ChannelAdapter` protocol + `ChannelMessage`/`AgentResponse` models) that v1 doesn't strictly need. Pays off in v2 — adding WhatsApp becomes a new adapter, not a rewrite. Strong interview talking point: "I designed for the channel I knew was coming, not the one I was shipping."
