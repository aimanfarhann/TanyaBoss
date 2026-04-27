# ADR-008: Auth.js v5 with Resend (over Clerk and rolling our own)

## Status
Accepted (2026-04-27)

## Context
TanyaBoss has owner login (admin dashboard). Customer chat is unauthenticated. Owner login needs to be implemented. Three realistic options for v1: Auth.js v5 (open source, NextAuth's successor), Clerk (commercial managed auth), or rolling our own session-based system.

## Decision
Use Auth.js v5 in the Next.js frontend with email magic links delivered via Resend.

## Alternatives considered
- **Clerk** — rejected. Best-in-class DX and clean UI components, but introduces a vendor dependency (Clerk's logo on login pages, vendor-specific concepts in code, lock-in risk). For a portfolio project that should remain independent, the tradeoff isn't worth it.
- **Rolling our own (sessions + bcrypt)** — rejected. Building real auth in 2026 is a known anti-pattern. Spending 2-3 days on session management and password hashing wastes time better spent on AI behavior.
- **Hardcoded shared password for demo** — rejected. Weak interview answer ("I just hardcoded a password") and weak product story.

## Consequences
~1-2 days of auth setup in Phase 1C. No vendor dependency. Magic-link UX is modern (no password to manage). Backend (FastAPI) validates Auth.js JWTs against a shared secret. Resend free tier (100 emails/day) is more than sufficient for demo and early users. Cleaner than Clerk for showcasing "I integrated open-source auth," but slightly less polished UI without spending design time.
