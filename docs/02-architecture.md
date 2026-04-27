# TanyaBoss — Architecture

## §2.1 System at a glance

TanyaBoss is a multi-tenant SaaS where each F&B business has its own knowledge base and admin. Customers chat via a web widget; the AI agent answers from the business's KB and escalates to the owner when uncertain.

```
┌─────────────────┐         ┌──────────────────┐
│  Customer       │         │  F&B Owner       │
│  (web chat)     │         │  (admin dash)    │
└────────┬────────┘         └────────┬─────────┘
         │ HTTPS                     │ HTTPS
         ▼                           ▼
┌────────────────────────────────────────────────┐
│            Next.js Frontend (Vercel)            │
│   customer chat widget · owner dashboard        │
└────────────────────┬───────────────────────────┘
                     │ REST (typed via OpenAPI)
                     ▼
┌────────────────────────────────────────────────┐
│              FastAPI Backend (Railway)          │
│  ┌──────────────┐  ┌─────────────┐             │
│  │ Channel      │→ │ Agent Core  │             │
│  │ Adapters     │  │ (tool loop) │             │
│  └──────────────┘  └─────┬───────┘             │
│                          │                      │
│  ┌──────────────────┐    ▼    ┌────────────┐   │
│  │ KB / Conv / Auth │←──────→ │ Anthropic  │   │
│  │ Modules          │         │ API        │   │
│  └────────┬─────────┘         └────────────┘   │
└───────────┼────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  PostgreSQL 16  │
   │  (Railway)      │
   └─────────────────┘
```

## §2.2 Channel-agnostic core (the central abstraction)

The agent doesn't know what transport the customer is using. Web chat, WhatsApp (v2), Telegram, voice — all funnel into the same `run_agent()` interface.

**Why this matters:** v2 will plug in WhatsApp without rewriting the agent. The transport is replaceable; the brain is not.

**Implementation shape:**

```python
# apps/api/src/channels/base.py
class ChannelAdapter(Protocol):
    async def receive(self, raw_payload: dict) -> ChannelMessage: ...
    async def send(self, response: AgentResponse) -> None: ...

class ChannelMessage(BaseModel):
    tenant_id: UUID
    session_id: str
    text: str
    channel: Literal['web', 'whatsapp']
    metadata: dict = {}
```

The web channel speaks HTTP (`POST /chat`). WhatsApp would speak Meta webhooks. Both produce a `ChannelMessage`, both consume an `AgentResponse`.

See [ADR-001](./adr/001-channel-agnostic-core.md).

## §2.3 Agent loop

The agent is a tool-using loop, NOT a single-shot RAG call. The LLM decides which tools to call, in what order, until it has enough information to respond.

```
Customer message arrives via channel
              │
              ▼
   Build prompt context
   ┌──────────────────────┐
   │ - System prompt      │
   │ - Tool definitions   │
   │ - Conversation hist. │
   │ - Latest user msg    │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │   Call Claude API    │◄──────────┐
   └──────────┬───────────┘           │
              │                       │
        ┌─────┴─────┐                 │
        ▼           ▼                 │
     [text]    [tool_use]             │
        │           │                 │
        │           ▼                 │
        │  ┌──────────────────┐       │
        │  │ Execute tool     │       │
        │  └────────┬─────────┘       │
        │           │                 │
        │           ▼                 │
        │  ┌──────────────────┐       │
        │  │ Append result,   │       │
        │  │ loop             ├───────┘
        │  └──────────────────┘
        ▼
   Persist final message,
   send via channel adapter
```

The three tools (`lookup_business_info`, `search_faqs`, `escalate_to_owner`) are detailed in [04-agent-design.md](./04-agent-design.md).

See [ADR-002](./adr/002-tool-using-agent-over-rag.md).

## §2.4 Multi-tenancy

**Strategy**: shared database, `business_id` column on every tenant-scoped table. The `businesses` table is the tenant root.

**Isolation**: enforced at the application layer for v1. Every query that touches tenant data passes through helpers that inject the current `business_id` from request context.

**Safety story for interviews**: "Application-layer isolation in v1, with a clean upgrade path to Postgres RLS for defense-in-depth in v1.5. Every tenant-scoped table already has `business_id`, so adding RLS policies is mechanical."

See [ADR-005](./adr/005-shared-db-multi-tenancy.md).

## §2.5 Module boundaries

Backend modules (`apps/api/src/`):

| Module | Responsibility |
|---|---|
| `channels/` | Transport adapters (web, future WhatsApp) |
| `agent/` | Agent loop, tool registry, system prompt builder |
| `tools/` | Individual tool implementations |
| `kb/` | Business + FAQ CRUD; FTS query helpers |
| `conversations/` | Conversation + message persistence |
| `escalations/` | Escalation creation, resolution, listing |
| `auth/` | Token validation (auth itself lives in frontend) |
| `tenants/` | Tenant context middleware, query scoping helpers |

Frontend structure (`apps/web/src/`):

| Module | Responsibility |
|---|---|
| `app/(customer)/chat/[slug]` | Public customer chat surface |
| `app/(owner)/dashboard` | Owner-only admin |
| `components/chat/` | Reusable chat widget primitives |
| `lib/api/` | Typed API client (generated from OpenAPI) |
| `lib/auth/` | Auth.js v5 setup |

## §2.6 End-to-end request lifecycle (customer chat)

1. **Customer types message** in the web widget on `tanyaboss.com/chat/kopitiam-bestari`
2. **Frontend POSTs** to `/api/chat/{tenant_slug}` with `{ session_id, text }`
3. **Backend `WebChannel.receive()`** parses payload into `ChannelMessage`
4. **Tenant middleware** resolves slug → `business_id`, attaches to request context
5. **Conversation lookup** finds or creates `conversations` row by `session_id`
6. **Agent loop** runs (see §2.3); may call tools 0+ times before producing final text
7. **Messages persisted** at every step (user msg, tool calls, tool results, assistant final)
8. **If escalated**, an `escalations` row is created and surfaces in owner dashboard
9. **`WebChannel.send()`** returns final text to frontend
10. **Frontend renders** the assistant message

## §2.7 Authentication & authorization

Owner login lives in the frontend via **Auth.js v5** with email magic links (Resend).

- **Sessions**: JWT-style session token (Auth.js managed)
- **Backend validation**: every authenticated FastAPI endpoint reads the session JWT, validates against shared secret, extracts `user_id` and `business_id`
- **Customer chat**: NOT authenticated. Customers identified by anonymous `session_id` cookie, scoped to a tenant by URL slug

See [ADR-008](./adr/008-authjs-over-clerk.md).

## §2.8 Future extension points

| Hook | Where it lives | What v2/v3 plugs in |
|---|---|---|
| New channel (WhatsApp, Telegram) | `channels/` | New adapter implementing `ChannelAdapter` protocol |
| New tool (e.g., order_taking) | `tools/` | Function with type-hinted signature, registered in tool registry |
| Vector search for FAQ | `kb/search.py` | Swap FTS query for pgvector + embedding lookup |
| RLS for tenant isolation | DB migrations | Add policies on tenant-scoped tables |
| Multi-language | `agent/system_prompt.py` | Locale param + per-locale prompt template |

## §2.9 Out-of-scope for architecture in v1

Things deliberately not architected yet — punt to v1.5/v2:
- Background job runner (no async work in v1; everything is request/response)
- Caching layer (Redis, etc. — premature optimization for demo traffic)
- Observability stack (basic logs only; no APM/tracing/metrics)
- Rate limiting beyond what Railway provides at the platform level
- WebSocket streaming for chat (HTTP polling is fine for demo)
