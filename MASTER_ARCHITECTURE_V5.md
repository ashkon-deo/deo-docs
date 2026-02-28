# DEO -- Master Architecture Document v5
### MVP v5.0 -- February 23, 2026

---

## STEP 0: v4 to v5 Evolution

This document supersedes `MASTER_ARCHITECTURE_V4.md` (Feb 22, 2026). v4 used Neon PostgreSQL as the database with FastAPI handling ALL endpoints (CRUD + AI logic), Cloudflare R2 for file storage, custom session-based auth in FastAPI, and FastAPI WebSocket for real-time. v5 consolidates onto Supabase -- a single platform that provides database, auto-generated CRUD API, auth, file storage, and real-time out of the box. FastAPI is slimmed down to AI-only responsibilities. Supabase's Row-Level Security (RLS) becomes the single permission system for all user-facing access.

| Dimension | v4 Architecture | v5 Architecture | Why |
|-----------|----------------|-----------------|-----|
| **Database** | Neon PostgreSQL ($40/mo, HIPAA BAA) | Supabase PostgreSQL ($25/mo Pro, HIPAA at $949/mo) | Supabase bundles DB + API + Auth + Storage + Realtime. One platform replaces 4 separate services. Start on Pro ($25/mo), upgrade to HIPAA when revenue justifies. |
| **CRUD API** | FastAPI REST endpoints (hand-written for every entity) | Supabase PostgREST (auto-generated from schema) | Zero endpoint code for standard CRUD. Refine's Supabase data provider connects directly. FastAPI no longer handles patient, journey, encounter, task, or timeline CRUD. |
| **Auth** | Custom FastAPI session auth (email + password, bcrypt + JWT) + LibreChat built-in auth | Supabase Auth (GoTrue) -- built-in email/password, phone OTP, JWT | One auth system for everything. Supabase Auth issues JWTs that RLS policies consume. Navigator, provider, and patient all authenticate through Supabase Auth. LibreChat uses separate built-in auth (unchanged). |
| **File storage** | Cloudflare R2 ($5/mo, S3-compatible) | Supabase Storage (built-in, S3-compatible) | Eliminates a separate service. Same S3-compatible API. Storage policies inherit from Supabase Auth. |
| **Real-time** | FastAPI WebSocket for navigator alerts + Refine polling | Supabase Realtime (built-in, zero-config with Refine liveProvider) | Refine's Supabase liveProvider gives real-time updates for free. No custom WebSocket server needed. |
| **Permission model** | Application-level checks in FastAPI route handlers | Supabase RLS (Row-Level Security) in PostgreSQL | Defense in depth. Even if application code has a bug, the database will not leak data. Critical for multi-practice isolation (Practice A never sees Practice B). Single source of truth for permissions. |
| **FastAPI scope** | All CRUD + AI logic + webhooks + patient pages + WebSocket | AI agents only: LangGraph, mem0, MCP servers, Voice AI, Browser Agent, Twilio/Stripe/Plaid webhooks, Claude API calls | FastAPI is slimmed by roughly 60%. No more hand-written CRUD routes. Connects to Supabase Postgres via dedicated `deo_api` Postgres role (least privilege). Uses asyncpg directly -- never the Supabase client SDK -- for portability. |
| **Navigator workspace** | Refine with FastAPI REST data provider | Refine with Supabase data provider + Supabase liveProvider | Refine connects directly to Supabase. No FastAPI in the middle for CRUD operations. Real-time updates via Supabase Realtime. |
| **Provider board** | Refine with FastAPI REST data provider (read-only, provider role) | Refine with Supabase data provider (read-only, RLS enforces provider role) | Same Refine instance. RLS policies enforce read-only access for provider role. |
| **Cost (without HIPAA)** | ~$454-494/mo (Neon $40 + VPS $20-40 + R2 $5 + Claude $130 + Voice $150 + Twilio $50 + Browser $30 + Plaid $25 + Stripe $4 + Vercel $0-20) | ~$330-480/mo (Supabase $25 + VPS $20-40 + Claude $100 + Voice $150 + Twilio $50 + Browser $30 + Plaid $25 + Stripe $4 + Vercel $0-20) | Supabase Pro ($25) replaces Neon ($40) + R2 ($5) = net savings ~$20/mo. Multi-model may reduce AI cost slightly. |
| **Cost (with HIPAA)** | ~$494/mo (Neon HIPAA is $40/mo) | ~$1,255-1,405/mo (Supabase HIPAA is $949/mo) | HIPAA is expensive on Supabase. Accepted trade-off: start without HIPAA at MVP (5 patients), upgrade when revenue justifies, or migrate to Neon ($40/mo HIPAA) later. |

