# TanyaBoss — Data Model

PostgreSQL 16+ schemas for v1. All tenant-scoped tables include `business_id` for multi-tenancy (see [ADR-005](./adr/005-shared-db-multi-tenancy.md)).

## §3.1 Entity overview

```
businesses (tenants)
   │
   ├─── 1:M ───── users (owners)
   │
   ├─── 1:M ───── faqs
   │
   └─── 1:M ───── conversations
                       │
                       ├─── 1:M ───── messages
                       │
                       └─── 1:M ───── escalations
```

| Table | Purpose |
|---|---|
| `businesses` | Tenant root; one row per F&B business |
| `users` | Owners/staff who can log into the admin dashboard |
| `faqs` | Free-form Q&A pairs per business |
| `conversations` | One row per customer chat session |
| `messages` | Every message in every conversation (user, assistant, tool) |
| `escalations` | Surfaced when agent calls `escalate_to_owner()` |

## §3.2 `businesses`

Tenant root. Structured fields cover universal F&B attributes that the `lookup_business_info` tool can query directly.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `name` | TEXT | NOT NULL |
| `slug` | TEXT | UNIQUE, NOT NULL — used in chat URLs |
| `timezone` | TEXT | DEFAULT `'Asia/Kuala_Lumpur'` |
| `hours_json` | JSONB | Structured opening hours; see schema below |
| `address` | TEXT | |
| `google_maps_url` | TEXT | NULLABLE |
| `halal_status` | TEXT | ENUM-checked: `'certified'`, `'self_declared'`, `'not_halal'`, `'unknown'` |
| `contact_phone` | TEXT | |
| `contact_whatsapp` | TEXT | NULLABLE |
| `payment_methods` | TEXT[] | E.g. `{'cash', 'card', 'tng_ewallet', 'duitnow_qr'}` |
| `dine_in` | BOOLEAN | DEFAULT `true` |
| `takeaway` | BOOLEAN | DEFAULT `true` |
| `delivery` | BOOLEAN | DEFAULT `false` |
| `parking_info` | TEXT | NULLABLE |
| `wifi_info` | TEXT | NULLABLE |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Trigger on update |

**`hours_json` shape:**

```json
{
  "mon": { "open": "08:00", "close": "22:00" },
  "tue": { "open": "08:00", "close": "22:00" },
  "wed": null,
  "thu": { "open": "08:00", "close": "22:00" },
  "fri": { "open": "08:00", "close": "22:00" },
  "sat": { "open": "10:00", "close": "23:00" },
  "sun": { "open": "10:00", "close": "23:00" },
  "exceptions": [
    { "date": "2026-02-17", "reason": "Public holiday", "closed": true }
  ]
}
```

Indexes: `businesses(slug)` UNIQUE.

## §3.3 `users`

Owner / staff accounts. Magic-link auth via Auth.js (no passwords stored).

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `business_id` | UUID | FK → `businesses(id)` ON DELETE CASCADE |
| `email` | TEXT | UNIQUE, NOT NULL |
| `name` | TEXT | NOT NULL |
| `role` | TEXT | ENUM: `'owner'`, `'staff'` |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `last_login_at` | TIMESTAMPTZ | NULLABLE |

Indexes: `users(email)` UNIQUE, `users(business_id)`.

**Note**: in v1 the relationship is 1 user ↔ 1 business. v2 may support multi-business owners.

## §3.4 `faqs`

Free-form Q&A entries per business. Searched via Postgres FTS (`tsvector`).

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `business_id` | UUID | FK → `businesses(id)` ON DELETE CASCADE |
| `question` | TEXT | NOT NULL |
| `answer` | TEXT | NOT NULL |
| `tags` | TEXT[] | E.g. `{'parking', 'halal', 'delivery'}` |
| `search_vector` | TSVECTOR | GENERATED — `to_tsvector('simple', question \|\| ' ' \|\| answer)` |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `last_updated` | TIMESTAMPTZ | Trigger on update |

