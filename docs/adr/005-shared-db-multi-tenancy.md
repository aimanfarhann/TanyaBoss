# ADR-005: Shared database with `business_id` multi-tenancy

## Status
Accepted (2026-04-27)

## Context
TanyaBoss is multi-tenant — each F&B business has its own KB and conversations. v1 will seed 3 demo businesses. Three standard patterns exist: shared DB with `tenant_id` columns, shared DB with Row-Level Security (RLS), or per-tenant DB/schema.

## Decision
Single PostgreSQL database with a `business_id` column on every tenant-scoped table. Tenant scoping enforced at the application layer via query helpers in the `tenants/` module.

## Alternatives considered
- **Postgres Row-Level Security** — rejected for v1. Strong defense-in-depth signal but adds setup complexity and is easy to misconfigure. Documented as a clean v1.5 upgrade — every tenant-scoped table already has `business_id`, making RLS policies mechanical to add.
- **Schema or DB per tenant** — rejected. Massive operational overhead (migrations, backups, monitoring) for no real benefit at this scale. Wrong pattern for SaaS demos.

## Consequences
Application code is responsible for tenant isolation correctness. A bug that omits the `business_id` filter could leak across tenants — mitigated by routing all tenant-scoped queries through helpers. Migrations are simple (single schema). Path to RLS is documented and mechanical when needed.