**What carries forward unchanged from v4:** Refine (MIT, headless React admin) for navigator workspace + provider board. LibreChat (MIT, self-hosted Docker) for navigator AI chat with MCP servers. LangGraph (Python) for orchestration with interrupt() for human-in-the-loop. mem0 (self-hosted OSS, PGVector in Supabase's Postgres) for portable memory. 7 MCP servers in FastAPI for domain logic. Playbooks as markdown (Dawood pattern). Multi-model strategy. Next.js on Vercel for patient web pages + NFC views. Twilio for SMS/voice. Stripe Connect for payments. Plaid for bank linking. 5-gate model (administrative only). Patient Journey, Encounter, Session (3-tier entity model). Clinical Thread parallel to admin gates (consultative, never gating). Confidence-gated autonomy (HIGH/MEDIUM/LOW). Revenue: Stripe Connect payment facilitation (2% of patient OOP, ACH).

---

# STEP 1: Architecture Audit

For every feature in the PRD, can it be built with v5's tool choices?

| # | Feature | Buildable? | Tools | Customization | Risk |
|---|---------|:-:|-----------|--------------|:----:|
| 1 | Navigator approval queue | Yes | Refine list view + Supabase PostgREST + LangGraph interrupt() | Refine Supabase data provider reads `approval_queue`. One-click approve/reject calls FastAPI endpoint which triggers LangGraph resume(). Supabase Realtime pushes new approvals to Refine. | L |
| 2 | Navigator journey board | Yes | Refine list/kanban view + Supabase PostgREST | Refine Supabase data provider reads `patient_journeys` joined with `gate_states`. Filters by gate, payer, days-in-gate. Real-time via Supabase liveProvider. | L |
| 3 | Navigator task queue | Yes | Refine list view + Supabase PostgREST | Refine reads `tasks` table via Supabase. Sortable by priority, deadline. RLS ensures navigator sees only their practice's tasks. | L |
| 4 | Navigator AI reasoning sidebar | Yes | LibreChat embedded in Refine layout | LibreChat connects to DEO MCP servers. Navigator queries patient data, payer rules, clinical context via natural language. Unchanged from v4. | L |
| 5 | Patient timeline | Yes | Refine show view (detail page) + Supabase PostgREST | `timeline_events` table rendered chronologically. Filterable by actor, event type. RLS scoped to practice. | L |
| 6 | AI activity feed | Yes | Refine list view + Supabase Realtime | `agent_actions` table with real-time push via Supabase Realtime. Filterable by agent type, confidence. | L |
| 7 | 5-gate state machine | Yes | LangGraph | State machine per patient journey. Each gate is a node (5 administrative). interrupt() at LOW confidence actions. Checkpointing persists state in Supabase Postgres. Clinical guidance is a separate parallel agent, not a gate. | M |
| 8 | Patient AI agent (clinical + admin) | Yes | Claude API + mem0 + Twilio SMS | mem0 provides patient memory. Claude reasons. Twilio delivers. Playbook .md files define behavior. Unchanged from v4. | M |
| 9 | Ambient visit capture | Yes | Browser MediaRecorder + Claude API + FastAPI upload endpoint | Audio upload to Supabase Storage, transcription, structured extraction. FastAPI handles the AI processing. | H |
| 10 | NFC tap system | Yes | Web NFC API + Apple/Google Wallet + Next.js (patient pages) | iPad web app, NFC reader, room prompts. Lightweight Next.js page on Vercel. Session created via Supabase client. | M |
| 11 | Voice AI (insurance/facility calls) | Yes | Voice AI platform + Twilio + playbook .md files | IVR navigation, hold management, outcome recording. Playbook defines the call script. Unchanged from v4. | H |
| 12 | Browser agent (payer portals) | Yes | Playwright + headless browser + Python | Portal login, eligibility check, auth submission, EOB download. Python-native Playwright. Unchanged from v4. | H |
| 13 | Medical records retrieval | Yes | Egypt ops team + Supabase Storage + Claude | Call hospitals, receive faxes, upload to Supabase Storage, Claude extracts structured data. | M |
| 14 | Clinical thread + playbooks | Yes | Claude API + mem0 + Supabase (medical_records + clinical_thread) | Personalized Q&A using patient memory + assembled records. Playbook .md files define clinical guidance. | M |
| 15 | Plaid bank linking | Yes | Plaid API + FastAPI endpoint | Transaction sync, healthcare filtering. Python Plaid SDK. Webhook lands at FastAPI. | L |
| 16 | Stripe Connect payment facilitation | Yes | Stripe Connect + FastAPI + Stripe Payment Links | Patient pays via SMS-delivered Stripe Payment Link. Provider receives payout minus DEO fee. Webhook at FastAPI. | M |
| 17 | Provider status board | Yes | Refine list view (read-only, provider role) + Supabase RLS | Same Refine instance. Provider role sees journey grid with gate indicators. RLS enforces read-only. Supabase Realtime for live updates. | L |
| 18 | Patient web pages (journey, bills, payment) | Yes | Lightweight Next.js pages on Vercel + Supabase client | SMS links to: journey status page, bill verification page, payment page, consent form, visit summary. Pages read from Supabase with patient auth token. | L |
| 19 | mem0 memory layer | Yes | mem0 OSS + PGVector in Supabase Postgres | Self-hosted. PGVector extension on Supabase database. Every agent reads/writes. | M |
| 20 | MCP servers (7 domain servers) | Yes | FastAPI + MCP protocol (Python) | Each server exposes domain logic as MCP tools. LibreChat connects natively. FastAPI uses deo_api role to query Supabase Postgres. | M |
| 21 | Playbook-as-Markdown | Yes | Git repo + Python file reader + system prompt injection | Agent reads .md at runtime. No deploy to change behavior. Version controlled. Unchanged from v4. | L |

**Audit Summary:** All 21 features are buildable. The 3 highest-risk items remain unchanged: Voice AI (IVR navigation quality), Browser Agent (portal CAPTCHA/2FA), and Ambient Capture (audio quality in clinic). All have navigator fallback paths. The key v5 improvement is that Supabase eliminates hand-written CRUD code, provides RLS for defense-in-depth permissions, and bundles auth + storage + real-time into a single platform.

---

# STEP 2: Tool-by-Tool Architecture

## A) Supabase -- Database + API + Auth + Storage + Realtime (NEW in v5, replaces Neon + R2 + custom auth + custom WebSocket)

### What It Does
Supabase is the consolidated platform layer. It provides:
1. **PostgreSQL database** -- single source of truth for all patient data, encounters, events, spending, medical records, clinical thread, practices, rooms, sessions, audit logs, agent actions, and LangGraph checkpoint state.
2. **PostgREST auto-API** -- every table automatically gets a REST API. No hand-written CRUD endpoints.
3. **GoTrue auth** -- email/password for navigators and providers, phone OTP for patients. Issues JWTs that RLS policies consume.
4. **Storage** -- S3-compatible object storage for insurance cards, bills, medical records, audio. Storage policies tied to auth.
5. **Realtime** -- WebSocket-based real-time subscriptions on database changes. Refine's liveProvider connects with zero config.
6. **PGVector extension** -- mem0 embeddings stored in the same database.

### Why Supabase Over Neon (the v5 change)
- **Platform consolidation:** Neon is a database. Supabase is a database + API + auth + storage + real-time. v4 needed Neon + Cloudflare R2 + custom FastAPI auth + custom WebSocket. v5 needs Supabase.
- **Auto-generated CRUD:** PostgREST eliminates roughly 60% of FastAPI's endpoint code. Every table change automatically updates the API. No code to write, no code to maintain.
- **RLS as the permission system:** Row-Level Security policies in PostgreSQL enforce access control at the database level. Even if application code has a bug, the database will not leak data. This is critical for multi-practice scaling.
- **Refine integration:** Refine has a first-party Supabase data provider and liveProvider. Direct connection, no middleware.
- **Lower cost at MVP:** Supabase Pro ($25/mo) replaces Neon ($40/mo) + R2 ($5/mo) = $20/mo savings.

### What Changed from v4
- **REMOVE: Neon** -- Supabase Postgres replaces Neon Postgres. Same PostgreSQL, different host.
- **REMOVE: Cloudflare R2** -- Supabase Storage replaces R2. Same S3-compatible API.
- **REMOVE: Custom FastAPI auth** -- Supabase Auth (GoTrue) replaces hand-written bcrypt + JWT in FastAPI.
- **REMOVE: FastAPI WebSocket** -- Supabase Realtime replaces the custom `/ws/navigator` endpoint.
- **REMOVE: FastAPI CRUD routes** -- PostgREST auto-generates these from the schema.
- **ADD: RLS policies** -- Every table has Row-Level Security policies. This is the single permission system.
- **ADD: Dedicated deo_api Postgres role** -- FastAPI connects via a dedicated `deo_api` PostgreSQL role with explicit GRANTs (no RLS bypass needed for data queries). `service_role` key is reserved ONLY for Supabase Admin operations (Storage uploads, Auth user management).

### HIPAA Strategy
Start on Supabase Pro ($25/mo) WITHOUT HIPAA BAA. Accept the risk at MVP scale (5 patients, controlled environment, single practice). When revenue justifies the cost, upgrade to Supabase HIPAA ($949/mo). If Supabase HIPAA is too expensive at the time, migrate to Neon ($40/mo HIPAA BAA) -- this costs approximately 2 weeks of engineering effort but is a viable escape hatch.

### Schema (see STEP 3 for full DDL with RLS policies)

```
SUPABASE SCHEMA (public + private)
+-- auth.users                           <-- Supabase Auth manages this
+-- patients
|   +-- patient_history                  <-- Prior surgeries, conditions, medications
+-- patient_journeys                     <-- The full pipeline (weeks/months)
|   +-- encounters                       <-- Single visits
|   |   +-- sessions                     <-- Room stops within a visit (NFC)
|   +-- gate_states                      <-- 5 administrative gates
|   +-- clinical_thread                  <-- Parallel clinical data (consultative, never gating)
+-- medical_records                      <-- Assembled from external providers
+-- insurance_plans
+-- spending_records                     <-- 3 sources: Plaid, bill uploads, plan math
+-- payments                            <-- Stripe Connect transactions
+-- messages                            <-- SMS conversations
+-- approval_queue                      <-- Projection of LangGraph paused workflows
+-- tasks                               <-- Navigator task queue
+-- timeline_events                     <-- Audit trail (every action by every actor)
+-- practices                           <-- DEO-enabled practices
|   +-- rooms                           <-- Physical rooms with NFC readers
|   +-- room_prompts                    <-- Configurable data views per room
+-- practice_members                    <-- Users linked to practices (for RLS)
+-- providers
|   +-- referral_network                <-- Provider-to-provider referral relationships
+-- agent_actions                       <-- Every AI action logged
+-- playbooks                           <-- Playbook metadata (files in git)
+-- payer_rules                         <-- Payer-specific rules engine data

private schema (NOT exposed via PostgREST -- FastAPI access only):
+-- private.mem0_memories               <-- mem0 fuzzy memory (PGVector embeddings)
+-- private.plaid_connections           <-- Patient bank links (tokens encrypted)
+-- private.access_logs                 <-- HIPAA audit trail
+-- private.langgraph_checkpoints       <-- LangGraph workflow state persistence
     (tables created by langgraph-checkpoint-postgres in private schema)
```

### Cost
- **Supabase Pro (without HIPAA):** $25/mo
- **Supabase HIPAA:** $949/mo (upgrade path)
- **Neon HIPAA (escape hatch):** $40/mo (requires 2-week migration)

---

## B) mem0 -- Memory Layer (unchanged from v4, storage moves to Supabase)

### What It Does
mem0 gives every agent persistent, searchable memory about each patient. Two-layer storage architecture:
- **mem0 (fuzzy memory):** Preferences, conversational context, behavioral patterns, emotional state, communication style. Stored as embeddings in PGVector (now in Supabase Postgres, was Neon).
- **Supabase (hard facts):** Auth numbers, surgery dates, CPT codes, insurance plan details, gate status. Stored as structured rows.

### Why mem0 Over Custom Memory (unchanged)
- **Model-agnostic:** Works with Claude, GPT, local models. Portable.
- **Self-hosted OSS (Apache 2.0):** No vendor dependency. $0/mo.
- **PGVector backend:** Embeddings live in Supabase Postgres. One platform covers both relational and vector data.
- **Built-in memory management:** Deduplication, conflict resolution, memory decay.

### Architecture

```
PATIENT INTERACTION
        |
        v
  +---------------+
  | ANY AGENT     | -- reads --> mem0.search("patient preferences for communication")
  | (Patient AI,  |                  |
  |  Voice AI,    |                  v
  |  Clinical)    |           PGVector in Supabase Postgres
  |               | -- writes -> mem0.add("patient prefers text over calls, anxious about drains")
  +---------------+
```

### Memory Scoping (unchanged from v4)

| Scope | Examples | Storage |
|-------|---------|---------|
| **Patient preferences** | "Prefers morning appointments", "Anxious about drains", "Partner involved in decisions" | mem0 (fuzzy) |
| **Communication style** | "Uses short messages", "Asks the same question multiple ways", "Responds well to clinical detail" | mem0 (fuzzy) |
| **Clinical context** | "History of radiation -- affects DIEP candidacy", "BMI 28 -- borderline for bilateral" | mem0 (fuzzy) |
| **Conversation history** | Prior questions asked, topics discussed, explanations given | mem0 (fuzzy) |
| **Auth numbers** | "BCBS auth #TX2024-8847, approved 2026-03-15" | Supabase (hard fact) |
| **Surgery dates** | "DIEP scheduled 2026-04-10 at Red Bud" | Supabase (hard fact) |
| **Insurance details** | "BCBS PPO, member ID XYZ123, deductible $3000 ($1200 met)" | Supabase (hard fact) |

### Configuration

```python
# Self-hosted mem0 with PGVector inside Supabase Postgres
config = {
    "version": "v1.1",
    "llm": {
        "provider": "anthropic",
        "config": {"model": "claude-haiku-4-5-20251001", "temperature": 0.1}
    },
    "embedder": {
        "provider": "openai",
        "config": {"model": "text-embedding-3-small", "embedding_dims": 1536}
    },
    "vector_store": {
        "provider": "pgvector",
        "config": {
            "host": "<supabase-db-host>",
            "port": 5432,
            "user": "postgres",
            "password": "<supabase-db-password>",
            "dbname": "postgres",
            "collection_name": "patient_memories"
        }
    }
}
```

### Cost
$0/mo. Self-hosted OSS. PGVector extension is included in Supabase Pro plan.

---

## C) LangGraph -- Orchestrator (unchanged from v4, checkpoints move to Supabase)

### What It Does
LangGraph replaces the custom TypeScript state machine from v3. Each patient journey is a LangGraph workflow -- a directed graph of nodes where each node is an action (check eligibility, draft auth, call facility, etc.). `interrupt()` pauses the workflow when a human must approve. `resume()` continues after approval.

### Why LangGraph (unchanged)
- **interrupt() for human-in-the-loop:** Confidence-gated autonomy maps directly. LOW confidence actions call interrupt(), which pauses the workflow and writes to approval_queue. Navigator approves in Refine, which calls resume().
- **Built-in state persistence:** LangGraph's PostgreSQL checkpointer stores workflow state in Supabase Postgres. If the server restarts, workflows resume from their last checkpoint.
- **Python-native:** Same language as FastAPI, mem0, Claude SDK, Playwright.
- **State machine per patient journey:** Each journey has its own graph instance. 5 administrative gates map to graph nodes. Clinical guidance runs as a separate parallel agent.

### Architecture

```
PATIENT JOURNEY GRAPH                        CLINICAL AGENT (parallel, never gating)
        |                                            |
        v                                    Runs alongside all gates:
  +----------------+                         - Reactive: answers patient clinical Qs
  | GATE 1:        | --(auto)--> Voice AI    - Proactive: playbook trigger rules
  | ELIGIBILITY    |             OR Browser    "if X and Y, send Z"
  |                | --(result)-> Update       e.g. surgery_date set → pre-op education
  +-------+--------+                              gate 2 completed → "auth approved" SMS
          | (eligibility verified)                 post-op day 3 → recovery check-in
          v
  +----------------+
  | GATE 2:        | --(draft)--> Claude: draft auth package
  | AUTHORIZATION  | --interrupt()--> PAUSE: queue for navigator approval
  |                |
  |                | <--resume()---- Navigator approves in Refine
  |                | --(submit)--> Browser Agent: submit auth on portal
  |                | --(track)---> Voice AI: follow up every 3 business days
  +-------+--------+
          | (auth approved)
          v
  +----------------+
  | GATE 3:        | --(auto)--> Voice AI: call facility for OR availability
  | SCHEDULING     | --(confirm)-> Update surgery_date in Supabase
  +-------+--------+
          | (surgery scheduled)
          v
  +----------------+
  | GATE 4:        | --(auto)--> Claude: calculate OOP estimate
  | PATIENT        | --(send)--> Twilio: SMS estimate to patient
  | RESPONSIBILITY | --(mixed)--> Some actions auto, complex -> interrupt()
  +-------+--------+
          | (patient informed)
          v
  +----------------+
  | GATE 5:        | --(auto)--> Claude: verify bills
  | SETTLEMENT     | --(collect)-> Stripe: collect payment from patient
  |                | --(settle)--> Stripe: pay provider minus DEO fee
  |                | --interrupt()--> PAUSE: payment disputes -> navigator
  +----------------+
```

### Confidence-Gated Autonomy via interrupt()

```
EVERY AI ACTION
      |
      v
 Confidence Assessment
      |
  +---+---+
  |   |   |
  v   v   v
HIGH  MED  LOW
(>=.85)(>=.50)(<.50)
  |   |   |
  v   v   v
Auto  Auto  interrupt()
exec  exec  --> LangGraph pauses workflow
  |   + flag    --> approval_queue row created in Supabase
  |   for       --> Supabase Realtime pushes to Refine
  |   24hr      |
  v   review    v
Log   v     Navigator in Refine:
only  Log   - Action proposed
      +     - Reasoning (from LangGraph state)
      Flag  - Confidence score
            - Evidence
            - Deadline
            |
       +----+----+
       v    v    v
    Approve Edit Reject
       |    |    |
       v    v    v
    resume() with approval/edit/rejection
    LangGraph continues workflow
```

**Action overrides (always LOW / always interrupt()):**
- INITIATE_PAYMENT -- always pause
- SEND_APPEAL -- always pause
- CLINICAL_ESCALATION -- always pause (clinical agent flags → navigator reviews)
- SUBMIT_AUTH -- always pause

### Cost
$0. LangGraph is MIT-licensed OSS. State persistence uses Supabase Postgres (already paid for).

---

## D) FastAPI -- AI Backend Hub (SLIMMED in v5)

### What It Does in v5
FastAPI is no longer the entire backend. In v4, FastAPI handled all CRUD + AI logic. In v5, Supabase PostgREST auto-generates CRUD endpoints. FastAPI only handles operations that require server-side AI processing, external service integration, or complex business logic.

### What FastAPI Handles in v5

| Responsibility | Why FastAPI (not Supabase) |
|---------------|---------------------------|
| LangGraph agent orchestration | Python-native. Workflow state, interrupt/resume, multi-step reasoning. |
| mem0 memory read/write | Python mem0 SDK. In-process for performance. |
| MCP server hosting (7 servers) | Python MCP protocol. LibreChat connects to these. |
| Voice AI integration (Twilio) | Call management, IVR scripting, real-time audio processing. |
| Browser agent integration (Playwright) | Python Playwright. Portal automation. |
| Twilio webhooks (SMS inbound) | Inbound SMS triggers patient AI agent pipeline. |
| Stripe Connect webhooks | Payment events trigger LangGraph Gate 5 workflows. |
| Plaid webhooks | Transaction sync triggers spending record creation. |
| Claude API calls (OCR, analysis, summarization) | AI processing pipelines with multi-step logic. |
| LangGraph resume() endpoint | Refine calls this when navigator approves/rejects. Triggers LangGraph resume. |
| Complex business logic | Bill verification, HSA eligibility calculation, auth package drafting. |

### What FastAPI Does NOT Handle in v5

| Removed from FastAPI | Now Handled By |
|---------------------|----------------|
| Patient CRUD | Supabase PostgREST |
| Journey CRUD | Supabase PostgREST |
| Encounter CRUD | Supabase PostgREST |
| Session CRUD | Supabase PostgREST |
| Task CRUD | Supabase PostgREST |
| Timeline events (read) | Supabase PostgREST |
| Agent actions (read) | Supabase PostgREST |
| Medical records CRUD | Supabase PostgREST |
| Login/session management | Supabase Auth (GoTrue) |
| Navigator WebSocket alerts | Supabase Realtime |
| File upload/download | Supabase Storage |

### Database Connection Strategy

FastAPI uses TWO connection methods:

1. **`deo_api` Postgres role (primary)** — A dedicated database role with explicit GRANTs on specific tables. Does NOT bypass RLS — instead, RLS is disabled on `private.*` tables (which only `deo_api` can access), and `deo_api` has explicit SELECT/INSERT/UPDATE on `public.*` tables. This follows the principle of least privilege.

2. **`service_role` key (admin only)** — Used ONLY for Supabase platform operations: Storage file uploads, Auth user creation/management, and Realtime admin. NEVER used for data queries.

```sql
-- Create the dedicated FastAPI database role
CREATE ROLE deo_api LOGIN PASSWORD 'STRONG_RANDOM_PASSWORD';

-- Grant access to public schema tables (read + write for agent operations)
GRANT USAGE ON SCHEMA public TO deo_api;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO deo_api;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO deo_api;

-- Grant access to private schema (internal tables)
GRANT USAGE ON SCHEMA private TO deo_api;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA private TO deo_api;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA private TO deo_api;

-- deo_api does NOT get DELETE on any table (soft-delete only)
-- deo_api does NOT get access to auth schema (use service_role for auth admin)
-- deo_api does NOT bypass RLS on public tables — but private tables have no RLS

-- For future tables:
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE ON TABLES TO deo_api;
ALTER DEFAULT PRIVILEGES IN SCHEMA private GRANT SELECT, INSERT, UPDATE ON TABLES TO deo_api;
```

```python
# FastAPI database connections
import asyncpg

# Primary connection: deo_api role for data queries
DEO_API_DB_URL = "postgresql://deo_api:{DEO_API_PASSWORD}@{supabase_db_host}:5432/postgres"

async def get_db_pool():
    return await asyncpg.create_pool(DEO_API_DB_URL)

# Admin connection: service_role for Supabase platform operations ONLY
from supabase import create_client
supabase_admin = create_client(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY)
# Used ONLY for: supabase_admin.storage, supabase_admin.auth
```

### Architecture

```
                    +-----------------------------------------------+
                    |              FASTAPI SERVER (v5)               |
                    |         (AI + Webhooks + MCP only)             |
                    |                                                |
                    |  /webhooks/                                    |
                    |  +-- twilio/             (SMS inbound)         |
                    |  +-- plaid/              (txn sync)            |
                    |  +-- stripe/             (payment events)      |
                    |                                                |
                    |  /ai/                                          |
                    |  +-- resume/             (LangGraph resume)    |
                    |  +-- patient-agent/      (SMS AI pipeline)     |
                    |  +-- voice-dispatch/     (trigger voice call)  |
                    |  +-- browser-dispatch/   (trigger portal task) |
                    |  +-- ambient-extract/    (process audio)       |
                    |  +-- ocr/               (insurance card, bill) |
                    |  +-- bill-verify/        (bill verification)   |
                    |                                                |
                    |  INTERNAL (no HTTP):                           |
                    |  +-- LangGraph workflows (run in-process)      |
                    |  +-- mem0 client (read/write memory)           |
                    |  +-- MCP server hosting (7 servers)            |
                    +-----------------------------------------------+
                    +-----------------------------------------------+
                    |              WORKER CONTAINER                   |
                    |   (same codebase, different entrypoint)         |
                    |                                                |
                    |  Scheduled tasks (advisory-lock protected):     |
                    |  +-- Auth follow-up (hourly)                   |
                    |  +-- Plaid transaction sync (daily 2AM UTC)    |
                    |  +-- Patient weekly digest (Mon 9AM CT)        |
                    |  +-- Stuck gate detector (hourly)              |
                    |  +-- Checkpoint cleanup (weekly)               |
                    +-----------------------------------------------+
                              |                    |
                    +---------+                    +---------+
                    |                                        |
                    v                                        v
          Supabase Postgres                         External Services
          (via deo_api role,                        (Claude, Twilio,
           asyncpg direct)                           Stripe, Plaid,
                                                     Playwright)
```

### Cost
Runs on the same VPS as LibreChat. No additional cost.

---

## E) Refine -- Navigator + Provider UI (updated for Supabase in v5)

### What It Does (unchanged)
Refine is a headless React framework for admin panels. It generates list views, filters, detail pages, and forms from a data schema. The navigator uses it for structured work: approval queue, journey board, task queue, patient timeline, AI activity feed. The provider uses the same instance (different role, read-only views).

### What Changed from v4
- **Data provider:** Refine now uses `@refinedev/supabase` data provider instead of a custom FastAPI REST data provider. Connects directly to Supabase PostgREST.
- **Auth provider:** Refine now uses Supabase Auth via `@refinedev/supabase` auth provider. Navigator and provider login through Supabase GoTrue.
- **Live provider:** Refine now uses `@refinedev/supabase` liveProvider for real-time updates via Supabase Realtime. No polling. No custom WebSocket.
- **RLS enforcement:** Supabase RLS policies enforce access control. Navigator sees their practice's patients. Provider sees their practice's journeys (read-only). No application-level permission checks needed in Refine.

### Navigator Views

| View | Refine Component | Data Source | Purpose |
|------|-----------------|-------------|---------|
| **Approval Queue** | `<List>` with status filters | `approval_queue` table via Supabase + Realtime push | Navigator's primary job. Each item: what AI wants to do, why, confidence, deadline. Approve/reject calls FastAPI /ai/resume endpoint. |
| **Journey Board** | `<List>` with gate-based grouping | `patient_journeys` + `gate_states` via Supabase | Kanban-style view. Cards grouped by current gate. Shows patient, procedure, payer, days-in-gate, next action. |
| **Task Queue** | `<List>` sortable by priority/deadline | `tasks` table via Supabase | Tasks the AI could not complete. Context, instructions, deadline. Navigator or Egypt ops completes. |
| **Patient Detail** | `<Show>` with tabs | `patients` + related tables via Supabase | Deep-dive: timeline, encounters, sessions, clinical thread, messages, spending, insurance. |
| **AI Activity Feed** | `<List>` with agent-type filters | `agent_actions` table via Supabase + Realtime | Real-time stream of AI actions. Filterable by patient, agent, confidence. |

### Navigator Interaction Patterns

Three interaction patterns govern how the navigator interacts with AI-proposed actions. All use the existing `approval_queue.action_payload` (jsonb) field — no schema changes needed.

| Pattern | Component | Trigger | Payload Convention |
|---------|-----------|---------|-------------------|
| **1. Suggested Next Action** | `<SuggestedAction>` (inline on journey detail page) | LangGraph node completes a gate and proactively proposes next action via `interrupt()` | Standard `action_payload` with `action_type`, `reasoning`, `confidence_score` |
| **2. Branching Variants** | `<VariantSelector>` (card-based selection) | LangGraph node generates 2-3 approaches; `action_payload.type = "variants"` | `action_payload.variants[]` array, each with `id`, `label`, `description`, `payload` |
| **3. Channel-Specific Buttons** | `<ChannelActionButton>` (icon + label button) | LangGraph node specifies `execution_channel` in interrupt payload | `execution_channel`: `voice`/`fax`/`sms`/`browser`/`email`/`internal` |

**Variant payload example** (stored in `approval_queue.action_payload`):
```json
{
  "type": "variants",
  "variants": [
    {"id": "standard", "label": "Standard submission", "description": "Submit via Availity with WHCRA citations", "execution_channel": "browser", "payload": {"peer_to_peer_requested": false}},
    {"id": "aggressive", "label": "Push for peer-to-peer", "description": "Submit + request P2P with surgeon", "execution_channel": "browser", "payload": {"peer_to_peer_requested": true}}
  ]
}
```

**Resume request with variant selection:**
```json
{"thread_id": "uuid", "action": "approve", "selected_variant": "aggressive", "navigator_notes": "Surgeon wants P2P"}
```

All three Refine components are Tier 2 (pattern-following). The `interrupt()` payload structure and `resume()` variant handling are Tier 1 (architect designs).

### Navigator Work Distribution (Claiming Model)

Multiple navigators work within the same practice. RLS enforces practice-level isolation (all navigators in a practice see the same queues). Work distribution is handled at the application level through a **claiming model**, not database restrictions.

**How it works:**

1. **Approval Queue claiming:** Navigator clicks a PENDING approval to claim it (`claimed_by` = their user ID, `claimed_at` = now). Other navigators see the item is claimed and by whom. Claimed items still visible to all but visually marked.
2. **Task Queue assignment:** Navigator clicks a task to self-assign (`assigned_to` = their user ID). Same visibility model as approvals.
3. **Stale claim expiry:** A worker cron clears `claimed_by`/`claimed_at` on approval_queue rows where `claimed_at` > 30 minutes ago and status is still PENDING. Prevents abandoned claims from blocking work.
4. **Filters:** "My Claims" / "My Tasks" toggle filters the list to items claimed by or assigned to the current navigator. Default view shows all items (practice-wide).

**What is NOT in code (SOP handles):**

- **Soft patient ownership:** The Navigator Operations SOP defines that navigators claim ongoing ownership of specific patients. E.g., "Mariam owns all BCBS patients, Sarah owns all UHC patients." This is an operational policy, not a database constraint.
- **Handoff protocol:** When a navigator is unavailable, their claimed items become visible as stale after 30 minutes and can be reclaimed by another navigator.
- **Escalation:** If a navigator is overloaded, the admin reassigns by clearing claims.

**Future upgrade path:** If the SOP-based soft ownership doesn't scale, add `navigator_id` column to `patient_journeys` for hard assignment. This is a ~2 hour schema + UI change and can be added without disrupting the claiming model.

**Schema:** `approval_queue.claimed_by` (uuid, nullable) + `approval_queue.claimed_at` (timestamptz). `tasks.assigned_to` (already exists). No new RLS policies needed — claiming is application-level filtering in Refine, not a security boundary.

### Provider Views (same Refine instance, provider role)

| View | Data Shown | Access |
|------|-----------|--------|
| **Journey Grid** | All active journeys: patient name, procedure, payer, gate status (color-coded), next action, last updated | Read-only (RLS enforced) |
| **Journey Detail** | Encounters, sessions, gate status for a specific patient | Read-only (RLS enforced) |
| **Payout History** | Stripe Connect payouts received | Read-only (RLS enforced) |

### Auth Flow (v5)

```
Navigator/Provider opens Refine app
        |
        v
  Supabase Auth login (email + password)
        |
        v
  Supabase returns JWT with user metadata
  (includes: user_id, role, practice_id)
        |
        v
  Refine stores JWT in session
        |
        v
  Every Supabase query includes JWT
        |
        v
  RLS policies check JWT claims:
  - Navigator: can read/write their practice's data
  - Provider: can read their practice's data (no write)
  - Admin: can read/write all data
```

### Identity Mapping

DEO has two identity patterns:

| User Type | Identity Rule | How It Works |
|-----------|--------------|-------------|
| **Staff** (navigators, providers, admins) | `practice_members.user_id = auth.users.id` | Staff signs up via email. A `practice_members` row links them to their practice + role. RLS checks `practice_members` for every query. |
| **Patients** | `patients.user_id = auth.users.id` | Patient authenticates via phone OTP (Supabase Auth phone provider). A matching `patients` row is created. RLS checks `patients.user_id = auth.uid()` for patient-facing queries. |

**Important distinctions:**
- `patients.id` (UUID, the application-level patient ID) is NOT the same as `auth.users.id`. The `patients.user_id` column references `auth.users.id`.
- A patient can exist in the system before they have an `auth.users` account (e.g., created by navigator during intake). In this case, `patients.user_id` is NULL until the patient authenticates.
- Staff users do NOT have rows in the `patients` table. Their identity lives entirely in `practice_members`.
- A staff user can belong to multiple practices (multiple `practice_members` rows). Their active practice context is determined by the Refine session.

### Cost
$0 (MIT license). Deployed as Next.js app on Vercel.

---

## F) LibreChat -- AI Reasoning Sidebar (unchanged from v4)

### What It Does
LibreChat is embedded in the navigator's Refine workspace as a sidebar panel. It provides multi-model AI chat with native MCP support. The navigator uses it for ad-hoc reasoning on complex cases, querying patient data via natural language, and payer playbook lookup.

### Why LibreChat (unchanged)
- **MIT-licensed, self-hosted:** Full control. No vendor dependency.
- **Native MCP support:** stdio + HTTP/SSE transports. Multi-user isolated. Each navigator session connects to DEO's 7 MCP servers.
- **Multi-model:** Claude, GPT, local models. Navigator can pick the best model per task.
- **Built-in features:** Conversation branching, message editing, RAG knowledge base, file uploads, conversation history, model switching mid-conversation.

### MCP Integration

```
NAVIGATOR IN LIBRECHAT
        |
        v
  "What's the auth status for Sarah Chen?"
        |
        v
  LibreChat --> deo-patient MCP server --> Supabase Postgres
                  |
                  v
          "Sarah Chen (journey #J-2024-047):
           Gate 2 (Authorization) -- IN PROGRESS
           Auth submitted to BCBS 3 days ago.
           Next follow-up scheduled: tomorrow.
           Confidence: HIGH for auto follow-up."
```

### Configuration
- **Models available:** Claude Opus 4.6, Claude Sonnet 4.6, GPT-4o (via API keys)
- **MCP servers connected:** All 7 DEO MCP servers (see STEP 7)
- **Knowledge base (RAG):** Payer playbook .md files, clinical playbook .md files, WHCRA regulations, IRS Pub 502 (HSA rules)
- **User isolation:** Each navigator session is isolated. LibreChat's multi-user support ensures no data leakage between sessions.

### Cost
$0 (MIT license). Runs as Docker container on VPS.

---

## G) Claude API + Multi-Model -- AI Brain (unchanged from v4)

### AI Tasks

| AI Task | Model | Confidence | Notes |
|---------|-------|:----------:|:-----:|
| LangGraph orchestrator reasoning | Opus 4.6 | -- | Runs inside LangGraph nodes |
| Patient AI agent (admin + clinical) | Sonnet 4.6 | HIGH/MED/LOW | mem0 provides conversation memory |
| Ambient visit extraction | Opus 4.6 | -- | Audio to structured JSON |
| NFC Session summary | Sonnet 4.6 | HIGH | Running summary per room |
| Medical records processing | Opus 4.6 | -- | Fax/PDF to structured clinical data |
| Voice AI call script | Sonnet 4.6 | -- | Playbook .md is the script |
| Browser agent instructions | Sonnet 4.6 | -- | Playbook .md is the instruction set |
| Bill/EOB explainer | Sonnet 4.6 (Vision) | HIGH/MED | Photo to plain English |
| Bill verification | Sonnet 4.6 (Vision) | MED | Bill photo vs encounter CPT codes |
| HSA reimbursement helper | Sonnet 4.6 or GPT-4o | HIGH | Commodity task -- model-flexible |
| Insurance card OCR | Sonnet 4.6 (Vision) | HIGH | Photo to structured data |
| Auth package draft | Opus 4.6 | LOW (always interrupt) | Medical records + WHCRA citations |
| Appeal letter draft | Opus 4.6 | LOW (always interrupt) | Denial reason + medical records |
| Post-op triage | Sonnet 4.6 (Vision) | LOW (always) | Symptom + wound photo + records |
| Navigator AI reasoning | Opus 4.6 (via LibreChat) | -- | Ad-hoc, not automated |

### Cost Estimate
~$100-130/mo at MVP (5-10 patients). Budget cap: $200/mo. Alert at $150.

---

## H) Voice AI -- Insurance and Facility Calls (unchanged from v4)

### Playbook Examples (now .md files)

| Playbook File | Target | IVR Path | Success Criteria |
|--------------|--------|----------|-----------------|
| `bcbs_tx_eligibility.md` | BCBS member services | [1, 3, 2] | All eligibility fields captured |
| `uhc_eligibility.md` | UHC member services | [2, 1, 4] | All eligibility fields captured |
| `bcbs_auth_status.md` | BCBS auth dept | [1, 4] | Auth status + reference # |
| `facility_scheduling.md` | Red Bud Surgery Center | Direct dial | Date confirmed |
| `records_request.md` | External hospital records | Direct dial | Fax # + timeline |

**Cost:** ~$100-200/mo (voice AI platform subscription + Twilio calling minutes).

---

## I) Browser Agent -- Payer Portal Automation (unchanged from v4)

### Portal Actions

| Action | Portal | Frequency | AI Confidence |
|--------|--------|-----------|:------------:|
| Eligibility check | Availity (BCBS) | Per new patient | HIGH |
| Eligibility check | UHC portal | Per new patient | HIGH |
| Auth submission | Availity | Per encounter | LOW (interrupt()) |
| Auth submission | UHC portal | Per encounter | LOW (interrupt()) |
| Auth status check | Both | Every 3 business days | HIGH |
| EOB download | Payer sites | When available | HIGH |
| Claim status check | Both | Weekly post-procedure | HIGH |

**Cost:** ~$20-50/mo (headless browser on VPS).

---

## J) Twilio -- Patient Communications (unchanged from v4)

### Channels

| Channel | Role | PHI Allowed? |
|---------|------|:------------:|
| **SMS** (primary) | All patient communication: signup, agent conversations, notifications, bill alerts, clinical Q&A, payment links | Yes (Twilio BAA) |
| **WhatsApp** (templates only) | Gate update notifications, appointment reminders | No (no Meta BAA) |
| **Web pages** (linked from SMS) | Journey status, bill verification results, payment, consent forms, visit summaries | Yes (token-authenticated) |

**Cost:** ~$50-100/mo (SMS + WhatsApp + calling minutes).

---

## K) Plaid -- Bank Data Feed (unchanged from v4)

Patient links bank via Plaid Link widget in patient web page. Daily sync via FastAPI background task. Healthcare MCC codes filtered. Spending records created in Supabase.

**Cost:** ~$25-50/mo.

---

## L) Stripe Connect -- Payment Facilitation (unchanged from v4, webhook at FastAPI)

```
BILL VERIFIED (Gate 5)
        |
        v
  LangGraph creates Stripe Payment Link
  (amount: $2,400, connected account: Potter)
        |
        v
  Twilio sends SMS to patient:
  "Your bill from Dr. Potter has been verified.
   Amount: $2,400. Pay securely: https://pay.stripe.com/xxx"
        |
        v
  Patient taps link -> Stripe-hosted payment page
  Patient pays via stored bank account (ACH)
        |
        v
  Stripe webhook -> FastAPI /webhooks/stripe
  -> Update payments table in Supabase (via deo_api role)
  -> LangGraph Gate 5 updates
  -> Provider receives payout ($2,352, minus 2% DEO fee)
```

**Cost:** ~$0.80 per ACH transaction. DEO net: ~$47.20 per encounter.

### Stripe Payment Method Fallback

The preferred payment method is **Stripe Payment Links** with ACH via Connected Account (Potter):
- Patient receives a Payment Link via SMS
- Payment is collected by DEO's Stripe account
- Application fee (2%) is taken automatically
- Remainder is settled to Potter's Connected Account

**Fallback** (if Payment Links don't support the required Connect fee flow, amount caps, or restricted payment methods):
- Use **Stripe Checkout Sessions** (`mode: payment`, `payment_method_types: ['us_bank_account']`) with `payment_intent_data.application_fee_amount` set to 2% of the total
- Or use **PaymentIntents** directly with `on_behalf_of` set to Potter's Connected Account and `application_fee_amount` set

The webhook handler (`POST /webhooks/stripe`) already handles both `checkout.session.completed` and `payment_intent.succeeded` events, so the fallback requires no webhook changes -- only the link generation logic changes.

---

## M) NFC + Wallet -- In-Clinic Presence (unchanged from v4)

iPad + NFC reader per room. Patient taps Apple/Google Wallet pass. Web URL opens on iPad. Session created in Supabase via client SDK. Room prompt determines what data surfaces.

**Hardware per room:** ~$400 ($330 iPad + $35 NFC reader + $35 mount). ~$1,200 for 3 rooms at Potter.

---

## N) Playbook-as-Markdown -- The Dawood Pattern (unchanged from v4)

Each agent's behavior is defined by a `.md` file in the repo. Domain experts write playbooks. Change the file, change the behavior. No deploy needed.

### Playbook Repository Structure

```
playbooks/
+-- voice/
|   +-- bcbs_tx_eligibility.md
|   +-- bcbs_tx_auth_status.md
|   +-- uhc_eligibility.md
|   +-- uhc_auth_status.md
|   +-- facility_scheduling.md
|   +-- records_request.md
+-- browser/
|   +-- availity_eligibility.md
|   +-- availity_auth_submission.md
|   +-- uhc_portal_eligibility.md
|   +-- uhc_portal_auth.md
+-- patient/
|   +-- admin_qa.md
|   +-- clinical_qa.md
|   +-- onboarding.md
|   +-- bill_explanation.md
+-- clinical/
|   +-- surgical_options.md
|   +-- recovery_guide.md
|   +-- post_op_triage.md
|   +-- pre_op_education.md
|   +-- drain_management.md
|   +-- clinical_trial_matching.md
+-- payer_rules/
    +-- bcbs_texas.md
    +-- uhc.md
```

---

# STEP 3: Schema DDL with RLS Policies

This is the full PostgreSQL schema for Supabase. RLS policies are the SINGLE permission system. Every table that stores user-facing data has RLS enabled.

**Key concepts:**
- `auth.uid()` returns the Supabase Auth user ID from the JWT.
- `practice_members` is the SOLE source of role information. RLS policies join against this table to check both practice membership and role. There is no custom JWT role claim — the role lives in the `practice_members` table, not in the JWT. This avoids JWT/database role drift and means role changes take effect immediately (no token refresh needed).
- FastAPI uses a dedicated `deo_api` PostgreSQL role for data queries (does not bypass RLS on public tables). `service_role` is reserved for Supabase platform operations only (Storage, Auth admin).

```sql
-- ==========================================
-- EXTENSIONS
-- ==========================================
create extension if not exists vector;       -- PGVector for mem0 embeddings
create extension if not exists pgcrypto;     -- gen_random_uuid()
create extension if not exists pgp_sym_encrypt;  -- For Plaid token encryption

-- PRIVATE SCHEMA POLICY (NON-NEGOTIABLE):
-- 1. Tables in `private` are NEVER exposed via PostgREST (PostgREST only serves `public` schema)
-- 2. The `anon` and `authenticated` Supabase roles have ZERO grants on `private.*`
-- 3. Only the `deo_api` server role can SELECT/INSERT/UPDATE on `private.*` tables
-- 4. No RLS needed on private tables — access control is at the role level
-- 5. If a table contains secrets, tokens, or internal-only data, it MUST be in `private`
create schema if not exists private;

-- ==========================================
-- PRACTICES & MEMBERSHIP (must be created first for RLS references)
-- ==========================================

create table practices (
  id uuid primary key default gen_random_uuid(),
  name text not null,                        -- Potter Plastic Surgery
  address text,
  phone text,
  stripe_connected_account_id text,          -- Stripe Connect for payouts
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Links Supabase Auth users to practices with roles
-- This is the foundation of the RLS permission system
create table practice_members (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) not null,
  practice_id uuid references practices(id) not null,
  role text not null check (role in ('admin', 'navigator', 'provider')),
  is_active boolean default true,
  created_at timestamptz default now(),
  unique(user_id, practice_id)
);

-- RLS: practice_members
alter table practice_members enable row level security;

create policy "users_see_own_memberships" on practice_members
  for select using (auth.uid() = user_id);

create policy "admins_manage_members" on practice_members
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = practice_members.practice_id
      and pm.role = 'admin'
    )
  );

-- RLS: practices
alter table practices enable row level security;

create policy "members_see_own_practice" on practices
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = practices.id
    )
  );

-- ==========================================
-- ROOMS & ROOM PROMPTS
-- ==========================================

create table rooms (
  id uuid primary key default gen_random_uuid(),
  practice_id uuid references practices(id) not null,
  name text not null,                        -- "Intake", "Nurse Station", "Dr. Potter Office"
  room_type text,                            -- intake, nurse, doctor, post_op
  nfc_reader_id text,                        -- Hardware identifier
  created_at timestamptz default now()
);

alter table rooms enable row level security;

create policy "members_see_practice_rooms" on rooms
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = rooms.practice_id
    )
  );

create policy "admins_manage_rooms" on rooms
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = rooms.practice_id
      and practice_members.role in ('admin', 'navigator')
    )
  );

create table room_prompts (
  id uuid primary key default gen_random_uuid(),
  room_id uuid references rooms(id) not null,
  prompt_text text not null,
  data_sections jsonb not null,
  is_active boolean default true,
  created_at timestamptz default now()
);

alter table room_prompts enable row level security;

create policy "members_see_room_prompts" on room_prompts
  for select using (
    exists (
      select 1 from rooms
      join practice_members on practice_members.practice_id = rooms.practice_id
      where rooms.id = room_prompts.room_id
      and practice_members.user_id = auth.uid()
    )
  );

-- ==========================================
-- PAYERS & PROVIDERS
-- ==========================================

create table payers (
  id uuid primary key default gen_random_uuid(),
  name text not null,                        -- BCBS Texas, UnitedHealthcare
  payer_code text unique,                    -- BCBS_TX, UHC
  phone text,
  portal_url text,
  created_at timestamptz default now()
);

-- Payers are reference data, readable by all authenticated users
alter table payers enable row level security;

create policy "authenticated_read_payers" on payers
  for select using (auth.uid() is not null);

create table providers (
  id uuid primary key default gen_random_uuid(),
  name text not null,                        -- Dr. Elisabeth Potter
  npi text,
  specialty text,
  practice_id uuid references practices(id),
  created_at timestamptz default now()
);

alter table providers enable row level security;

create policy "members_see_practice_providers" on providers
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = providers.practice_id
    )
  );

-- Referral Network (tracks provider-to-provider referral relationships)
create table referral_network (
  id uuid primary key default gen_random_uuid(),
  referring_provider_id uuid references providers(id) not null,
  receiving_provider_id uuid references providers(id) not null,
  practice_id uuid references practices(id) not null,
  referral_type text check (referral_type in ('surgical', 'clinical', 'imaging', 'pathology', 'other')),
  notes text,
  is_active boolean default true,
  created_at timestamptz default now(),
  unique(referring_provider_id, receiving_provider_id, practice_id)
);

alter table referral_network enable row level security;

create policy "members_see_referral_network" on referral_network
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = referral_network.practice_id
    )
  );

create policy "navigators_manage_referral_network" on referral_network
  -- TODO: Expand to per-operation policies per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = referral_network.practice_id
      and practice_members.role in ('navigator', 'admin')
    )
  );

-- ==========================================
-- CORE ENTITIES
-- ==========================================

-- Patients (GLOBAL entities — a patient can belong to multiple practices)
create table patients (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),    -- Supabase Auth user (for patient self-service, nullable until patient authenticates)
  phone text unique not null,                -- Primary identifier
  first_name text,
  last_name text,
  date_of_birth date,
  email text,
  auth_token text unique,                    -- 256-bit URL token for patient web pages (base64url, 43 chars)
  wallet_pass_token text unique,             -- Token in Apple/Google Wallet pass (same entropy spec as auth_token)
  stripe_customer_id text,                   -- Stripe Connect customer
  signup_status text default 'started' check (signup_status in ('started', 'onboarding', 'active', 'inactive')),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- NOTE: patients does NOT have a practice_id column. A patient is a global entity
-- who can have journeys at multiple practices. The patient-practice relationship
-- is many-to-many, managed via the patient_practices junction table below.

create index idx_patients_auth_token on patients(auth_token) where auth_token is not null;
create index idx_patients_phone on patients(phone);

-- Patient-Practice Junction (many-to-many: each patient can be at multiple clinics)
create table patient_practices (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  enrolled_at timestamptz default now(),     -- When this patient was first enrolled at this practice
  status text default 'active' check (status in ('active', 'inactive')),
  created_at timestamptz default now(),
  unique(patient_id, practice_id)
);

alter table patient_practices enable row level security;

create index idx_patient_practices_patient on patient_practices(patient_id);
create index idx_patient_practices_practice on patient_practices(practice_id);

-- RLS: Practice members can see patient-practice links for their practice
create policy "members_select_patient_practices" on patient_practices
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_practices.practice_id
    )
  );

-- RLS: Navigators/admins can manage patient-practice links
create policy "navigators_manage_patient_practices" on patient_practices
  -- TODO: Expand to per-operation policies per canonical pattern below
  for all using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_practices.practice_id
      and practice_members.role in ('navigator', 'admin')
    )
  );

alter table patients enable row level security;

-- ========================================
-- CANONICAL RLS PATTERN (patients table)
-- All other tables should follow this pattern:
--   1. Separate policy per operation (SELECT, INSERT, UPDATE, DELETE)
--   2. WITH CHECK on INSERT/UPDATE to prevent cross-practice writes
--   3. Role checked via practice_members (NEVER via JWT claims)
--   4. For patients table: practice scope uses patient_practices junction table
--      For all other tables: direct practice_id column (no join chains)
-- ========================================

-- SELECT: Patients see own data
create policy "patients_select_own" on patients
  for select using (auth.uid() = user_id);

-- SELECT: Practice members see patients at their practice (via junction table)
create policy "practice_members_select_patients" on patients
  for select using (
    exists (
      select 1 from patient_practices pp
      join practice_members pm on pm.practice_id = pp.practice_id
      where pp.patient_id = patients.id
      and pm.user_id = auth.uid()
    )
  );

-- INSERT: Only navigators/admins can create patients
-- NOTE: After INSERT, a patient_practices row must also be created to link the patient to the practice
create policy "navigators_insert_patients" on patients
  for insert with check (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.role in ('navigator', 'admin')
    )
  );

-- UPDATE: Navigators/admins can update patients at their practice
create policy "navigators_update_patients" on patients
  for update using (
    exists (
      select 1 from patient_practices pp
      join practice_members pm on pm.practice_id = pp.practice_id
      where pp.patient_id = patients.id
      and pm.user_id = auth.uid()
      and pm.role in ('navigator', 'admin')
    )
  ) with check (
    exists (
      select 1 from patient_practices pp
      join practice_members pm on pm.practice_id = pp.practice_id
      where pp.patient_id = patients.id
      and pm.user_id = auth.uid()
      and pm.role in ('navigator', 'admin')
    )
  );

-- DELETE: Only admins can delete patients (soft-delete preferred)
create policy "admins_delete_patients" on patients
  for delete using (
    exists (
      select 1 from patient_practices pp
      join practice_members pm on pm.practice_id = pp.practice_id
      where pp.patient_id = patients.id
      and pm.user_id = auth.uid()
      and pm.role = 'admin'
    )
  );

-- NOTE FOR ALL OTHER TABLES:
-- Implement per the canonical pattern above (separate SELECT/INSERT/UPDATE/DELETE).
-- The `for all using (...)` shorthand below is a placeholder —
-- production migration must expand each into per-operation policies with WITH CHECK.
-- Unlike patients, all other practice-scoped tables have a direct practice_id column
-- so their RLS uses: practice_members.practice_id = [table].practice_id (no joins needed).

-- Patient History (prior surgeries, conditions, medications — structured from medical records)
create table patient_history (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  history_type text not null check (history_type in ('prior_surgery', 'condition', 'medication', 'allergy', 'family_history', 'social_history')),
  description text not null,
  date_recorded date,
  source text,                                -- 'patient_reported', 'medical_records', 'clinical_note'
  structured_data jsonb,                      -- Type-specific structured fields
  is_active boolean default true,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

alter table patient_history enable row level security;

create policy "patients_select_own_history" on patient_history
  for select using (
    patient_id in (select id from patients where user_id = auth.uid())
  );

create policy "practice_members_select_history" on patient_history
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_history.practice_id
    )
  );

create policy "navigators_manage_history" on patient_history
  -- TODO: Expand to per-operation policies per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_history.practice_id
      and practice_members.role in ('navigator', 'admin')
    )
  );

-- Patient Journeys (the full pipeline -- weeks/months)
create table patient_journeys (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  procedure_type text default 'DIEP_FLAP',
  procedure_variant text,                    -- bilateral, unilateral, with lymph node transfer
  current_gate text default 'ELIGIBILITY' check (current_gate in ('ELIGIBILITY', 'AUTHORIZATION', 'SCHEDULING', 'PATIENT_RESPONSIBILITY', 'SETTLEMENT')),
  status text default 'ACTIVE' check (status in ('ACTIVE', 'COMPLETED', 'CANCELLED')),
  payer_id uuid references payers(id),
  insurance_plan_id uuid references insurance_plans(id),
  provider_id uuid references providers(id),
  facility text,
  surgery_date date,
  langgraph_thread_id text,                  -- LangGraph workflow thread ID
  last_activity_at timestamptz,              -- Updated by agent_actions/timeline_events; used by heartbeat monitor + provider board
  last_activity_summary text,                -- Human-readable: "Follow-up call to BCBS, Tuesday 9:15 AM"; shown on provider board
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

alter table patient_journeys enable row level security;

-- Navigator/admin: full access to practice journeys
create policy "navigator_practice_journeys" on patient_journeys
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_journeys.practice_id
      and practice_members.role in ('navigator', 'admin')
    )
  );

-- Provider: read-only access to practice journeys
create policy "provider_read_journeys" on patient_journeys
  for select using (
    exists (
      select 1 from practice_members
      where practice_members.user_id = auth.uid()
      and practice_members.practice_id = patient_journeys.practice_id
      and practice_members.role = 'provider'
    )
  );

-- Patient: see own journeys
create policy "patient_own_journeys" on patient_journeys
  for select using (
    patient_id in (
      select id from patients where user_id = auth.uid()
    )
  );

-- Gate States (5 administrative gates per Patient Journey)
create table gate_states (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id) not null,
  practice_id uuid references practices(id) not null,
  gate text not null check (gate in ('ELIGIBILITY', 'AUTHORIZATION', 'SCHEDULING', 'PATIENT_RESPONSIBILITY', 'SETTLEMENT')),
  status text default 'NOT_STARTED' check (status in ('NOT_STARTED', 'IN_PROGRESS', 'COMPLETED', 'BLOCKED', 'FAILED')),
  entered_at timestamptz,
  completed_at timestamptz,
  notes text,
  unique(journey_id, gate)
);

alter table gate_states enable row level security;

-- Access gate_states via direct practice_id (no join chain needed)
create policy "practice_members_gate_states" on gate_states
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.practice_id = gate_states.practice_id
      and pm.user_id = auth.uid()
    )
  );

create policy "navigators_manage_gate_states" on gate_states
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.practice_id = gate_states.practice_id
      and pm.user_id = auth.uid()
      and pm.role in ('navigator', 'admin')
    )
  );

-- Clinical Thread (parallel to admin gates)
create table clinical_thread (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id) not null,
  practice_id uuid references practices(id) not null,
  treatment_decided text,                    -- DIEP, implant, fat_transfer, undecided
  clinical_notes jsonb default '[]',         -- Array of {date, note, source}
  patient_concerns jsonb default '[]',       -- Array of {concern, status, resolution}
  recovery_stage text,                       -- pre_treatment, pre_op, post_op_week_1, etc.
  recovery_milestones jsonb default '[]',
  updated_at timestamptz default now()
);

alter table clinical_thread enable row level security;

-- Access clinical_thread via direct practice_id (no join chain needed)
create policy "practice_members_clinical_thread" on clinical_thread
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.practice_id = clinical_thread.practice_id
      and pm.user_id = auth.uid()
    )
  );

create policy "navigators_manage_clinical_thread" on clinical_thread
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.practice_id = clinical_thread.practice_id
      and pm.user_id = auth.uid()
      and pm.role in ('navigator', 'admin')
    )
  );

-- clinical_decisions table REMOVED
-- Gate 0 (Clinical Approval) eliminated. Clinical guidance is a parallel consultative
-- agent that runs alongside all gates, not a prerequisite. Provider makes clinical
-- decisions in-person at the practice. The clinical agent answers patient questions
-- (reactive) and sends proactive messages based on playbook trigger rules (proactive).

-- Encounters (single visits to a practice)
create table encounters (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id) not null,
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id),
  encounter_type text check (encounter_type in ('initial_consult', 'pre_op', 'surgery', 'post_op', 'follow_up')),
  visit_date date,
  summary_json jsonb,                        -- Structured visit summary from ambient capture
  clinical_thread_update jsonb,              -- Updates to clinical thread from this visit
  cpt_codes jsonb,
  diagnoses jsonb,
  follow_ups jsonb,
  patient_approved boolean default false,
  created_at timestamptz default now()
);

alter table encounters enable row level security;

create policy "practice_members_encounters" on encounters
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = encounters.practice_id
    )
  );

create policy "navigators_manage_encounters" on encounters
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = encounters.practice_id
      and pm.role in ('navigator', 'admin')
    )
  );

-- Sessions (room stops within an Encounter -- NFC)
create table sessions (
  id uuid primary key default gen_random_uuid(),
  encounter_id uuid references encounters(id) not null,
  patient_id uuid references patients(id) not null,
  room_id uuid references rooms(id) not null,
  session_data jsonb default '{}',
  ai_summary text,
  ambient_capture boolean default false,
  started_at timestamptz default now(),
  ended_at timestamptz
);

alter table sessions enable row level security;

create policy "practice_members_sessions" on sessions
  for select using (
    exists (
      select 1 from encounters e
      join practice_members pm on pm.practice_id = e.practice_id
      where e.id = sessions.encounter_id
      and pm.user_id = auth.uid()
    )
  );

-- ==========================================
-- MEDICAL RECORDS
-- ==========================================

create table medical_records (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  source_provider text,
  record_type text check (record_type in ('pathology', 'imaging', 'labs', 'operative_notes', 'medications', 'other')),
  structured_data jsonb,
  raw_file_path text,                        -- Supabase Storage path (was R2 URL)
  retrieval_status text default 'pending' check (retrieval_status in ('pending', 'requested', 'received', 'processed')),
  requested_at timestamptz,
  received_at timestamptz,
  processed_at timestamptz,
  created_at timestamptz default now()
);

alter table medical_records enable row level security;

create policy "practice_members_records" on medical_records
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = medical_records.practice_id
    )
  );

create policy "navigators_manage_records" on medical_records
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = medical_records.practice_id
      and pm.role in ('navigator', 'admin')
    )
  );

-- ==========================================
-- INSURANCE & FINANCIAL
-- ==========================================

create table insurance_plans (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  payer_id uuid references payers(id),
  plan_type text,                            -- PPO, HMO, EPO
  member_id text,
  group_number text,
  deductible_total numeric,
  deductible_met numeric default 0,
  oop_max numeric,
  oop_spent numeric default 0,
  coinsurance_rate numeric,
  raw_ocr_data jsonb,
  created_at timestamptz default now()
);

alter table insurance_plans enable row level security;

create policy "practice_members_insurance" on insurance_plans
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = insurance_plans.practice_id
    )
  );

create policy "navigators_manage_insurance" on insurance_plans
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = insurance_plans.practice_id
      and pm.role in ('navigator', 'admin')
    )
  );

create table spending_records (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  journey_id uuid references patient_journeys(id),
  source text not null check (source in ('plaid', 'bill_upload', 'plan_estimate')),
  amount numeric not null,
  merchant_name text,
  category text,
  is_healthcare boolean default false,
  hsa_eligible boolean,
  status text default 'confirmed' check (status in ('confirmed', 'estimated', 'disputed')),
  transaction_date date,
  created_at timestamptz default now()
);

alter table spending_records enable row level security;

create policy "practice_members_spending" on spending_records
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = spending_records.practice_id
    )
  );

create table payments (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id) not null,
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  stripe_payment_intent_id text,
  stripe_payment_link_id text,
  amount numeric not null,
  deo_fee numeric,
  provider_payout numeric,
  status text default 'pending' check (status in ('pending', 'link_sent', 'processing', 'completed', 'failed', 'disputed')),
  created_at timestamptz default now()
);

alter table payments enable row level security;

create policy "practice_members_payments" on payments
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = payments.practice_id
    )
  );

-- ==========================================
-- AI & WORKFLOW
-- ==========================================

create table approval_queue (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id),
  practice_id uuid references practices(id) not null,
  langgraph_thread_id text,
  langgraph_checkpoint_id text,
  action_type text not null check (action_type in ('SUBMIT_AUTH', 'SEND_APPEAL', 'CLINICAL_ESCALATION', 'INITIATE_PAYMENT', 'OTHER')),
  action_payload jsonb not null,
  confidence_score numeric,
  reasoning text,
  evidence jsonb,
  deadline timestamptz,
  status text default 'PENDING' check (status in ('PENDING', 'APPROVED', 'REJECTED', 'EDITED')),
  claimed_by uuid references auth.users(id),        -- Navigator who claimed this item (application-level, not RLS)
  claimed_at timestamptz,                            -- When claimed; stale claims (>30 min) auto-released by worker
  reviewed_by uuid references auth.users(id),
  reviewed_at timestamptz,
  navigator_notes text,
  rejection_reason text check (rejection_reason in ('INCORRECT_DATA', 'MISSING_DOCUMENTATION', 'WRONG_PAYER', 'CLINICAL_CONCERN', 'TIMING_ISSUE', 'OTHER')),
  navigator_correction jsonb,                 -- Structured correction: {field: old_value, new_value, reason}
  created_at timestamptz default now()
);

alter table approval_queue enable row level security;

create policy "navigators_manage_approvals" on approval_queue
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = approval_queue.practice_id
      and pm.role in ('navigator', 'admin')
    )
  );

-- Providers can see (but not modify) approvals
create policy "providers_read_approvals" on approval_queue
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = approval_queue.practice_id
      and pm.role = 'provider'
    )
  );

create table tasks (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id),
  practice_id uuid references practices(id) not null,
  title text not null,
  description text,
  task_type text check (task_type in ('auth_submission', 'records_retrieval', 'clinical_review', 'manual_call', 'other')),
  priority text default 'MEDIUM' check (priority in ('LOW', 'MEDIUM', 'HIGH', 'URGENT')),
  status text default 'PENDING' check (status in ('PENDING', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED')),
  assigned_to uuid references auth.users(id),
  deadline timestamptz,
  completed_at timestamptz,
  completion_notes text,
  created_at timestamptz default now()
);

alter table tasks enable row level security;

create policy "navigators_manage_tasks" on tasks
  -- TODO: Expand to per-operation policies (SELECT/INSERT/UPDATE/DELETE) per canonical pattern on patients table
  for all using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = tasks.practice_id
      and pm.role in ('navigator', 'admin')
    )
  );

create policy "providers_read_tasks" on tasks
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = tasks.practice_id
      and pm.role = 'provider'
    )
  );

create table timeline_events (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id),
  practice_id uuid references practices(id) not null,
  encounter_id uuid references encounters(id),
  session_id uuid references sessions(id),
  actor text not null check (actor in ('AI', 'NAVIGATOR', 'PATIENT', 'SYSTEM', 'VOICE_AI', 'BROWSER_AGENT', 'FAX_AGENT', 'EMAIL_AGENT', 'EGYPT_OPS')),
  event_type text not null,
  title text not null,
  description text,
  metadata jsonb,
  created_at timestamptz default now()
);

alter table timeline_events enable row level security;

create policy "practice_members_timeline" on timeline_events
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = timeline_events.practice_id
    )
  );

create table agent_actions (
  id uuid primary key default gen_random_uuid(),
  journey_id uuid references patient_journeys(id),
  practice_id uuid references practices(id) not null,
  agent_type text not null check (agent_type in ('orchestrator', 'patient_agent', 'voice_ai', 'browser_agent', 'clinical_ai', 'fax_agent', 'email_agent', 'ocr_agent')),
  action_type text not null,
  input_summary text,
  output_summary text,
  confidence_score numeric,
  routing_decision text check (routing_decision in ('AUTO_EXECUTE', 'FLAG_FOR_REVIEW', 'INTERRUPT_FOR_APPROVAL')),
  execution_status text check (execution_status in ('success', 'failed', 'pending_approval', 'interrupted')),
  model_used text,
  tokens_used integer,
  created_at timestamptz default now()
);

alter table agent_actions enable row level security;

create policy "practice_members_agent_actions" on agent_actions
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = agent_actions.practice_id
    )
  );

create table messages (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  practice_id uuid references practices(id) not null,
  channel text default 'sms' check (channel in ('sms', 'whatsapp')),
  direction text not null check (direction in ('inbound', 'outbound')),
  role text not null check (role in ('patient', 'assistant', 'navigator')),
  content text not null,
  media_url text,
  twilio_sid text,
  created_at timestamptz default now()
);

alter table messages enable row level security;

create policy "practice_members_messages" on messages
  for select using (
    exists (
      select 1 from practice_members pm
      where pm.user_id = auth.uid()
      and pm.practice_id = messages.practice_id
    )
  );

-- Patients see their own messages
create policy "patients_own_messages" on messages
  for select using (
    patient_id in (
      select id from patients where user_id = auth.uid()
    )
  );

-- ==========================================
-- PLAYBOOKS
-- ==========================================

create table playbooks (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  file_path text not null,                   -- Path in git repo (e.g., playbooks/voice/bcbs_tx_eligibility.md)
  category text check (category in ('voice', 'browser', 'patient', 'clinical', 'payer_rules')),
  description text,
  version text default '1.0',
  is_active boolean default true,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

alter table playbooks enable row level security;

create policy "authenticated_read_playbooks" on playbooks
  for select using (auth.uid() is not null);

-- ==========================================
-- MEMORY (mem0 + PGVector)
-- ==========================================

-- mem0 manages this table internally, but we define it for visibility
create table private.mem0_memories (
  id text primary key,
  patient_id uuid references patients(id),
  agent_id text,
  content text not null,
  embedding vector(1536),
  metadata jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create index on private.mem0_memories using ivfflat (embedding vector_cosine_ops) with (lists = 100);

-- No RLS -- private schema, accessed only by FastAPI via deo_api role

-- ==========================================
-- LANGGRAPH STATE PERSISTENCE
-- ==========================================

-- LangGraph's PostgreSQL checkpointer creates its own tables in the private schema:
--   private.checkpoints, private.checkpoint_writes, private.checkpoint_blobs
-- These are managed by langgraph-checkpoint-postgres package.
-- Configure checkpointer with: schema_name="private"
-- No RLS -- private schema, accessed only by FastAPI via deo_api role.

-- ==========================================
-- PAYER RULES ENGINE
-- ==========================================

create table payer_rules (
  id uuid primary key default gen_random_uuid(),
  payer_id uuid references payers(id) not null,
  rule_type text not null,
  procedure_type text,
  rule_data jsonb not null,
  playbook_file text,
  effective_date date,
  expiration_date date,
  created_at timestamptz default now()
);

alter table payer_rules enable row level security;

create policy "authenticated_read_payer_rules" on payer_rules
  for select using (auth.uid() is not null);

-- ==========================================
-- PLAID
-- ==========================================

create table private.plaid_connections (
  id uuid primary key default gen_random_uuid(),
  patient_id uuid references patients(id) not null,
  plaid_item_id text unique,
  plaid_access_token_encrypted bytea not null,  -- pgp_sym_encrypt(token, PLAID_ENCRYPTION_KEY)
  institution_name text,
  status text default 'active',
  last_synced_at timestamptz,
  created_at timestamptz default now()
);

-- No RLS -- private schema, accessed only by FastAPI via deo_api role
-- Plaid tokens encrypted with pgp_sym_encrypt for defense-in-depth:
--   INSERT: pgp_sym_encrypt(access_token, current_setting('app.plaid_encryption_key'))
--   SELECT: pgp_sym_decrypt(plaid_access_token_encrypted, current_setting('app.plaid_encryption_key'))
-- PLAID_ENCRYPTION_KEY is set as a Postgres config variable, NOT stored in the table

-- ==========================================
-- AUDIT
-- ==========================================

create table private.access_logs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id),
  user_type text check (user_type in ('navigator', 'provider', 'patient', 'system', 'ai')),
  patient_id uuid references patients(id),
  action text not null,
  resource_type text,
  resource_id uuid,
  ip_address text,
  user_agent text,
  created_at timestamptz default now()
);

-- No RLS -- private schema, written by FastAPI via deo_api role, read by admins only

-- ==========================================
-- INDEXES
-- ==========================================

create index idx_patients_phone on patients(phone);
create index idx_patient_practices_patient on patient_practices(patient_id);
create index idx_patient_practices_practice on patient_practices(practice_id);
create index idx_patients_auth_token on patients(auth_token) where auth_token is not null;
create index idx_journeys_patient on patient_journeys(patient_id);
create index idx_journeys_practice on patient_journeys(practice_id);
create index idx_journeys_status on patient_journeys(status) where status = 'ACTIVE';
create index idx_gate_states_journey on gate_states(journey_id);
create index idx_gate_states_practice on gate_states(practice_id);
create index idx_encounters_journey on encounters(journey_id);
create index idx_encounters_practice on encounters(practice_id);
create index idx_sessions_encounter on sessions(encounter_id);
create index idx_approval_queue_practice on approval_queue(practice_id);
create index idx_approval_queue_status on approval_queue(status) where status = 'PENDING';
create index idx_tasks_practice on tasks(practice_id);
create index idx_tasks_status on tasks(status) where status in ('PENDING', 'IN_PROGRESS');
create index idx_timeline_journey on timeline_events(journey_id);
create index idx_timeline_practice on timeline_events(practice_id);
create index idx_agent_actions_journey on agent_actions(journey_id);
create index idx_agent_actions_practice on agent_actions(practice_id);
create index idx_messages_patient on messages(patient_id);
create index idx_messages_practice on messages(practice_id);
create index idx_medical_records_patient on medical_records(patient_id);
create index idx_spending_patient on spending_records(patient_id);
create index idx_payments_journey on payments(journey_id);
create index idx_practice_members_user on practice_members(user_id);
create index idx_practice_members_practice on practice_members(practice_id);
create index idx_referral_network_practice on referral_network(practice_id);
create index idx_patient_history_patient on patient_history(patient_id);
create index idx_patient_history_practice on patient_history(practice_id);
create index idx_clinical_thread_journey on clinical_thread(journey_id);
create index idx_clinical_thread_practice on clinical_thread(practice_id);
-- clinical_decisions indexes REMOVED (table eliminated)
```

### Entity Relationships

```
auth.users (Supabase Auth)
 +-- practice_members (user <-> practice link with role)

practices
 +-- rooms (1:many)
 |    +-- room_prompts (1:many)
 +-- providers (1:many)
 |    +-- referral_network (many:many -- provider-to-provider referral relationships)
 +-- practice_members (1:many -- users linked to this practice)

patients (GLOBAL -- no practice_id; linked to practices via patient_practices junction)
 +-- patient_practices (many:many junction -- links patients to practices)
 +-- patient_history (1:many -- prior surgeries, conditions, medications; has practice_id)
 +-- patient_journeys (1:many; has practice_id)
 |    +-- gate_states (1:5 -- one per gate: 5 administrative; has practice_id)
 |    +-- clinical_thread (1:1 -- parallel clinical data, consultative/never gating; has practice_id)
 |    +-- encounters (1:many -- visits across the journey)
 |    |    +-- sessions (1:many -- room stops per visit, NFC)
 |    +-- approval_queue (1:many -- LangGraph paused states)
 |    +-- tasks (1:many)
 |    +-- timeline_events (1:many)
 |    +-- spending_records (1:many)
 |    +-- payments (1:many)
 +-- medical_records (1:many)
 +-- insurance_plans (1:many)
 +-- messages (1:many)
 +-- private.mem0_memories (1:many -- fuzzy patient memory)
 +-- private.plaid_connections (1:many)

payers
 +-- payer_rules (1:many)

private schema (not exposed via PostgREST):
 +-- private.mem0_memories
 +-- private.plaid_connections
 +-- private.access_logs
 +-- private.langgraph checkpoints (managed by langgraph-checkpoint-postgres)
```

### Key Schema Changes from v4

| Change | v4 | v5 | Why |
|--------|----|----|-----|
| `patients.auth_token` | Present (custom token auth) | **KEPT** (256-bit URL token, base64url encoded) | Used for patient web page URLs (`/j/[token]`, `/bill/[token]`, etc.). Supabase Auth via `user_id` + JWT handles authenticated API access; `auth_token` handles lightweight URL-based page access for SMS links. |
| `patients.user_id` | Not present | **ADDED** (references auth.users) | Links patient to Supabase Auth user for RLS |
| `patient_practices` junction table | Not present | **ADDED** | Many-to-many: a patient can belong to multiple practices. RLS on patients uses junction table join. |
| `practice_members` table | Not present | **ADDED** | Foundation of RLS permission system. Links users to practices with roles. |
| `practice_id` column | Not present on most tables | **ADDED** to: journeys, gate_states, clinical_thread, encounters, medical_records, insurance_plans, spending_records, payments, approval_queue, tasks, timeline_events, agent_actions, messages | Required for RLS. Every practice-scoped row has a direct `practice_id`. RLS policies check `practice_members.practice_id = [table].practice_id` -- no join chains needed. |
| `approval_queue.reviewed_by` | text (navigator user ID string) | **CHANGED** to uuid references auth.users(id) | Proper foreign key to Supabase Auth users |
| `tasks.assigned_to` | text (navigator ID or 'AI' or 'EGYPT_OPS') | **CHANGED** to uuid references auth.users(id) | Proper foreign key. AI and EGYPT_OPS tasks have null assigned_to. |
| `medical_records.raw_file_url` | Cloudflare R2 URL | **CHANGED** to `raw_file_path` (Supabase Storage path) | Storage moved from R2 to Supabase Storage |
| `access_logs` | user_type + user_identifier strings | **CHANGED** to user_id uuid + user_type | Proper foreign key to Supabase Auth |
| All RLS policies | Not present (application-level checks in FastAPI) | **ADDED** to every user-facing table | Defense in depth. Single permission system. |

---

# STEP 4: Refine Configuration

## Data Provider (Supabase)

```typescript
// src/App.tsx
import { Refine } from "@refinedev/core";
import { dataProvider, liveProvider } from "@refinedev/supabase";
import { supabaseClient } from "./utility/supabaseClient";

function App() {
  return (
    <Refine
      dataProvider={dataProvider(supabaseClient)}
      liveProvider={liveProvider(supabaseClient)}
      authProvider={authProvider}
      resources={resources}
      // ...
    />
  );
}
```

## Supabase Client

```typescript
// src/utility/supabaseClient.ts
import { createClient } from "@refinedev/supabase";

const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL;
const SUPABASE_ANON_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;

export const supabaseClient = createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
  db: { schema: "public" },
  auth: { persistSession: true },
});
```

## Auth Provider (Supabase Auth)

```typescript
// src/authProvider.ts
import { AuthProvider } from "@refinedev/core";
import { supabaseClient } from "./utility/supabaseClient";

export const authProvider: AuthProvider = {
  login: async ({ email, password }) => {
    const { data, error } = await supabaseClient.auth.signInWithPassword({
      email,
      password,
    });
    if (error) return { success: false, error };
    return { success: true, redirectTo: "/" };
  },

  logout: async () => {
    await supabaseClient.auth.signOut();
    return { success: true, redirectTo: "/login" };
  },

  check: async () => {
    const { data } = await supabaseClient.auth.getSession();
    if (data?.session) return { authenticated: true };
    return { authenticated: false, redirectTo: "/login" };
  },

  getIdentity: async () => {
    const { data } = await supabaseClient.auth.getUser();
    if (!data?.user) return null;

    // Fetch practice membership and role
    const { data: membership } = await supabaseClient
      .from("practice_members")
      .select("practice_id, role, practices(name)")
      .eq("user_id", data.user.id)
      .single();

    return {
      id: data.user.id,
      email: data.user.email,
      role: membership?.role,
      practiceId: membership?.practice_id,
      practiceName: membership?.practices?.name,
    };
  },

  getPermissions: async () => {
    const { data } = await supabaseClient.auth.getUser();
    if (!data?.user) return null;

    const { data: membership } = await supabaseClient
      .from("practice_members")
      .select("role")
      .eq("user_id", data.user.id)
      .single();

    return membership?.role;  // "navigator", "provider", or "admin"
  },
};
```

## Live Provider (Supabase Realtime)

```typescript
// Realtime is configured automatically by @refinedev/supabase liveProvider
// When a row changes in approval_queue, tasks, agent_actions, etc.,
// Refine automatically re-fetches the affected list/show views.

// To enable Realtime on specific tables in Supabase:
// 1. Go to Supabase Dashboard > Database > Replication
// 2. Enable Realtime for: approval_queue, tasks, agent_actions,
//    patient_journeys, gate_states, timeline_events
```

## Resource Definitions

```typescript
// src/resources.ts
import { ResourceProps } from "@refinedev/core";

export const resources: ResourceProps[] = [
  // Navigator views
  {
    name: "approval_queue",
    list: "/approvals",
    show: "/approvals/show/:id",
    meta: {
      label: "Approval Queue",
      icon: "shield-check",
    },
  },
  {
    name: "patient_journeys",
    list: "/journeys",
    show: "/journeys/show/:id",
    meta: {
      label: "Journey Board",
      icon: "map",
    },
  },
  {
    name: "tasks",
    list: "/tasks",
    show: "/tasks/show/:id",
    edit: "/tasks/edit/:id",
    meta: {
      label: "Task Queue",
      icon: "clipboard-list",
    },
  },
  {
    name: "patients",
    list: "/patients",
    show: "/patients/show/:id",
    meta: {
      label: "Patients",
      icon: "users",
    },
  },
  {
    name: "agent_actions",
    list: "/agent-actions",
    meta: {
      label: "AI Activity",
      icon: "cpu",
    },
  },
  // Provider views (same resources, read-only enforced by RLS)
  {
    name: "provider_journeys",
    list: "/provider/journeys",
    show: "/provider/journeys/show/:id",
    meta: {
      label: "Journey Grid",
      icon: "grid",
      parent: "provider",
      dataProviderName: "default",  // Uses same Supabase provider
      // Maps to patient_journeys table -- provider role RLS enforces read-only
    },
  },
];
```

## Approval Queue Page (example)

```typescript
// src/pages/approvals/list.tsx
import { useList, useUpdate } from "@refinedev/core";
import { List, Table, Tag, Button, Space } from "@refinedev/antd";

export const ApprovalList: React.FC = () => {
  const { mutate: updateApproval } = useUpdate();

  const handleApprove = async (id: string, threadId: string) => {
    // Update approval status in Supabase
    updateApproval({
      resource: "approval_queue",
      id,
      values: { status: "APPROVED", reviewed_at: new Date().toISOString() },
    });

    // Call FastAPI to resume LangGraph workflow
    await fetch(`${FASTAPI_URL}/ai/resume`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        thread_id: threadId,
        action: "approve",
      }),
    });
  };

  return (
    <List title="Approval Queue">
      <Table
        rowKey="id"
        columns={[
          { title: "Action", dataIndex: "action_type" },
          { title: "Patient", dataIndex: ["patient_journeys", "patients", "first_name"] },
          { title: "Confidence", dataIndex: "confidence_score",
            render: (score) => (
              <Tag color={score >= 0.85 ? "green" : score >= 0.5 ? "orange" : "red"}>
                {(score * 100).toFixed(0)}%
              </Tag>
            ),
          },
          { title: "Reasoning", dataIndex: "reasoning" },
          { title: "Deadline", dataIndex: "deadline" },
          {
            title: "Actions",
            render: (_, record) => (
              <Space>
                <Button type="primary" onClick={() => handleApprove(record.id, record.langgraph_thread_id)}>
                  Approve
                </Button>
                <Button danger>Reject</Button>
              </Space>
            ),
          },
        ]}
      />
    </List>
  );
};
```

---

# STEP 5: FastAPI Endpoints (AI-only, not CRUD)

In v5, FastAPI handles ONLY AI processing, webhook reception, and LangGraph orchestration. All CRUD is handled by Supabase PostgREST.

## Endpoint Reference

### Webhooks (external service callbacks)

| Endpoint | Method | Source | What It Does |
|----------|--------|--------|-------------|
| `POST /webhooks/twilio` | POST | Twilio | Receives inbound SMS. Verifies Twilio signature. Routes to patient AI agent pipeline. Agent reads mem0 + Supabase, generates response, sends reply via Twilio, writes to messages table and mem0 via deo_api role. |
| `POST /webhooks/twilio/status` | POST | Twilio | SMS delivery status callback. Updates message delivery status. |
| `POST /webhooks/stripe` | POST | Stripe | Payment events (payment_intent.succeeded, transfer.created, etc.). Verifies Stripe signature. Updates payments table via deo_api role. Triggers LangGraph Gate 5 state change. |
| `POST /webhooks/plaid` | POST | Plaid | Transaction sync notifications. Verifies Plaid token. Triggers background task to fetch new transactions, filter healthcare MCC codes, create spending_records via deo_api role. |

### AI Agent Endpoints

| Endpoint | Method | Consumer | What It Does |
|----------|--------|----------|-------------|
| `POST /ai/resume` | POST | Refine (navigator) | Receives approval/rejection decision from navigator. Accepts optional `selected_variant` field for branching action variants (Pattern 2). Calls LangGraph `resume()` on the specified thread with the selected variant's payload. Updates approval_queue status via deo_api role. |
| `POST /ai/patient-agent` | POST | Internal (Twilio webhook handler) | Full patient AI pipeline: classify intent, read mem0 + Supabase context, select playbook, call Claude/GPT, write response to mem0 + messages, return SMS text. |
| `POST /ai/voice-dispatch` | POST | LangGraph (internal) | Dispatches outbound voice call. Reads playbook .md. Configures Voice AI platform. Initiates call via Twilio. Logs to agent_actions via deo_api role. |
| `POST /ai/browser-dispatch` | POST | LangGraph (internal) | Dispatches browser agent task. Reads playbook .md. Launches Playwright session. Executes portal automation. Logs results to agent_actions via deo_api role. |
| `POST /ai/ambient-extract` | POST | Refine / NFC view | Receives audio file reference (Supabase Storage path). Calls Claude for transcription + structured extraction. Creates encounter + session records via deo_api role. Updates clinical_thread. |
| `POST /ai/ocr` | POST | Twilio webhook (MMS) / Refine upload | Receives image reference. Calls Claude Vision for OCR (insurance card or bill). Returns structured data. Creates/updates insurance_plans or spending_records via deo_api role. |
| `POST /ai/bill-verify` | POST | LangGraph (Gate 5) | Receives bill data + encounter CPT codes. Calls Claude for verification. Flags discrepancies. Creates Stripe Payment Link if clean. Sends SMS via Twilio. |
| `POST /ai/memory` | POST | Any agent (internal) | Read/write to mem0. Accepts patient_id + content for write. Accepts patient_id + query for search. Returns relevant memories. |

### Endpoint Security Classification

Every FastAPI endpoint must be classified and secured:

| Classification | Auth Method | Examples |
|---------------|------------|---------|
| **User-triggered** | Supabase JWT passed from Refine, verified by FastAPI | `POST /ai/resume`, `POST /ai/ambient-extract` |
| **Internal** | No HTTP auth — called in-process by LangGraph/agents | Voice dispatch, browser dispatch, mem0 read/write |
| **Webhook** | Vendor signature verification (Twilio/Stripe/Plaid) | `POST /webhooks/twilio`, `POST /webhooks/stripe` |

### JWT Verification Middleware (for user-triggered endpoints)

```python
from jose import jwt
from fastapi import Depends, HTTPException, Request
import httpx

SUPABASE_URL = os.getenv("SUPABASE_URL")
SUPABASE_JWT_SECRET = os.getenv("SUPABASE_JWT_SECRET")

async def verify_supabase_jwt(request: Request) -> dict:
    """Verify the Supabase JWT from the Authorization header."""
    auth_header = request.headers.get("Authorization", "")
    if not auth_header.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing bearer token")

    token = auth_header.split(" ", 1)[1]
    try:
        payload = jwt.decode(token, SUPABASE_JWT_SECRET, algorithms=["HS256"], audience="authenticated")
    except jwt.JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

    return payload  # Contains sub (user_id), email, etc.

async def verify_practice_membership(
    payload: dict = Depends(verify_supabase_jwt),
    db=Depends(get_db_pool),
) -> dict:
    """Verify the user belongs to a practice and extract their role."""
    user_id = payload["sub"]
    async with db.acquire() as conn:
        membership = await conn.fetchrow(
            "SELECT practice_id, role FROM practice_members WHERE user_id = $1 AND is_active = true",
            user_id,
        )
    if not membership:
        raise HTTPException(status_code=403, detail="Not a member of any practice")

    return {
        "user_id": user_id,
        "practice_id": str(membership["practice_id"]),
        "role": membership["role"],
    }

# Usage on user-triggered endpoints:
@app.post("/ai/resume")
async def resume_workflow(
    body: ResumeRequest,
    member: dict = Depends(verify_practice_membership),
):
    # member["practice_id"] ensures the user can only resume workflows in their practice
    ...
```

**Rule:** Every user-triggered endpoint MUST use `verify_practice_membership`. Internal endpoints (called by LangGraph/agents in-process) do NOT need HTTP auth — they run in the same process as FastAPI and use the `deo_api` database role directly.

### MCP Servers (internal, not HTTP)

MCP servers run as Python modules inside the FastAPI process. LibreChat connects to them via MCP protocol (stdio transport). They are NOT exposed as HTTP endpoints.

```python
# Example: deo-patient MCP server tool
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("deo-patient")

@server.tool()
async def get_patient(patient_id: str) -> list[TextContent]:
    """Get patient details by ID."""
    async with db_pool.acquire() as conn:
        row = await conn.fetchrow(
            "SELECT * FROM patients WHERE id = $1", patient_id
        )
        return [TextContent(type="text", text=json.dumps(dict(row)))]

@server.tool()
async def get_journey(journey_id: str) -> list[TextContent]:
    """Get patient journey with gate states."""
    async with db_pool.acquire() as conn:
        journey = await conn.fetchrow(
            "SELECT * FROM patient_journeys WHERE id = $1", journey_id
        )
        gates = await conn.fetch(
            "SELECT * FROM gate_states WHERE journey_id = $1 ORDER BY gate", journey_id
        )
        result = {**dict(journey), "gates": [dict(g) for g in gates]}
        return [TextContent(type="text", text=json.dumps(result))]
```

### Health Check

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `GET /health` | GET | Returns 200 if FastAPI is running. Checks Supabase Postgres connectivity. Used by VPS health monitoring. |

---

# STEP 6: LangGraph State Machines

## Patient Journey Workflow (main graph)

```python
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver
from langgraph.types import interrupt, Command
from typing import TypedDict, Literal

class JourneyState(TypedDict):
    patient_id: str
    journey_id: str
    practice_id: str
    current_gate: str
    payer_code: str
    insurance_plan: dict
    eligibility_result: dict | None
    auth_status: dict | None
    scheduling_result: dict | None
    responsibility_estimate: dict | None
    settlement_status: dict | None
    pending_approval: dict | None

# NOTE: Gate 0 (Clinical Approval) has been REMOVED.
# Clinical guidance is a separate parallel agent (see Agent Roster in STEP 7B).
# It runs alongside all gates — reactive (patient asks clinical Qs) and proactive
# (playbook trigger rules: "if X and Y, send Z"). It never gates the admin pipeline.
# Provider makes clinical decisions in-person at the practice, not in Refine.
# The LangGraph workflow starts directly at Gate 1 (Eligibility).

# Gate 1: Eligibility
async def check_eligibility(state: JourneyState) -> JourneyState:
    """Voice AI or Browser Agent checks eligibility with payer."""
    playbook = load_playbook(f"voice/{state['payer_code']}_eligibility.md")
    result = await dispatch_voice_or_browser(playbook, state)

    # Update gate_states in Supabase via deo_api role
    await update_gate(state["journey_id"], "ELIGIBILITY", "COMPLETED")
    await log_timeline_event(state, "ELIGIBILITY_VERIFIED", result)

    return {**state, "eligibility_result": result, "current_gate": "AUTHORIZATION"}

# Gate 2: Authorization
async def draft_auth_package(state: JourneyState) -> JourneyState:
    """Claude drafts auth package from medical records + payer rules."""
    records = await get_medical_records(state["patient_id"])
    payer_rules = await get_payer_rules(state["payer_code"], "DIEP_FLAP")
    package = await claude_draft_auth(records, payer_rules, state)

    # Always interrupt for navigator approval
    # Supports 3 interaction patterns:
    # Pattern 1: Proactive suggested next action (standard single-action)
    # Pattern 2: Branching variants (action_payload.type = "variants")
    # Pattern 3: Channel-specific buttons (execution_channel field)
    approval = interrupt({
        "action_type": "SUBMIT_AUTH",
        "execution_channel": "browser",
        "channel_config": {"target": "availity", "playbook": "browser/availity_auth_submission.md"},
        "action_payload": package,
        "confidence_score": 0.3,
        "reasoning": "Auth package requires navigator review before submission",
        "evidence": {"records_count": len(records), "payer": state["payer_code"]},
    })

    if approval["action"] == "approve":
        await submit_auth_via_portal(package, state)
        await update_gate(state["journey_id"], "AUTHORIZATION", "IN_PROGRESS")
    elif approval["action"] == "reject":
        await log_rejection(state, approval["notes"])

    return {**state, "auth_status": {"submitted": True}}

async def track_auth_status(state: JourneyState) -> JourneyState:
    """Check auth status every 3 business days."""
    result = await dispatch_voice_or_browser(
        load_playbook(f"voice/{state['payer_code']}_auth_status.md"), state
    )

    if result["status"] == "approved":
        await update_gate(state["journey_id"], "AUTHORIZATION", "COMPLETED")
        return {**state, "auth_status": result, "current_gate": "SCHEDULING"}
    elif result["status"] == "denied":
        # Trigger appeal workflow
        return {**state, "auth_status": result}
    else:
        # Still pending -- schedule next check
        return {**state, "auth_status": result}

# Gate 3: Scheduling
async def schedule_surgery(state: JourneyState) -> JourneyState:
    """Voice AI calls facility to schedule OR."""
    result = await dispatch_voice_or_browser(
        load_playbook("voice/facility_scheduling.md"), state
    )
    await update_gate(state["journey_id"], "SCHEDULING", "COMPLETED")
    return {**state, "scheduling_result": result, "current_gate": "PATIENT_RESPONSIBILITY"}

# Gate 4: Patient Responsibility
async def calculate_responsibility(state: JourneyState) -> JourneyState:
    """Claude calculates OOP estimate from plan data."""
    estimate = await claude_calculate_oop(state["insurance_plan"], state)

    # Send estimate to patient via SMS
    await send_sms(state["patient_id"],
        f"Your estimated out-of-pocket for DIEP flap: ${estimate['total']:.2f}. "
        f"Details: {WEB_URL}/estimate/{state['journey_id']}"
    )

    await update_gate(state["journey_id"], "PATIENT_RESPONSIBILITY", "COMPLETED")
    return {**state, "responsibility_estimate": estimate, "current_gate": "SETTLEMENT"}

# Gate 5: Settlement
async def verify_and_collect(state: JourneyState) -> JourneyState:
    """Verify bills and collect payment."""
    bills = await get_pending_bills(state["journey_id"])
    verification = await claude_verify_bills(bills, state)

    if verification["discrepancies"]:
        # Interrupt for navigator review
        approval = interrupt({
            "action_type": "INITIATE_PAYMENT",
            "action_payload": verification,
            "confidence_score": 0.2,
            "reasoning": f"Bill has {len(verification['discrepancies'])} discrepancies",
        })
    else:
        # Clean bill -- create payment link
        payment_link = await create_stripe_payment_link(
            amount=verification["patient_responsibility"],
            connected_account=state.get("provider_stripe_id"),
        )
        await send_sms(state["patient_id"],
            f"Your verified bill is ready. Amount: ${verification['patient_responsibility']:.2f}. "
            f"Pay securely: {payment_link}"
        )

    return {**state, "settlement_status": verification}

# Build the graph
def build_journey_graph():
    builder = StateGraph(JourneyState)

    # 5 administrative gates — no clinical gate (clinical runs as parallel agent)
    builder.add_node("eligibility", check_eligibility)
    builder.add_node("draft_auth", draft_auth_package)
    builder.add_node("track_auth", track_auth_status)
    builder.add_node("scheduling", schedule_surgery)
    builder.add_node("responsibility", calculate_responsibility)
    builder.add_node("settlement", verify_and_collect)

    builder.add_edge(START, "eligibility")  # Workflow starts at Gate 1
    builder.add_edge("eligibility", "draft_auth")
    builder.add_edge("draft_auth", "track_auth")
    builder.add_conditional_edges("track_auth", route_auth_result)
    builder.add_edge("scheduling", "responsibility")
    builder.add_edge("responsibility", "settlement")
    builder.add_edge("settlement", END)

    return builder.compile(
        checkpointer=AsyncPostgresSaver.from_conn_string(DEO_API_DB_URL)
    )

def route_auth_result(state: JourneyState) -> str:
    if state["auth_status"]["status"] == "approved":
        return "scheduling"
    elif state["auth_status"]["status"] == "denied":
        return "draft_auth"  # Re-draft as appeal
    else:
        return "track_auth"  # Re-check later
```

## Onboarding Workflow

```python
class OnboardingState(TypedDict):
    patient_id: str
    practice_id: str
    phone: str
    step: str
    insurance_captured: bool
    bank_linked: bool
    consent_signed: bool
    wallet_issued: bool
    records_requested: bool

async def capture_insurance(state: OnboardingState) -> OnboardingState:
    """Patient texts photo of insurance card. Claude Vision extracts data."""
    await send_sms(state["phone"],
        "Welcome to DEO! Please text a photo of the front and back of your insurance card."
    )
    # Wait for MMS response via Twilio webhook
    # Claude Vision processes when received
    return {**state, "step": "insurance", "insurance_captured": True}

async def link_bank(state: OnboardingState) -> OnboardingState:
    """Send Plaid Link via SMS."""
    await send_sms(state["phone"],
        f"Link your bank account for easy payments: {WEB_URL}/plaid-link/{state['patient_id']}"
    )
    return {**state, "step": "bank", "bank_linked": True}

async def request_consent(state: OnboardingState) -> OnboardingState:
    """Send consent form link via SMS."""
    await send_sms(state["phone"],
        f"Please review and sign your consent form: {WEB_URL}/consent/{state['patient_id']}"
    )
    return {**state, "step": "consent", "consent_signed": True}

async def issue_wallet_pass(state: OnboardingState) -> OnboardingState:
    """Generate and send Apple/Google Wallet pass."""
    pass_url = await generate_wallet_pass(state["patient_id"])
    await send_sms(state["phone"],
        f"Add your DEO pass to your phone's wallet for clinic check-in: {pass_url}"
    )
    return {**state, "step": "wallet", "wallet_issued": True}

async def request_records(state: OnboardingState) -> OnboardingState:
    """Create tasks for Egypt ops team to retrieve medical records."""
    await create_task(
        practice_id=state["practice_id"],
        title=f"Retrieve medical records for patient {state['patient_id']}",
        task_type="records_retrieval",
        priority="HIGH",
    )
    return {**state, "step": "records", "records_requested": True}
```

### Scheduler Architecture

All scheduled/background work runs in a **dedicated worker container**, NOT in the FastAPI web process.

```yaml
# docker-compose.yml (worker service — added alongside fastapi service)
services:
  fastapi:
    build: ./packages/backend
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000
    # Web process: handles HTTP requests only. No background scheduling.

  worker:
    build: ./packages/backend
    command: python -m app.worker
    # Worker process: runs scheduled tasks with advisory locks.
    # Same codebase, different entrypoint.
```

**Why a separate container:**
- The web process must respond to requests quickly. Long-running tasks (auth follow-ups, Plaid sync, patient digests) block the event loop if run in-process.
- Advisory locks prevent duplicate execution: if the worker is scaled to 2+ replicas, only one acquires the lock.
- Worker crashes don't affect the web API. Web crashes don't stall background tasks.

**Scheduling approach:**
- The worker uses `asyncio.sleep()` loops or `APScheduler` (async mode) internally.
- Each scheduled task acquires a PostgreSQL advisory lock before executing:

```python
async def run_with_lock(conn, lock_id: int, task_fn):
    """Run a task only if this worker acquires the advisory lock."""
    acquired = await conn.fetchval("SELECT pg_try_advisory_lock($1)", lock_id)
    if not acquired:
        return  # Another worker is already running this task
    try:
        await task_fn()
    finally:
        await conn.execute("SELECT pg_advisory_unlock($1)", lock_id)
```

**Scheduled tasks:**

| Task | Frequency | Lock ID | What It Does |
|------|-----------|---------|-------------|
| Auth follow-up | Every 1 hour | 1001 | Check IN_PROGRESS gates > 3 business days, trigger follow-up call/portal check |
| Plaid transaction sync | Daily at 2 AM UTC | 1002 | Sync transactions for all active plaid_connections |
| Patient weekly digest | Monday 9 AM CT | 1003 | SMS summary of journey status to each active patient |
| Stuck gate detector | Every 1 hour | 1004 | Flag gates IN_PROGRESS > 7 days, create navigator task |
| **Heartbeat monitor** | Every 1 hour | 1006 | **48-hour rule enforcement.** Query journeys where `last_activity_at` < now() - 48h and status = ACTIVE. For each: read `current_gate` + days-in-gate, select template from `patient/status_updates.md` playbook, dispatch Patient SMS Agent to send heartbeat text. Updates `last_activity_at` and `last_activity_summary` after send. |
| **Stalled indicator** | Every 1 hour | 1007 | Query journeys where `last_activity_at` < now() - 72h and status = ACTIVE. Set a `stalled` flag on the journey (provider board shows this). Clears automatically when next `timeline_event` is created. |
| Stale claim expiry | Every 10 min | 1008 | Clear `claimed_by`/`claimed_at` on `approval_queue` rows where `claimed_at` > 30 min ago and status = PENDING |
| Checkpoint cleanup | Weekly | 1005 | Prune completed journey checkpoints older than 90 days |

---

# STEP 7: MCP Servers (7 Domain Servers)

MCP servers expose DEO's domain logic as durable, reusable tools. LibreChat connects to them for the navigator's AI sidebar. Any future MCP client can also connect.

## Server Definitions

### deo-patient

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `get_patient` | patient_id | Full patient record with insurance, journey status | LibreChat, LangGraph |
| `search_patients` | query (name, phone, member_id) | List of matching patients | LibreChat |
| `get_journey` | journey_id | Journey with gate states and clinical thread | LibreChat, LangGraph |
| `list_journeys` | practice_id, filters (gate, status, payer) | Filtered list of active journeys | LibreChat |
| `get_encounters` | journey_id | All encounters for a journey | LibreChat |
| `get_sessions` | encounter_id | All sessions (room stops) for an encounter | LibreChat |
| `get_insurance` | patient_id | Insurance plan details with deductible status | LibreChat, LangGraph |

### deo-auth

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `get_auth_status` | journey_id | Current auth status, reference #, last check date | LibreChat, LangGraph |
| `get_auth_history` | journey_id | Timeline of all auth-related events | LibreChat |
| `draft_auth_package` | journey_id, payer_code | Draft auth with medical records + WHCRA citations | LangGraph |
| `submit_auth` | journey_id, package_data | Submit auth to payer portal (triggers browser agent) | LangGraph |
| `check_auth_deadline` | journey_id | Days until auth expires, appeal window status | LangGraph |

### deo-clinical

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `get_medical_records` | patient_id, record_type (optional) | Assembled medical records | LibreChat, Patient AI |
| `get_clinical_thread` | journey_id | Full clinical thread (treatment, concerns, milestones) | LibreChat, Patient AI |
| `search_clinical_history` | patient_id, query | Semantic search over clinical data | LibreChat |
| `get_recovery_stage` | journey_id | Current recovery stage + milestones | Patient AI |
| `flag_clinical_concern` | journey_id, concern_text | Creates clinical escalation (always interrupt) | Patient AI |

### deo-approval

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `list_pending_approvals` | practice_id | All PENDING approvals with reasoning | LibreChat, Refine |
| `approve_action` | approval_id, notes | Marks approved, triggers LangGraph resume | Refine (via FastAPI) |
| `reject_action` | approval_id, reason | Marks rejected, logs reason | Refine (via FastAPI) |
| `edit_action` | approval_id, edited_payload, notes | Marks edited, triggers resume with changes | Refine (via FastAPI) |
| `get_approval_detail` | approval_id | Full approval with evidence and context | LibreChat |

### deo-tasks

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `list_tasks` | practice_id, filters (status, priority, type) | Filtered task list | LibreChat, Refine |
| `create_task` | title, description, type, priority, deadline | New task record | LangGraph, any agent |
| `complete_task` | task_id, completion_notes | Marks task completed | Refine |
| `assign_task` | task_id, user_id | Assigns to navigator or ops team | Refine |
| `get_task_detail` | task_id | Full task with journey context | LibreChat |

### deo-billing

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `verify_bill` | bill_data, journey_id | Discrepancy report (vs encounter CPT codes) | LangGraph (Gate 5) |
| `get_spending_summary` | patient_id | Total OOP, by source, HSA-eligible breakdown | LibreChat, Patient AI |
| `get_hsa_eligible` | patient_id | HSA-eligible spending with IRS documentation | Patient AI |
| `create_payment_link` | journey_id, amount | Stripe Payment Link URL | LangGraph (Gate 5) |
| `get_payment_status` | journey_id | Payment link status, collection status | LibreChat, Patient AI |

### deo-payer

| Tool | Parameters | Returns | Used By |
|------|-----------|---------|---------|
| `get_payer_rules` | payer_code, procedure_type | All rules for this payer + procedure | LangGraph, Voice AI |
| `get_auth_requirements` | payer_code, cpt_codes | Specific auth requirements | LangGraph, LibreChat |
| `get_followup_cadence` | payer_code | How often to follow up on pending auth | LangGraph |
| `get_denial_action` | payer_code, denial_reason | Recommended appeal strategy | LangGraph, LibreChat |
| `get_playbook` | playbook_name | Full .md playbook content | Voice AI, Browser Agent |

## Architecture

```
+---------------+     +----------------------------------+
| LIBRECHAT     |---->|         MCP SERVERS              |
| (Navigator    |     |                                  |
|  sidebar)     |     |  deo-patient  --+                |
+---------------+     |  deo-auth     --+                |
                      |  deo-clinical --+                |
+---------------+     |  deo-approval --+--> Supabase    |
| LANGGRAPH     |---->|  deo-tasks    --+    Postgres    |
| (Orchestr.)   |     |  deo-billing  --+    (via        |
+---------------+     |  deo-payer    --+    deo_api role)|
                      |                                  |
+---------------+     |  Each server runs as a Python    |
| PATIENT AI    |---->|  module inside FastAPI process.   |
| AGENT         |     |  MCP protocol over stdio for     |
+---------------+     |  LibreChat, direct Python calls  |
                      |  for internal consumers.         |
                      +----------------------------------+
```

### MCP Practice Isolation

Every MCP tool that accesses patient data MUST enforce practice isolation. The pattern:

```python
@server.tool()
async def get_patient(patient_id: str, practice_id: str, caller_user_id: str) -> list[TextContent]:
    """Get patient details — practice-isolated."""
    async with db_pool.acquire() as conn:
        # ALWAYS filter by practice_id to prevent cross-practice data access
        row = await conn.fetchrow(
            "SELECT * FROM patients WHERE id = $1 AND practice_id = $2",
            patient_id, practice_id
        )
        if not row:
            return [TextContent(type="text", text="Patient not found in this practice")]

        # Audit log
        await conn.execute(
            "INSERT INTO private.access_logs (user_id, user_type, patient_id, action, resource_type) "
            "VALUES ($1, $2, $3, $4, $5)",
            caller_user_id, "navigator", patient_id, "MCP_READ", "patients"
        )

        return [TextContent(type="text", text=json.dumps(dict(row)))]
```

**Rules:**
1. Every MCP tool that reads patient data requires `practice_id` + `caller_user_id` parameters
2. Every SQL query includes `AND practice_id = $N` — even though FastAPI bypasses RLS, MCP tools enforce isolation in application code
3. Every patient data access writes to `private.access_logs` for HIPAA audit trail
4. LibreChat passes `practice_id` and `caller_user_id` from the navigator's session context

---

# STEP 7B: Agent Architecture

## Per-Capability Model

DEO uses a per-capability agent model: each agent has a specific capability (voice calls, browser automation, SMS, fax, email) rather than a per-patient model. The same agent code handles all patients — patient context comes from mem0 + Supabase queries at runtime.

## Agent Roster

| Agent | Capability | Channel | Trigger | Confidence | Model |
|-------|-----------|---------|---------|:----------:|-------|
| **Orchestrator** | LangGraph workflow execution | Internal | Journey creation / gate transitions | -- | Opus 4.6 |
| **Patient SMS Agent** | Two-way patient communication + **proactive heartbeat outbound** | Twilio SMS | **Inbound:** Patient SMS. **Event-driven outbound:** Gate transition, auth denial, P2P scheduled → immediate status SMS per `patient/transition_messages.md`. **Heartbeat outbound:** Scheduled worker detects 48h inactivity → gate-specific status SMS per `patient/status_updates.md`. Both playbooks are file-editable (Tier 3). | HIGH/MED/LOW | Sonnet 4.6 |
| **Voice AI Agent** | Outbound phone calls (IVR + human) | Twilio SIP | LangGraph dispatch | MED | Sonnet 4.6 |
| **Browser Agent** | Payer portal automation | Playwright | LangGraph dispatch | MED | Sonnet 4.6 |
| **Clinical AI Agent** | Clinical Q&A + triage + proactive outreach | SMS / internal | **Reactive:** Patient clinical question via SMS. **Proactive:** Playbook trigger rules — "if X and Y, send Z" (e.g., surgery_date set → pre-op education; gate completed → status update; post-op day N → recovery check-in). Evaluated on gate transitions, timeline events, and scheduled checks. | LOW (always for escalations) | Sonnet 4.6 |
| **OCR Agent** | Document extraction (cards, bills, records) | Internal | MMS upload or Refine upload | HIGH | Sonnet 4.6 (Vision) |
| **Fax Agent** | Inbound/outbound fax processing | Twilio Fax / eFax API | Inbound fax webhook / LangGraph dispatch | HIGH | Sonnet 4.6 |
| **Email Agent** | Inbound/outbound email communication | SendGrid / SES | Inbound email webhook / LangGraph dispatch | MED | Sonnet 4.6 |

## Heartbeat System (48-Hour Rule)

**Principle:** Treat silence as a bug. Every gap in the timeline where a patient or provider is waiting should have a defined message that goes out automatically. No patient should go more than 48 hours without a proactive text message, even if nothing has changed.

**Architecture:** The heartbeat system is NOT a new agent. It's the Patient SMS Agent with a proactive outbound mode, dispatched by the scheduled worker, driven by two file-editable playbooks.

### Heartbeat Trigger Rules

These follow the same "if X and Y, send Z" pattern as the Clinical Agent's proactive triggers, but for administrative status gaps:

| Trigger | Timing | Action | Playbook |
|---------|--------|--------|----------|
| Gate unchanged 48h + no `timeline_event` in 48h | Checked hourly by heartbeat monitor (Lock 1006) | Send gate-specific heartbeat SMS to patient | `patient/status_updates.md` |
| Gate unchanged 72h + no `timeline_event` in 72h | Checked hourly by stalled indicator (Lock 1007) | Set `stalled` flag on journey → provider board shows indicator | (internal) |
| Auth denial received | **Within 15 minutes** (event-driven, not scheduled) | Send patient reassurance SMS + update provider board | `patient/transition_messages.md` |
| P2P review scheduled | **Within 1 hour** | Send patient notification with date | `patient/transition_messages.md` |
| Gate transition (any) | **Immediately** (event-driven) | Send patient status update SMS | `patient/transition_messages.md` |
| Gate → BLOCKED | **Within 15 minutes** | Send patient "we hit a snag" message + navigator task created | `patient/transition_messages.md` |

### Playbook Files

Two Tier 3 file-editable playbooks drive all outbound patient messaging:

1. **`patient/status_updates.md`** — Heartbeat messages keyed to `gate × days-in-gate`. Used during silent gaps when nothing has changed. High confidence (auto-execute). Templates include variable placeholders: `[PAYER]`, `[DATE]`, `[FACILITY]`, `[AMOUNT]`, `[CURRENT_STEP]`.

2. **`patient/transition_messages.md`** — Event-driven messages with timing SLAs. Triggered immediately on gate transitions, auth decisions, scheduling confirmations, and payment events. Each template has a max-delay SLA (e.g., auth denial → 15 min).

### Provider Board: Last Activity Line

The provider board (Refine task 2.10) reads `patient_journeys.last_activity_summary` and `last_activity_at` to show a last-activity line under each gate color:

```
Authorization: Yellow (Day 9)
Last: Follow-up call to BCBS, Tuesday 9:15 AM
```

This is updated by every `timeline_event` and `agent_action` creation. The worker updates it when heartbeat messages are sent. After 72h inactivity, a "Stalled" badge appears.

### Flow

```
Scheduled worker (hourly)
        │
        ▼
  Query: journeys WHERE last_activity_at < now() - 48h AND status = 'ACTIVE'
        │
        ▼
  For each journey:
    1. Read current_gate + days_in_gate
    2. Look up template in patient/status_updates.md
    3. Fill variables ([PAYER], [DATE], etc.) from Supabase
    4. Dispatch Patient SMS Agent with template + patient_id
    5. Agent sends SMS via Twilio
    6. Log to agent_actions + timeline_events
    7. Update last_activity_at + last_activity_summary on patient_journeys
```

Event-driven messages (auth denial, gate transition, etc.) follow the same flow but are triggered by LangGraph nodes or webhook handlers, not the scheduled worker. They read from `patient/transition_messages.md` instead.

## Fax Agent

Healthcare still runs on fax. Medical records, auth decisions, and denial letters arrive by fax. DEO must send fax for records requests and auth submissions.

### Inbound Fax Flow

```
Fax arrives at DEO fax number (Twilio Fax or eFax)
    |
    v
Webhook -> FastAPI /webhooks/fax
    |
    v
Download fax PDF from Twilio/eFax
    |
    v
Upload to Supabase Storage (private.medical-records bucket)
    |
    v
Claude Vision: classify document type
  - Auth decision letter -> update gate_states, create timeline_event
  - Medical records -> process into medical_records table
  - Denial letter -> trigger appeal workflow in LangGraph
  - Unknown -> create task for navigator review
    |
    v
Log to agent_actions + timeline_events
```

### Outbound Fax Flow

```
LangGraph dispatches fax task (e.g., records request, auth submission)
    |
    v
Fax Agent generates cover sheet + document
    |
    v
Send via Twilio Fax API / eFax API
    |
    v
Track delivery status via webhook
    |
    v
Log to agent_actions + timeline_events
    |
    v
If delivery fails -> retry once, then create task for navigator
```

## Email Agent

Some facilities and providers communicate via email. Appointment confirmations, referral letters, and some payer communications arrive by email.

### Inbound Email Flow

```
Email arrives at inbox (e.g., nav@deo.health via SendGrid Inbound Parse)
    |
    v
Webhook -> FastAPI /webhooks/email
    |
    v
Parse: sender, subject, body, attachments
    |
    v
Claude: classify and extract
  - Appointment confirmation -> update scheduling in Supabase
  - Referral letter -> process into medical_records
  - Payer communication -> route to appropriate gate
  - Patient email -> route to Patient SMS Agent (cross-channel)
  - Unknown -> create task for navigator
    |
    v
Attachments -> Supabase Storage
    |
    v
Log to agent_actions + timeline_events
```

### Outbound Email Flow

```
LangGraph or navigator dispatches email
    |
    v
Email Agent composes email from template + patient data
    |
    v
Send via SendGrid / SES
    |
    v
Track delivery/open/bounce via webhook
    |
    v
Log to agent_actions + timeline_events
```

## Clinical Agent (Parallel, Never Gating)

The clinical agent runs **alongside** the administrative pipeline, not as a gate within it. Provider makes clinical decisions in-person at the practice. The clinical agent serves patients with clinical guidance throughout their journey.

### Two Modes of Operation

**Reactive (patient-triggered):**
```
Patient sends clinical question via SMS
    |
    v
Patient SMS Agent detects clinical intent (vs administrative)
    |
    v
Route to Clinical Agent
    |
    v
Clinical Agent loads:
  - clinical_thread for this journey
  - medical_records for this patient
  - clinical_qa.md playbook (safety rails, thresholds)
  - mem0 patient memory (prior concerns, preferences)
    |
    v
Claude generates response with safety rails:
  - Emergency symptoms (chest pain, breathing, high fever) → ALWAYS escalate
    → Create task for navigator, tell patient to call 911/office
  - Medication interactions → ALWAYS escalate
  - All other clinical Qs → Answer with conservative thresholds + disclaimer
    |
    v
Send response via Twilio SMS. Log to agent_actions + messages.
```

**Proactive (playbook-triggered):**
```
Trigger event occurs (gate transition, timeline event, scheduled check)
    |
    v
Clinical Agent evaluates playbook trigger rules:
  Rules are defined in clinical playbook .md files, e.g.:
  - "if gate AUTHORIZATION completed → send: 'Great news, your insurance approved the procedure'"
  - "if surgery_date set AND days_until_surgery <= 7 → send: pre-op education package"
  - "if surgery_date set AND days_until_surgery == 1 → send: day-before surgery reminders"
  - "if journey status COMPLETED AND post_op_day == 1 → send: first recovery check-in"
  - "if journey status COMPLETED AND post_op_day == 3 → send: drain management check-in"
  - "if journey status COMPLETED AND post_op_day == 7 → send: weekly recovery milestone"
  - "if patient reports symptom X AND condition Y → send message Z"
    |
    v
If rule matches:
  - Load clinical context (clinical_thread, medical_records, mem0)
  - Generate personalized message using Claude + playbook template
  - Send via Twilio SMS
  - Log to agent_actions + timeline_events
    |
    v
If no rules match: no action (silent pass)
```

### Trigger Evaluation Points

The clinical agent evaluates playbook triggers at these moments:
1. **Gate transitions** — when any gate_states row changes status (via LangGraph or webhook)
2. **Timeline events** — when a new timeline_event is created (surgery scheduled, auth approved, etc.)
3. **Scheduled checks** — daily cron job evaluates time-based rules (days until surgery, post-op day N)
4. **Patient intake** — when a new journey is created, send welcome + clinical context message

### What the Oncologist Defines

The oncologist writes the clinical playbooks that define:
- **Trigger rules:** The "if X and Y" conditions and what message to send
- **Triage thresholds:** Temperature > 101.5°F → call office. Chest pain → call 911.
- **Recovery stages:** Week-by-week definitions of what's normal vs concerning
- **Safety rails:** Which symptoms always escalate, which get conservative answers
- **Pre-op education:** What to tell patients before surgery (medications to stop, what to expect)
- **Post-op milestones:** Day 1, 3, 7, 14, 30 — what to check and what to tell patients

## Agent Action Logging

Every agent action is logged in the `agent_actions` table with:
- `agent_type`: identifies which agent acted
- `action_type`: what the agent did
- `confidence_score`: how confident the agent was
- `routing_decision`: AUTO_EXECUTE, FLAG_FOR_REVIEW, or INTERRUPT_FOR_APPROVAL
- `model_used`: which AI model was used
- `tokens_used`: cost tracking

---

# STEP 8: Deployment Architecture

## Overview

```
+---------------------------------------------------+
|                    INTERNET                         |
+---------------------------------------------------+
       |              |              |         |
       v              v              v         v
+------------+  +------------+  +---------+  +--------+
| SUPABASE   |  |    VPS     |  | VERCEL  |  |EXTERNAL|
| (hosted)   |  | (Docker)   |  | (hosted)|  |SERVICES|
|            |  |            |  |         |  |        |
| - Postgres |  | - FastAPI  |  | - Refine|  | Twilio |
| - PostgREST|  | - Worker   |  |   (Next)|  | Stripe |
| - GoTrue   |  | - LibreChat|  | - Patient|  | Plaid  |
| - Storage  |  |            |  |   pages |  | Claude |
| - Realtime |  |            |  |   (Next)|  | OpenAI |
+------------+  +------------+  +---------+  +--------+
```

## Supabase (fully hosted -- supabase.com)

| Component | What It Handles | Config |
|-----------|----------------|--------|
| Postgres | All structured data, PGVector, LangGraph checkpoints | Pro plan ($25/mo). PGVector extension enabled. |
| PostgREST | Auto-generated REST API for all tables | Enabled by default. Refine connects here. |
| GoTrue | Auth for navigator, provider, patient | Email/password for nav/provider. Phone OTP for patient. |
| Storage | Insurance cards, bills, medical records, audio (temp) | Default bucket with storage policies. |
| Realtime | Live updates for Refine views | Enabled on key tables (approval_queue, tasks, agent_actions, patient_journeys, gate_states). |

## VPS (Docker containers -- Railway/Fly.io/Render)

```yaml
# docker-compose.yml
version: "3.8"

services:
  fastapi:
    build: ./backend
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000
    # Web process: handles HTTP requests only. No background scheduling.
    ports:
      - "8000:8000"
    environment: &backend-env
      - DEO_API_DB_URL=postgresql://deo_api:${DEO_API_PASSWORD}@${SUPABASE_DB_HOST}:5432/postgres
      - DEO_API_PASSWORD=${DEO_API_PASSWORD}
      - SUPABASE_SERVICE_ROLE_KEY=${SERVICE_ROLE_KEY}  # For Storage + Auth admin ONLY
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_JWT_SECRET=${SUPABASE_JWT_SECRET}
      - PLAID_ENCRYPTION_KEY=${PLAID_ENCRYPTION_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - TWILIO_ACCOUNT_SID=${TWILIO_SID}
      - TWILIO_AUTH_TOKEN=${TWILIO_TOKEN}
      - STRIPE_SECRET_KEY=${STRIPE_KEY}
      - PLAID_CLIENT_ID=${PLAID_CLIENT_ID}
      - PLAID_SECRET=${PLAID_SECRET}
      - MEM0_CONFIG_PATH=/app/config/mem0.json
    volumes:
      - ./playbooks:/app/playbooks:ro
    restart: always
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  worker:
    build: ./backend
    command: python -m app.worker
    # Worker process: runs scheduled tasks with advisory locks.
    # Same codebase as fastapi, different entrypoint. No HTTP port.
    environment: *backend-env
    volumes:
      - ./playbooks:/app/playbooks:ro
    restart: always
    depends_on:
      - fastapi

  librechat:
    image: ghcr.io/danny-avila/librechat:latest
    ports:
      - "3080:3080"
    environment:
      - MONGO_URI=mongodb://mongodb:27017/librechat
      - ENDPOINTS=anthropic,openai
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - ./librechat.yaml:/app/librechat.yaml:ro
    depends_on:
      - mongodb
    restart: always

  mongodb:
    image: mongo:7
    volumes:
      - mongodb_data:/data/db
    restart: always

volumes:
  mongodb_data:
```

## Vercel (hosted -- vercel.com)

| App | Framework | Purpose | Plan |
|-----|-----------|---------|------|
| **Refine (navigator + provider)** | Next.js | Admin panel. Connects to Supabase directly. Calls FastAPI for AI operations. | Free or Pro ($20/mo) |
| **Patient web pages** | Next.js | Journey status, bill verification, payment, consent, visit summary. SMS-linked. | Free tier (lightweight pages) |
| **NFC session views** | Next.js | iPad views triggered by NFC tap. Room-specific data. | Free tier (lightweight pages) |

### Patient Page Token Security

Patient-facing pages (`/j/[token]`, `/bill/[token]`, `/pay/[token]`, `/consent/[token]`, `/summary/[token]`, `/session/[token]`) authenticate via URL token. These pages display PHI and must be secured:

| Property | Specification |
|----------|--------------|
| **Token entropy** | 256-bit (32 bytes), generated via `gen_random_bytes(32)`, encoded as URL-safe base64 (43 characters). NOT a UUID (only 122 bits of entropy). |
| **Token storage** | `patients.auth_token` column, unique + indexed. |
| **Token expiry** | Tokens do NOT expire by default (the patient needs stable URLs across weeks/months of their journey). However, tokens are rotated on: password reset, explicit patient request, or navigator action. |
| **Rate limiting** | 30 requests per minute per IP per token. Exceeded → HTTP 429. Implemented via FastAPI middleware or Vercel edge middleware. |
| **Referrer policy** | All patient pages set `Referrer-Policy: no-referrer` to prevent token leakage in HTTP referrer headers. |
| **Cache control** | All patient pages set `Cache-Control: no-store, no-cache, must-revalidate` to prevent PHI caching. |
| **Token in URL risk** | Accepted tradeoff: tokens in URLs can leak via browser history, shared links, and server logs. Mitigation: (a) tokens are long and random (not guessable), (b) each token maps to one patient (no privilege escalation), (c) patient is told "do not share your DEO links." |
| **NFC session tokens** | `patients.wallet_pass_token` follows the same entropy/storage spec. NFC tap opens `/session/[wallet_pass_token]?room=[id]`. Same rate limits and cache headers apply. |

## Connection Map

```
Refine (Vercel)
  |-- CRUD --> Supabase PostgREST (direct, via supabase-js)
  |-- Auth --> Supabase GoTrue (direct, via supabase-js)
  |-- Realtime --> Supabase Realtime (direct, via supabase-js)
  |-- AI ops --> FastAPI /ai/* endpoints (via fetch)

LibreChat (VPS)
  |-- MCP --> FastAPI MCP servers (stdio, same container)
  |-- Auth --> LibreChat built-in auth (MongoDB)

FastAPI (VPS)
  |-- DB --> Supabase Postgres (asyncpg, deo_api role, direct connection)
  |-- Admin --> Supabase platform APIs (service_role, Storage + Auth only)
  |-- Memory --> mem0 (in-process, PGVector in Supabase Postgres)
  |-- AI --> Claude API, OpenAI API (HTTPS)
  |-- SMS --> Twilio REST API (HTTPS)
  |-- Payments --> Stripe REST API (HTTPS)
  |-- Bank --> Plaid REST API (HTTPS)
  |-- Browser --> Playwright (in-process, headless Chrome)

Patient web pages (Vercel)
  |-- Data --> Supabase PostgREST (via supabase-js, patient auth)
  |-- Storage --> Supabase Storage (via supabase-js)

Twilio --> FastAPI /webhooks/twilio (HTTPS callback)
Stripe --> FastAPI /webhooks/stripe (HTTPS callback)
Plaid  --> FastAPI /webhooks/plaid (HTTPS callback)
```

---

# STEP 9: Security and HIPAA

## RLS as the Permission System

Supabase Row-Level Security is the SINGLE permission system for all user-facing data access. This was the key architectural decision in v5.

**Why RLS over application-level checks:**
1. **Defense in depth.** Even if Refine code has a bug, the database will not return unauthorized rows.
2. **Single source of truth.** Permissions are defined once in SQL policies, not scattered across application code.
3. **Multi-practice isolation.** Practice A can NEVER see Practice B's data. RLS enforces this at the row level.
4. **Audit-friendly.** Policies are version-controlled SQL. Auditors can review the exact permission logic.

**RLS principle:** Every practice-scoped table has a direct `practice_id` column. RLS policies check `practice_members.practice_id = [table].practice_id` -- no join chains needed. Every RLS policy verifies that `auth.uid()` belongs to the practice AND has the correct role via the `practice_members` table.

## FastAPI Database Access

FastAPI uses a dedicated `deo_api` PostgreSQL role (not `service_role`) for all data queries. This follows least-privilege:

| Connection | Role | Used For | Bypasses RLS? |
|-----------|------|----------|:-------------:|
| `deo_api` (asyncpg) | Dedicated Postgres role | All data reads/writes (patients, journeys, gates, agent_actions, etc.) | NO — but `private.*` tables have no RLS |
| `service_role` (supabase-py) | Supabase admin key | Storage uploads, Auth user management, Realtime admin | YES — used minimally |

**Rules:**
1. `deo_api` has SELECT + INSERT + UPDATE on all tables. No DELETE (soft-delete only).
2. `deo_api` cannot access `auth.*` schema — use `service_role` for auth admin.
3. `service_role` is NEVER used for data queries — only for Supabase platform APIs.
4. `DEO_API_PASSWORD` is a strong random password stored in VPS environment variables only.
5. `deo_api` role is created during initial setup (STEP 10, DevOps task).

**Rule:** service_role is NEVER exposed to client code. It lives only in FastAPI's environment variables on the VPS. The Supabase anon key (used by Refine and patient web pages) respects RLS.

### Private Schema Access Control

The `anon` and `authenticated` roles (used by PostgREST and client-side Supabase SDK) have zero grants on the `private` schema. Even if a client constructs a query targeting `private.*`, it will receive a permission denied error. This is defense-in-depth: private tables are invisible to the API layer. Only the `deo_api` server role (used by FastAPI) has SELECT/INSERT/UPDATE on `private.*` tables. No RLS policies are needed on private tables because access control is enforced at the PostgreSQL role level.

### LibreChat Practice Isolation

LibreChat runs as a shared Docker container serving multiple practices (starting with 2 clinics on Day 1). Practice isolation is enforced at the MCP layer:

```
Navigator logs into Refine (Practice A)
    |
    v
Refine embeds LibreChat iframe with JWT in URL params
    |
    v
LibreChat session stores practice_id + user_id from JWT
    |
    v
Every MCP tool call includes practice_id + user_id
    |
    v
MCP server filters all queries by practice_id
    |
    v
Navigator A can NEVER see Practice B's data
```

**Implementation:**
1. Refine iframe URL includes the Supabase JWT: `https://chat.deo.health?token={jwt}`
2. LibreChat custom middleware extracts and verifies the JWT on session start
3. LibreChat stores `practice_id` and `user_id` in the session context
4. Every MCP tool call automatically injects `practice_id` and `caller_user_id` from session
5. If a navigator switches practices (multi-practice user), they must re-authenticate

**Why not separate LibreChat instances per practice:**
- At 2 clinics, separate instances waste resources
- MCP-layer isolation is sufficient — queries are filtered, not instances
- Scales to N clinics without N Docker containers

## Authentication Matrix

| Route Type | Auth Method | RLS? |
|-----------|------------|:----:|
| Refine (navigator) | Supabase Auth (email + password) | YES -- navigator role policies |
| Refine (provider) | Supabase Auth (email + password) | YES -- provider role policies (read-only) |
| Patient web pages | Supabase Auth (phone OTP or magic link) | YES -- patient policies (own data only) |
| NFC session views | Patient wallet_pass_token verified against Supabase | YES (via patient auth) |
| LibreChat (navigator) | LibreChat built-in auth (separate from Supabase) | NO -- MCP servers use deo_api role |
| FastAPI webhooks (Twilio) | Twilio signature verification | NO -- uses deo_api role |
| FastAPI webhooks (Stripe) | Stripe signature verification | NO -- uses deo_api role |
| FastAPI webhooks (Plaid) | Plaid verification token | NO -- uses deo_api role |
| FastAPI AI endpoints | Internal (same VPS, or Refine with JWT auth) | NO -- uses deo_api role |

## BAA Chain

| Vendor | Touches PHI? | BAA Available? | Plan Required | Status |
|--------|:-----------:|:--------------:|---------------|--------|
| **Supabase** | YES | YES | HIPAA tier ($949/mo) -- deferred to post-MVP | Start without BAA. Upgrade when revenue justifies. |
| **Anthropic (Claude)** | YES | YES | Standard API | Verify before Day 1 |
| **Twilio** | YES (SMS content) | YES | Standard | Sign on setup |
| **Stripe Connect** | PARTIAL (payment amounts) | PCI DSS Level 1 + HIPAA BAA | Standard | Sign on setup |
| **Plaid** | PARTIAL (bank tokens) | SOC 2 Type 2 | Standard | Verify |
| **OpenAI (GPT, if used)** | YES (if processing PHI) | YES (Enterprise API) | Enterprise API or BAA request | Verify if using GPT for PHI tasks |
| **VPS Provider** | YES (FastAPI processes PHI in memory) | Depends on provider | HIPAA-eligible tier | Railway or Render HIPAA tier |
| **Vercel** | NO (Refine and patient pages fetch from Supabase; no PHI stored at edge) | SOC 2 Type 2 | Free/Pro | OK -- no PHI at edge |

**Rule:** PHI lives in Supabase Postgres (public + private schemas) and Supabase Storage. Payment credentials live in Stripe. Plaid tokens are encrypted with pgp_sym_encrypt in private.plaid_connections. mem0 embeddings live in private.mem0_memories (PGVector). All access to private schema tables is logged in private.access_logs. LibreChat and Refine display PHI but do not store it independently. Claude and any model processing PHI must have a BAA. Audio deleted after transcription.

## PHI Boundary for MVP

### What PHI DEO Handles at MVP

| PHI Category | Examples | Where Stored | Encryption |
|-------------|---------|-------------|-----------|
| **Patient demographics** | Name, DOB, phone, email | Supabase Postgres (public.patients) | TDE (Supabase at-rest) |
| **Insurance information** | Member ID, group #, plan details, deductible | Supabase Postgres (public.insurance_plans) | TDE |
| **Clinical data** | Diagnosis, CPT codes, medical history, clinical notes | Supabase Postgres (public.clinical_thread, medical_records) | TDE |
| **Financial data** | OOP amounts, payment history, bank tokens | Supabase Postgres + Stripe + Plaid | TDE + pgp_sym_encrypt (Plaid tokens) |
| **Communications** | SMS content, clinical Q&A | Supabase Postgres (public.messages) + Twilio | TDE + Twilio BAA |
| **Documents** | Insurance cards, bills, medical records (images/PDFs) | Supabase Storage | At-rest encryption |
| **AI memory** | Patient preferences, clinical context | Supabase Postgres (private.mem0_memories) | TDE |

### Minimum BAAs Before First Patient

These BAAs MUST be signed before any real patient data enters the system:

| Vendor | BAA Status | Blocks Launch? | Action |
|--------|-----------|:--------------:|--------|
| **Anthropic (Claude)** | Available on API plan | YES | Sign before Day 1 |
| **Twilio** | Available on all plans | YES | Sign during setup |
| **VPS Provider** | Depends on provider | YES | Choose HIPAA-eligible provider (Railway HIPAA, Render HIPAA, Hetzner with BAA) |

### Deferred BAAs (acceptable risk at MVP)

| Vendor | BAA Status | Why Deferred | Upgrade Trigger |
|--------|-----------|-------------|----------------|
| **Supabase** | $949/mo HIPAA tier | Cost vs 5-patient risk | Revenue > $1,000/mo (~20 patients) |
| **OpenAI** | Enterprise API | Only used if GPT handles PHI | Before any GPT PHI processing |

### Risk Acceptance Statement

At MVP (5 patients, single practice, controlled environment):
- Supabase Pro ($25/mo) without HIPAA BAA is an accepted risk
- All code is written AS IF HIPAA-compliant (RLS, audit logging, encryption, no PHI in logs)
- If a patient requests full HIPAA compliance before DEO has a Supabase BAA, that patient is deferred until the BAA is in place
- The `private` schema + `deo_api` role + pgp_sym_encrypt on Plaid tokens provide defense-in-depth regardless of BAA status

## Rate Limiting

| Route | Limit | Key |
|-------|-------|-----|
| `/webhooks/twilio` (patient SMS) | 30/hr | per phone number |
| Supabase PostgREST (Refine) | 200/hr | per session (Supabase built-in) |
| FastAPI AI endpoints | 100/hr | per user |
| Supabase Auth login | 5/hr | per IP (Supabase built-in) |

## Data Retention

| Data | Storage | Retention |
|------|---------|-----------|
| Visit audio | Supabase Storage (temp) | Deleted immediately after Claude extraction |
| Raw transcript | Supabase Postgres | 90 days then nullified |
| Agent conversations (SMS) | Supabase Postgres + Twilio | Supabase: 1 year. Twilio: delete after 30 days via API |
| Medical records | Supabase Storage + Postgres | Patient lifetime |
| Financial records | Supabase Postgres | Per financial retention requirements |
| mem0 memories | Supabase Postgres (PGVector) | Patient lifetime (with memory decay managed by mem0) |
| LangGraph checkpoints | Supabase Postgres | Journey lifetime + 90 days after completion |

---

# STEP 10: DevOps Role

The DevOps engineer (experienced, available) is responsible for setting up and maintaining the infrastructure. Here is the complete scope.

## Initial Setup (Week 1)

| Task | Details | Time |
|------|---------|------|
| Supabase project creation | Create project, enable PGVector extension, configure auth settings (email + phone providers), set up storage buckets with policies | 2-3 hrs |
| Run schema DDL | Execute full DDL from STEP 3 including all RLS policies. Verify RLS enforcement with test users. | 2-3 hrs |
| Enable Realtime | Turn on Realtime replication for key tables: approval_queue, tasks, agent_actions, patient_journeys, gate_states, timeline_events | 30 min |
| VPS provisioning | Railway or Render. Docker-capable. HIPAA-eligible tier when ready. 2 vCPU, 4GB RAM minimum. | 1-2 hrs |
| Docker Compose setup | Configure docker-compose.yml for FastAPI + Worker + LibreChat + MongoDB. Set up environment variables. TLS termination. Worker uses same backend image with different entrypoint. | 3-4 hrs |
| Vercel deployments | Deploy Refine app (navigator + provider). Deploy patient web pages. Configure environment variables (Supabase URL, anon key, FastAPI URL). | 1-2 hrs |
| DNS + TLS | Configure domains: app.deo.health (Refine), chat.deo.health (LibreChat), api.deo.health (FastAPI), deo.health (patient pages). TLS certificates via Let's Encrypt or platform-provided. | 1-2 hrs |
| Twilio setup | Phone number, HIPAA BAA, webhook URLs pointing to FastAPI /webhooks/twilio. | 1 hr |
| Stripe Connect | Platform account, connected account for Potter, webhook URL. | 1 hr |
| Plaid setup | API credentials, webhook URL, sandbox testing. | 1 hr |

## Ongoing Maintenance

| Task | Frequency | Details |
|------|-----------|---------|
| VPS monitoring | Continuous | Uptime, CPU, memory, disk. Alerts via Railway/Render dashboard or Uptime Robot. |
| Supabase monitoring | Weekly | Database size, connection count, Realtime channel count, storage usage. |
| Docker updates | Monthly | Update FastAPI and LibreChat images. Test in staging branch (Supabase branching). |
| Log review | Weekly | FastAPI application logs, webhook failures, AI agent errors. |
| Backup verification | Monthly | Verify Supabase point-in-time recovery is working. Test restore to branched database. |
| Cost monitoring | Monthly | Supabase usage, VPS costs, AI API spending (alert at $150/mo for Claude). |
| Security patches | As needed | OS patches on VPS, dependency updates in FastAPI (pip audit), Refine (npm audit). |
| RLS policy audit | Monthly | Review RLS policies for correctness. Test with each role. Verify practice isolation. |

## CI/CD Pipeline

```
GitHub Repository
       |
       +-- /backend (FastAPI)
       |     +-- Push to main --> GitHub Actions
       |           +-- Run tests (pytest)
       |           +-- Build Docker image
       |           +-- Push to container registry
       |           +-- Deploy to VPS (Railway/Render auto-deploy)
       |
       +-- /navigator (Refine)
       |     +-- Push to main --> Vercel auto-deploy
       |
       +-- /patient-pages (Next.js)
       |     +-- Push to main --> Vercel auto-deploy
       |
       +-- /playbooks (.md files)
       |     +-- Push to main --> Mounted volume on VPS updates
       |           (or: FastAPI reads from git at runtime)
       |
       +-- /supabase/migrations (SQL)
             +-- Push to main --> Apply via supabase db push
                   (or: manual review then apply)
```

---

# STEP 10B: Team Model and Work Tiers

## Team Roster

| Person | Role | Expertise | Location | Timezone |
|--------|------|-----------|----------|----------|
| **Karim** | Founder (non-technical) | Product decisions, domain knowledge, payer rules, patient workflows | California → Egypt for sprint | PT / Cairo |
| **Senior Architect** | Architecture lead (20 years experience) | System design, schema, security, LangGraph, payment flows, code review | Egypt | Cairo (EET) |
| **Oncologist** | Clinical domain expert | Breast reconstruction, clinical data model, safety rails, triage thresholds | Egypt | Cairo (EET) |
| **Junior AI Engineer** | Primary coder | FastAPI, LangGraph, Python, Claude Code, MCP servers, agent development | Egypt | Cairo (EET) |
| **DevOps Engineer** | Infrastructure (experienced) | Docker, CI/CD, GitHub Actions, VPS, monitoring, CODEOWNERS | Available | Flexible |

**Critical:** Karim is the founder and product owner. He is NOT the architect. The Senior Architect is a separate 20-year experienced professional who designs the hard parts, writes code templates, and reviews at gates.

## Three-Tier Work Model

### TIER 1: Architect Designs + Reviews (Bottleneck -- protect this person's time)

These tasks require architectural judgment. The architect either designs them from scratch or must review before merge.

| Category | Specific Items |
|----------|---------------|
| **Schema + RLS** | All DDL in `/supabase/migrations/`. All RLS policies. `practice_members` design. |
| **LangGraph** | Graph topology, interrupt points, checkpoint adapter, confidence scoring. |
| **Auth flow** | Supabase GoTrue → JWT → RLS → practice_members. How tokens flow. |
| **Webhook architecture** | Stripe/Twilio/Plaid → FastAPI → Supabase write pattern. Signature verification. |
| **mem0 config** | PGVector scoping, patient_id isolation, stale memory strategy. |
| **Payment flow** | Stripe Connect onboarding, ACH collection, provider payout, fee calculation. |
| **MCP server API** | Tool signatures for all 7 servers. First server is the template. |
| **Security** | deo_api role + service_role usage rules, PHI handling, rate limiting, audit logging. |

**How the architect works:** Reviews at 3 gates (Day 2, Day 5, Day 9). Writes ONE template for each pattern on Day 0/1 (1 FastAPI endpoint, 1 MCP server, 1 Refine resource, 1 LangGraph node, 1 RLS policy). Everyone else copies the template.

### TIER 2: Pattern-Following, DevOps Approves (No architect needed)

These tasks follow established patterns. The template exists. CI must pass. DevOps approves the PR.

| Category | Specific Items |
|----------|---------------|
| **Refine views** | Additional pages copying the architect's template (patient detail, task queue, AI feed). |
| **Patient web pages** | Next.js pages on Vercel (journey status, bill, payment, consent, visit summary). |
| **Additional MCP servers** | Servers 2-7, all copying the template from server 1. |
| **Additional FastAPI endpoints** | New AI endpoints following the established pattern. |
| **NFC session views** | iPad views triggered by NFC tap. |
| **CI/CD setup** | GitHub Actions, CODEOWNERS, branch protection. DevOps owns this fully. |
| **Docker Compose** | VPS configuration for FastAPI + LibreChat + MongoDB. |
| **Vercel deployments** | Refine, patient pages, NFC views. |

### TIER 3: Domain Logic, No Code Review Needed (Auto-merge if CI passes)

These tasks are content, not code. They don't affect system behavior directly.

| Category | Owner | Items |
|----------|-------|-------|
| **Payer playbooks** | Karim | BCBS eligibility, auth, appeal. UHC eligibility, auth, appeal. |
| **Clinical playbooks** | Oncologist | Surgical options, recovery guide, post-op triage, pre-op checklist, safety rails, drain management. |
| **CLAUDE.md files** | Karim + Engineer | Root and per-component configuration for Claude Code. |
| **Contract docs** | Engineer + Karim | `/docs/contracts/*.md` defining interfaces between components. |
| **Seed data** | Karim | Test patients, test insurance plans, test practices. |

## CODEOWNERS

```
# TIER 1 — Architect must approve
/supabase/migrations/                    @architect
/packages/backend/app/workflows/         @architect
/packages/backend/app/agents/            @architect
/packages/backend/app/webhooks/          @architect

# TIER 2 — DevOps approves (pattern-following)
/packages/frontend/                      @devops
/packages/patient-pages/                 @devops
/packages/backend/app/api/               @devops

# TIER 3 — Auto-merge if CI passes
/playbooks/                              # no CODEOWNERS, CI only
/docs/                                   # no CODEOWNERS, CI only
/seed/                                   # no CODEOWNERS, CI only
```

## Architect Review Gates

| Gate | Day | What's Reviewed | Time Budget | What Architect Produces |
|------|:---:|----------------|:-----------:|------------------------|
| **Gate 1: Schema** | Day 2 | DDL, RLS policies, practice_members, PGVector, checkpoint tables | 2-3 hrs | Approved schema. Templates: 1 RLS policy pattern, 1 FastAPI endpoint, 1 Refine resource. |
| **Gate 2: Workflows** | Day 5 | LangGraph graph, interrupt/resume, mem0 scoping, MCP server template, auth flow | 2-3 hrs | Approved workflow design. Templates: 1 MCP server, 1 LangGraph node. |
| **Gate 3: Externals** | Day 9 | Stripe payment flow, Voice AI credential handling, deployment security, HIPAA checklist | 2-3 hrs | Approved payment/deployment. Sign-off for Austin launch readiness. |

**Between gates:** Team ships. Architect is not a pair programmer. Engineer does not wait for architect on TIER 2 or TIER 3 work.

---

# STEP 11: Migration Path (Supabase to Neon + Alternative Stack)

If Supabase HIPAA pricing ($949/mo) becomes untenable, or if Supabase changes terms/pricing, DEO can migrate to a Neon-based stack. This section documents the escape hatch.

## Migration Target: Neon + Directus

| Current (Supabase) | Migration Target | Migration Effort |
|--------------------|-----------------|------------------|
| Supabase Postgres | Neon PostgreSQL ($40/mo HIPAA) | pg_dump/pg_restore. Schema, data, PGVector all transfer. ~2 hrs. |
| Supabase PostgREST | Directus (MIT, auto-API from schema) or hand-written FastAPI endpoints | Directus: deploy Docker, point at Neon, auto-generates API. ~4 hrs. FastAPI: write CRUD routes. ~3-5 days. |
| Supabase Auth (GoTrue) | Clerk ($25/mo) or custom auth in FastAPI | Clerk: migrate users, update Refine auth provider. ~1-2 days. Custom: write bcrypt + JWT auth. ~2-3 days. |
| Supabase Storage | Cloudflare R2 ($5/mo) or AWS S3 | Migrate files via rclone. Update file path references. ~4 hrs. |
| Supabase Realtime | Ably ($25/mo) or FastAPI WebSocket | Ably: add SDK to Refine. ~1 day. WebSocket: write custom /ws/ endpoint. ~1-2 days. |
| Supabase RLS | Application-level checks in Directus/FastAPI | Neon also supports RLS, so policies transfer directly. If using Directus, it has its own RBAC. ~1-2 days to verify. |

## Total Migration Estimate
- **Minimal path (Neon + RLS + Directus + R2):** ~1.5-2 weeks
- **FastAPI-heavy path (Neon + RLS + FastAPI CRUD + R2):** ~2-3 weeks

## Migration Triggers
- Supabase HIPAA pricing exceeds 10% of monthly revenue
- Supabase has reliability issues (downtime exceeds SLA)
- Supabase discontinues features DEO depends on
- DEO reaches scale where self-hosted PostgreSQL is more cost-effective

## What Does NOT Change During Migration
- Refine (just swap data provider from Supabase to REST/Directus)
- LibreChat (connects to MCP servers in FastAPI, not to Supabase directly)
- LangGraph (swap checkpointer connection string from Supabase to Neon)
- mem0 (swap PGVector connection string from Supabase to Neon)
- MCP servers (swap database connection string)
- FastAPI AI endpoints (already use asyncpg directly, not Supabase SDK)
- Playbooks (git repo, no database dependency)
- All external services (Twilio, Stripe, Plaid, Claude, Playwright)

**Key portability decision:** FastAPI uses asyncpg/psycopg2 directly, NEVER the Supabase client SDK. This means the migration is a connection string change, not a code rewrite.

---

# STEP 12: Limitations and Honest Assessment

### 1. Voice AI IVR Navigation -- HIGHEST TECHNICAL RISK (unchanged)
**Reality:** Insurance company IVR trees are complex, change without notice, and sometimes require DTMF tones + voice responses in combination. Hold times can exceed 30 minutes.
**Mitigation:** Start with two simplest IVR trees (BCBS, UHC). Playbook .md files make IVR paths easy to update. Navigator fallback for any call the AI cannot complete.

### 2. Browser Agent Portal Blocking -- HIGH RISK (unchanged)
**Reality:** Payer portals have CAPTCHAs, 2FA, rate limits, and anti-bot detection.
**Mitigation:** Use navigator's credentials. Handle 2FA via SMS forwarding. If blocked, navigator does portal check manually.

### 3. Ambient Capture Quality -- HIGH RISK (unchanged)
**Reality:** 45-minute consultation, noisy clinic, medical terminology, multiple speakers.
**Mitigation:** NFC Sessions provide structured data from each room even if ambient capture fails.

### 4. Clinical AI Liability -- HIGH RISK (unchanged)
**Reality:** AI provides clinical guidance using assembled medical records. Wrong guidance creates clinical risk.
**Mitigation:** All clinical responses include "this is not medical advice." Emergency symptoms always escalate. Conservative thresholds. Oncologist defines triage boundaries in playbook .md files.

### 5. Supabase HIPAA Cost -- MEDIUM RISK (NEW in v5)
**Reality:** Supabase HIPAA is $949/mo. At MVP revenue (~$236/mo from 5 patients), this is unsustainable. Starting without HIPAA BAA at MVP is a calculated risk.
**Mitigation:** MVP is 5 controlled patients at one practice. Upgrade to HIPAA when revenue reaches ~$1,000/mo (~20 patients). Migration to Neon ($40/mo HIPAA) is the escape hatch if Supabase HIPAA remains too expensive.

### 6. Supabase Vendor Dependency -- MEDIUM RISK (NEW in v5)
**Reality:** v5 consolidates onto Supabase for DB + API + Auth + Storage + Realtime. More eggs in one basket than v4 (which only depended on Neon for DB).
**Mitigation:** FastAPI uses asyncpg directly, not supabase-py. Schema is standard PostgreSQL + PGVector. Full migration path to Neon documented (STEP 11). Supabase is open-source -- worst case, self-host the Supabase stack.

### 7. RLS Policy Complexity -- MEDIUM RISK (NEW in v5)
**Reality:** Every table has RLS policies that reference practice_members. As the schema grows, policy maintenance becomes non-trivial. A wrong policy could either block legitimate access or leak data.
**Mitigation:** Monthly RLS audit by DevOps. Test suite that verifies each role can only access appropriate data. Start with simple policies (practice-scoped) and add granularity only when needed.

### 8. LibreChat + MCP Integration -- MEDIUM RISK (unchanged from v4)
**Reality:** LibreChat's MCP support is relatively new. Connecting 7 custom MCP servers with multi-user isolation is non-trivial.
**Mitigation:** Start with 2 MCP servers (deo-patient, deo-payer) and add incrementally. MCP servers are simple Python wrappers around database queries.

### 9. LangGraph State Management -- MEDIUM RISK (unchanged from v4)
**Reality:** Long-running workflows (weeks/months) with interrupt/resume across many patients.
**Mitigation:** At 5-10 patients, trivially small. Monitor checkpoint table growth. Prune after journey completion + 90 days.

### 10. No Custom Patient Portal -- LOW RISK (unchanged from v4)
**Reality:** Patients interact entirely via SMS + web pages. No persistent dashboard.
**Mitigation:** Hims proved $74M/quarter text-only. Add dashboard later if patients request it.

---

# STEP 13: Cost Summary

## Without HIPAA (MVP -- 5-10 patients/month)

| Component | Monthly Cost | Notes |
|-----------|:-----------:|-------|
| Supabase Pro | $25 | Database + PostgREST + Auth + Storage + Realtime |
| VPS (Docker: FastAPI + LibreChat) | $20-40 | Railway or Render |
| Claude API + multi-model | ~$100 | Budget cap: $200. Alert at $150. |
| Voice AI platform + Twilio calling | ~$150 | Calls + platform fee |
| Twilio SMS | ~$50 | ~600 messages/mo |
| Browser agent infrastructure | ~$30 | Headless browser on VPS |
| Plaid | ~$25 | Bank linking + monthly per connection |
| Stripe Connect | ~$4 | ~$0.80 ACH x 5 transactions |
| Vercel (Refine + patient pages) | $0-20 | Free tier may suffice |
| mem0 | $0 | Self-hosted OSS |
| LangGraph | $0 | MIT OSS |
| Refine | $0 | MIT OSS |
| LibreChat | $0 | MIT OSS |
| **Total Tech** | **~$404-444/mo** | |
| NFC Hardware (one-time, amortized) | ~$100 | $1,200 / 12 months |
| Navigator (1 x $8/hr x 160 hrs) | $1,280 | AI supervisor |
| **Total Operating** | **~$1,784-1,824/mo** | |
| **MVP Revenue (5 patients)** | **~$236/mo** | 5 x $47.20 net per encounter |

## With HIPAA (post-MVP, when revenue justifies)

| Component | Monthly Cost | Notes |
|-----------|:-----------:|-------|
| Supabase HIPAA | $949 | Replaces Pro ($25) |
| Everything else | Same | ~$379-419 |
| **Total Tech** | **~$1,328-1,368/mo** | |
| Navigator | $1,280 | |
| **Total Operating** | **~$2,608-2,648/mo** | |
| **Revenue needed to cover HIPAA** | **~56 patients/mo** | 56 x $47.20 = ~$2,643 |

## Neon HIPAA Alternative (escape hatch)

| Component | Monthly Cost | Notes |
|-----------|:-----------:|-------|
| Neon Scale (HIPAA) | $40 | Replace Supabase. Need Directus or FastAPI CRUD. |
| Directus (self-hosted) | $0 | MIT OSS, on same VPS |
| Cloudflare R2 | $5 | Replace Supabase Storage |
| Clerk (auth) | $25 | Replace Supabase Auth |
| Ably (realtime) | $25 | Replace Supabase Realtime |
| **Total replacement** | ~$95 | vs $949 for Supabase HIPAA |
| **Everything else** | Same | ~$379-419 |
| **Total Tech** | **~$474-514/mo** | |
| **Total Operating** | **~$1,754-1,794/mo** | |

## Cost Comparison: v4 vs v5

| Item | v4 Cost | v5 Cost (no HIPAA) | v5 Cost (HIPAA) | v5 Cost (Neon escape) |
|------|:-------:|:---------:|:-------:|:-------:|
| Database | $40 (Neon) | $25 (Supabase Pro) | $949 (Supabase HIPAA) | $40 (Neon HIPAA) |
| File storage | $5 (R2) | $0 (included) | $0 (included) | $5 (R2) |
| Auth | $0 (custom) | $0 (included) | $0 (included) | $25 (Clerk) |
| Realtime | $0 (custom WS) | $0 (included) | $0 (included) | $25 (Ably) |
| VPS | $20-40 | $20-40 | $20-40 | $20-40 |
| Everything else | ~$364 | ~$359 | ~$359 | ~$359 |
| **Total Tech** | **~$429-449** | **~$404-444** | **~$1,328-1,368** | **~$474-514** |

---

# STEP 14: Full System Diagram

```
+-------------------------------------------------------------------------+
|                          DEO SYSTEM BOUNDARY                             |
|                                                                          |
|  +------------------------------------------------------------------+   |
|  |                    SUPABASE (hosted platform)                     |   |
|  |          Database + API + Auth + Storage + Realtime               |   |
|  |                                                                    |   |
|  |  PostgreSQL                                                        |   |
|  |    patients <-> patient_journeys <-> encounters <-> sessions      |   |
|  |    medical_records <-> clinical_thread <-> timeline_events        |   |
|  |    insurance_plans <-> spending_records <-> payments              |   |
|  |    practices <-> rooms <-> room_prompts <-> practice_members      |   |
|  |    approval_queue <-> tasks <-> agent_actions <-> messages        |   |
|  |    payer_rules | referral_network | patient_history                     |   |
|  |  private schema:                                                     |   |
|  |    private.mem0_memories (PGVector) | private.langgraph_checkpoints   |   |
|  |    private.plaid_connections | private.access_logs                    |   |
|  |                                                                    |   |
|  |  PostgREST (auto-API) --- used by Refine + patient web pages     |   |
|  |  GoTrue (auth) ---------- used by Refine + patient web pages     |   |
|  |  Storage (files) --------- insurance cards, bills, records        |   |
|  |  Realtime (WebSocket) ---- pushes changes to Refine              |   |
|  |  RLS (permissions) ------- enforced on every query               |   |
|  +------------------------------------------------------------------+   |
|         |                    |                    |                       |
|    deo_api role        anon key             anon key                    |
|    (least privilege)   (respects RLS)       (respects RLS)             |
|         |                    |                    |                       |
|         v                    v                    v                       |
|  +----------------+   +------------+   +------------------+             |
|  | FASTAPI (VPS)  |   |  REFINE    |   | PATIENT WEB      |             |
|  | AI + Webhooks  |   | (Vercel)   |   | PAGES (Vercel)   |             |
|  |                |   |            |   |                  |             |
|  | LangGraph      |   | Navigator: |   | Journey status   |             |
|  | mem0           |   |  Approvals |   | Bill verify      |             |
|  | 7 MCP servers  |   |  Journeys  |   | Payment          |             |
|  | Voice AI       |   |  Tasks     |   | Consent          |             |
|  | Browser Agent  |   |  Patients  |   | Visit summary    |             |
|  | Patient Agent  |   |  AI Feed   |   | Plaid Link       |             |
|  | Webhooks       |   |            |   | NFC views        |             |
|  |                |   | Provider:  |   |                  |             |
|  |                |   |  Journeys  |   | All SMS-linked   |             |
|  |                |   |  Payouts   |   |                  |             |
|  +-------+--------+   +------+-----+   +--------+---------+             |
|          |                   |                   |                        |
|     +----+----+         +---+                    |                        |
|     |    |    |         |                        |                        |
|     v    v    v         v                        v                        |
|  +------+ +------+ +--------+            +------------+                  |
|  |VOICE | |BRWSR | |PATIENT |            |  TWILIO    |                  |
|  |AI    | |AGENT | |AI AGENT|            | (SMS/Voice)|                  |
|  |      | |      | |        |            +-----+------+                  |
|  |Calls:| |Logs: | |SMS Q&A:|                  |                        |
|  |BCBS  | |Avail | |Clinical|                  v                        |
|  |UHC   | |ity   | |+ Admin |            +----------+                   |
|  |Facil | |UHC   | |        |            | PATIENTS |                   |
|  +------+ +------+ +--------+            | (phone)  |                   |
|                                           +----------+                   |
|  +------------------+    +---------------------+                         |
|  | LIBRECHAT (VPS)  |    | STRIPE CONNECT      |                        |
|  | AI Chat Sidebar  |    | (Payment Links)     |                        |
|  | MCP -> FastAPI   |    | ACH $0.80/tx        |                        |
|  | Multi-model      |    | DEO 2% fee          |                        |
|  +------------------+    +---------------------+                         |
|                                                                          |
|  +-------------------+   +-------------------+                           |
|  | PLAID (Bank Data) |   | NFC TAP SYSTEM    |                          |
|  | Read-only txn     |   | iPad + NFC reader |                          |
|  | Healthcare detect |   | per room at Potter|                          |
|  +-------------------+   +-------------------+                           |
|                                                                          |
|  +-------------------------------------------+                          |
|  | PLAYBOOKS (.md in git)                     |                          |
|  | voice/bcbs_eligibility.md                  |                          |
|  | clinical/post_op_triage.md                 |                          |
|  | patient/onboarding.md                      |                          |
|  | payer_rules/bcbs_texas.md                  |                          |
|  +-------------------------------------------+                          |
|                                                                          |
|  +-------------------------------------------+                          |
|  | EGYPT OPS TEAM                             |                          |
|  | Medical records retrieval                  |                          |
|  | Call hospitals -> fax -> upload to          |                          |
|  | Supabase Storage -> Claude processes ->     |                          |
|  | structured data in Supabase Postgres       |                          |
|  +-------------------------------------------+                          |
+--------------------------------------------------------------------------+
```

---

# STEP 15: Integration Map

| # | System A | System B | Method | Data | Risk |
|---|----------|----------|--------|------|:----:|
| 1 | **Twilio** | **FastAPI** | Webhook POST /webhooks/twilio | Inbound SMS/MMS from patients | L |
| 2 | **FastAPI** | **Claude API** | anthropic Python SDK | All AI tasks: LangGraph, patient agent, clinical, ambient, OCR, bills | L |
| 3 | **FastAPI** | **Supabase Postgres** | asyncpg (deo_api role) | All AI-related reads/writes. Least-privilege, no RLS bypass on public tables. | L |
| 4 | **FastAPI** | **mem0** | mem0 Python SDK (in-process) | Read/write patient memory. PGVector in Supabase. | L |
| 5 | **LangGraph** | **Supabase Postgres** | langgraph-checkpoint-postgres | Workflow state persistence (checkpoints) | L |
| 6 | **Refine** | **Supabase** | @refinedev/supabase (PostgREST + Auth + Realtime) | All CRUD, auth, real-time for navigator/provider | L |
| 7 | **LibreChat** | **MCP Servers** | MCP protocol (stdio) | Navigator AI: patient data, payer rules, clinical, approvals, tasks, billing | M |
| 8 | **FastAPI** | **Supabase Storage** | boto3 (S3-compatible) or supabase storage API | Files: insurance cards, bills, medical records, audio (temp) | L |
| 9 | **FastAPI** | **Stripe Connect** | stripe Python SDK | Payments: create payment links, process webhooks, settle with provider | M |
| 10 | **Plaid** | **FastAPI** | Plaid Link + /webhooks/plaid | Bank linking, transaction sync | L |
| 11 | **Voice AI** | **Twilio** | SIP trunk | Outbound calls to insurers, facilities, providers | H |
| 12 | **Browser Agent** | **Playwright** | Python Playwright (headless) | Portal navigation: Availity, UHC, payer sites | H |
| 13 | **NFC Reader** | **iPad Safari** | Web NFC / URL handler | Patient tap -> Session view (Next.js on Vercel) | M |
| 14 | **Wallet APIs** | **FastAPI** | Apple PassKit + Google Wallet API | Wallet pass issuance during onboarding | L |
| 15 | **Patient Web Pages** | **Supabase** | @supabase/supabase-js (PostgREST + Auth) | Journey status, bill results, payment confirmation, visit summaries | L |
| 16 | **Refine** | **FastAPI** | fetch() to /ai/* endpoints | LangGraph resume (approval actions), AI-specific operations | L |

**Total integrations: 16.** Same count as v4. Key change: Refine now connects to Supabase directly (integration #6) instead of through FastAPI, and patient web pages connect to Supabase directly (integration #15) instead of through FastAPI.

---

*End of document. MASTER_ARCHITECTURE_V5.md supersedes MASTER_ARCHITECTURE_V4.md effective February 23, 2026.*