Indexes: `faqs(business_id)`, GIN index on `faqs(search_vector)`.

**FTS config**: `'simple'` for v1 (works for BM/EN mix without language-specific stemming). Revisit when multi-language adds Mandarin/Tamil.

## §3.5 `conversations`

One row per customer session per business. A "session" is a stable identifier (cookie for web, phone number for WhatsApp later).

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `business_id` | UUID | FK → `businesses(id)` ON DELETE CASCADE |
| `customer_session_id` | TEXT | NOT NULL — anonymous identifier |
| `channel` | TEXT | ENUM: `'web'`, `'whatsapp'` (v2) |
| `status` | TEXT | ENUM: `'active'`, `'closed'`, `'escalated'` |
| `started_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `closed_at` | TIMESTAMPTZ | NULLABLE |
| `metadata_json` | JSONB | NULLABLE — channel-specific extras |

Indexes: `conversations(business_id, status, started_at)`, `conversations(business_id, customer_session_id)`.

## §3.6 `messages`

Every turn of every conversation. Stores user input, assistant outputs, and tool execution traces.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `conversation_id` | UUID | FK → `conversations(id)` ON DELETE CASCADE |
| `role` | TEXT | ENUM: `'user'`, `'assistant'`, `'tool'`, `'system'` |
| `content` | TEXT | The message text or tool result |
| `tool_calls_json` | JSONB | NULLABLE — for assistant messages that called tools |
| `tool_call_id` | TEXT | NULLABLE — for `tool` role messages, references the call |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

Indexes: `messages(conversation_id, created_at)`.

**Why store tool calls?** Replay + debugging + ADR-006 (persist all conversations) compliance. Owner dashboard shows the full trace if they want it; collapsed by default.

## §3.7 `escalations`

Created whenever the agent calls `escalate_to_owner()`. Owner resolves them in the admin queue.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | PK |
| `conversation_id` | UUID | FK → `conversations(id)` |
| `business_id` | UUID | FK → `businesses(id)` — denormalized for cheaper filtering |
| `reason` | TEXT | NOT NULL — agent-provided rationale |
| `customer_question` | TEXT | NOT NULL — the question that triggered escalation |
| `resolved` | BOOLEAN | DEFAULT `false` |
| `resolved_at` | TIMESTAMPTZ | NULLABLE |
| `resolved_by_user_id` | UUID | FK → `users(id)`, NULLABLE |
| `owner_notes` | TEXT | NULLABLE |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

Indexes: `escalations(business_id, resolved, created_at)`.

**Denormalization note**: `business_id` is repeated here even though it's reachable via `conversation_id → conversations.business_id`. Cheap denormalization for the common "list unresolved escalations for this business" query — avoids a join on the hottest read path of the admin dashboard.

## §3.8 Constraints + integrity rules

- **Tenant scoping**: every tenant-scoped query MUST filter by `business_id` from request context. Enforced via query helpers in `tenants/` module.
- **Cascading deletes**: deleting a `business` cascades to all owned data. (For v1 demo only — production would soft-delete.)
- **No cross-tenant FKs**: a `users` row references one business; a `messages` row references one conversation which references one business. There are no junction tables that bridge tenants.

## §3.9 Migrations

All schema changes go through Alembic. Each migration:
- Lives in `apps/api/migrations/`
- Has both `upgrade()` and `downgrade()` (downgrade is testable, not fictional)
- Is reviewed before merging — schema drift is the worst kind of drift

Initial migration (`001_initial.py`) creates all six tables in one shot.

## §3.10 RLS upgrade path (v1.5)

When ready to add Postgres Row-Level Security:
1. Enable RLS on each tenant-scoped table
2. Add policy: `business_id = current_setting('app.current_business_id')::uuid`
3. Set `app.current_business_id` from session in middleware before each query
4. Application-layer scoping stays as defense-in-depth

This is captured here (not just in chat) so the path is documented even if we don't implement it in v1.
