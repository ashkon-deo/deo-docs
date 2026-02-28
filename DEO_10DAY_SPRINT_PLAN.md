# DEO Care Platform -- 10-Day Development Sprint Plan

**Version:** 2.0
**Date:** February 23, 2026
**Author:** Karim (Founder) with Claude Code
**Audience:** Senior Architect, DevOps Engineer, Junior AI Engineer, Oncologist

This document is 100% standalone. You do not need to read any other DEO document to understand what to build, why, and how.

---

## Table of Contents

- Section 0: Product Context
- Section 0B: Claude Code Development Infrastructure
- Section 0C: DEO Coding 101 — Your Personal Workflow
- Section 1: Tech Stack
- Section 2: Team Model
- Section 3: Three-Tier Work Model
- Section 4: Automated Pipeline
- Section 5: Points of Failure Map
- Section 6: Atomic Component Breakdown (includes Group 0: Claude Code Infrastructure)
- Section 7: Development Sequencing (Day-by-Day, starts with Day 0)
- Section 8: Integration Test Plan
- Section 9: What Can Go Wrong

---

## Section 0: Product Context

### What DEO Is

DEO is an AI-powered patient representation platform for breast reconstruction patients. It is an AI-first company: the AI agents are the product. A single human navigator (based in Egypt) supervises the AI, approves high-stakes actions, and fills gaps the AI cannot yet handle. The goal is for AI to handle 95%+ of all work, with the human handling the remaining edge cases.

**MVP target:** DIEP flap breast reconstruction at Potter Plastic Surgery, Austin TX. Two payers: BCBS Texas and UnitedHealthcare (UHC). 5-10 patients per month.

### What DEO Does

DEO manages the full patient journey from first contact through final bill payment:

1. **Insurance verification** -- AI calls the insurer (voice) or checks the payer portal (browser automation) to verify coverage, deductibles, coinsurance, and whether prior authorization is required.

2. **Prior authorization** -- AI drafts the auth package (letter of medical necessity, diagnosis codes, CPT codes). The navigator reviews and approves. AI submits via payer portal and tracks status with follow-up calls every 3 business days.

3. **Scheduling** -- AI calls the surgical facility (Red Bud Surgery Center) to schedule the OR once authorization is approved.

4. **Patient responsibility calculation** -- AI calculates the patient's estimated out-of-pocket cost based on their plan data, deductible status, and coinsurance rate. Sends the estimate to the patient via SMS.

5. **Bill verification and payment collection** -- AI verifies bills against CPT codes and plan data, flags errors (overcharges, duplicates, unbundling). When verified, AI creates a Stripe Payment Link and sends it to the patient via SMS. Patient pays via ACH. DEO collects, takes a 2% fee, and settles with the provider via Stripe Connect.

6. **Patient communication** -- AI answers patient questions via SMS, both administrative ("what's my deductible?") and clinical ("is this swelling normal?"). Clinical answers include safety rails and conservative escalation thresholds.

7. **In-clinic NFC presence** -- Each room at the practice has an iPad with an NFC reader. Patient taps their Apple/Google Wallet pass, and the iPad loads a room-specific view of their data (vitals form, medical history, insurance status, AI summary). Data flows forward across rooms within a single visit.

8. **Navigator supervision** -- The navigator sees an approval queue of all actions the AI wants to take but needs human sign-off on (prior auth submissions, appeal letters, clinical escalations, payment disputes). One-click approve/reject/edit.

9. **Provider visibility** -- Dr. Potter's staff sees a read-only board of all patient pipelines: which gate each patient is at, what is pending, what is complete. Updated in real-time.

### Key Entity Model

```
PATIENT JOURNEY (weeks/months -- the full pipeline)
  |
  +-- Administrative Thread (5 Gates)
  |     Gate 1: Eligibility
  |     Gate 2: Authorization
  |     Gate 3: Scheduling
  |     Gate 4: Patient Responsibility
  |     Gate 5: Settlement
  |
  +-- Clinical Thread (parallel to admin gates)
  |     Medical records assembled
  |     Treatment options discussed (DIEP vs implant vs fat transfer)
  |     Recovery expectations, pre-op education
  |     Post-op triage, ongoing clinical Q&A
  |
  +-- Encounters (single visits to the practice)
        |
        +-- Encounter 1: Initial Consult
        |     Session: Intake (vitals, allergies, meds) -- NFC tap
        |     Session: Nurse assessment -- NFC tap
        |     Session: Dr. Potter (exam + options) -- NFC tap
        |
        +-- Encounter 2: Pre-op Visit
        +-- Encounter 3: Surgery Day
        +-- Encounter 4-N: Post-op Follow-ups
```

- A **Patient Journey** spans weeks or months. It has 5 administrative gates and a parallel clinical thread. The clinical thread is consultative (AI answers questions, sends proactive messages) — it never gates the admin pipeline.
- An **Encounter** is a single visit to the practice. One day.
- A **Session** is one room stop within an Encounter. Minutes. Created when the patient taps NFC.

### Revenue Model

DEO is a payment facilitator via Stripe Connect. When the patient's bill is verified and ready:

1. AI creates a Stripe Payment Link for the verified amount
2. Patient receives the link via SMS
3. Patient pays via ACH (bank transfer, $0.80/transaction)
4. DEO collects the full amount, takes a 2% fee, and settles with the provider

**Per encounter:** Patient OOP ~$2,400. DEO fee ~$48. Stripe ACH cost ~$0.80. DEO net ~$47.20.

At MVP scale (5 patients/month), revenue is ~$236/month. This does not cover infrastructure (~$330-480/month), but revenue scales linearly. Break-even at ~40 patients/month.

### Confidence-Gated Autonomy

Every AI action has a confidence level:

| Confidence | Behavior | Examples |
|-----------|----------|----------|
| **HIGH** (auto-execute) | AI acts immediately. Logged but not queued for review. | Answer "what's my deductible?" from plan data. Send visit summary. Update spending ledger from Plaid. |
| **MEDIUM** (execute + flag) | AI acts and flags for navigator review within 24 hours. | Bill verification result sent to patient. Clinical Q&A answer. |
| **LOW** (queue for approval) | AI drafts but does NOT execute. Navigator must approve in Refine. | Prior auth submission. Appeal letter. Clinical escalation. Payment dispute. |

Some actions are ALWAYS LOW regardless of model confidence: `SUBMIT_AUTH`, `SEND_APPEAL`, `CLINICAL_ESCALATION`, `INITIATE_PAYMENT`.

---

## Section 0B: Claude Code Development Infrastructure

The sprint plan says "Junior + Claude Code" 40+ times but never defines how Claude Code actually works in practice. Every session starts blind — no project context, no safety hooks, no permission boundaries, no task handoff protocol. Non-technical domain experts (Karim, Oncologist) use Claude Code with the same unrestricted access as the engineer. This section defines the Claude Code infrastructure that DevOps sets up on **Day 0** BEFORE anyone writes a line of code.

### A. CLAUDE.md — Project Memory (Auto-Loads Every Session)

The `.claude/CLAUDE.md` file auto-loads into every Claude Code session in the `deo-platform` repo. It gives Claude instant project context without anyone needing to explain the project.

```markdown
# DEO Platform

## Identity
AI-powered patient representation platform. Breast reconstruction (DIEP flap) at Potter Plastic Surgery, Austin TX. BCBS + UHC.

## Stack
- Supabase (database + auth + storage + realtime) — $25/mo Pro
- Refine (navigator workspace) — @refinedev/supabase
- FastAPI (AI agents only) — Docker on VPS
- LangGraph (5-gate patient journey state machine)
- Next.js on Vercel (patient web pages)
- LibreChat (navigator AI chat) — Docker on VPS

## Architecture Rules (NEVER VIOLATE)
- practice_members is the ONLY role source. NEVER use auth.jwt() ->> 'role'
- Every practice-scoped table has a direct practice_id column. No join chains for RLS.
- patients are GLOBAL (many-to-many via patient_practices junction table)
- deo_api Postgres role for ALL data queries. service_role ONLY for Storage/Auth admin.
- Internal tables (mem0, plaid, access_logs, langgraph) live in private schema — no PostgREST exposure
- Plaid tokens encrypted with pgp_sym_encrypt
- All RLS follows canonical per-operation pattern (separate SELECT/INSERT/UPDATE/DELETE with WITH CHECK)

## DO NOT TOUCH (Claude Code must NEVER edit these without explicit user confirmation)
1. /supabase/migrations/ — Schema DDL. Architect approves all changes.
2. /packages/backend/app/api/webhooks/ — Signature verification + idempotency.
3. /packages/backend/app/database.py — Connection pool + deo_api role.
4. .env, .env.* — Secrets.
5. /packages/backend/app/workflows/ — LangGraph state machine. Architect designs.
6. /packages/backend/app/memory/ — mem0 scoping + patient isolation.

## Sprint State
Read `.claude/SPRINT_STATE.md` for what has been built so far, what patterns were established, and what's in progress.

## File Map
- /supabase/migrations/ — All DDL (schema, RLS, indexes, private schema)
- /packages/backend/ — FastAPI + LangGraph + MCP servers + agents
- /packages/frontend/ — Refine navigator workspace (TypeScript/React)
- /packages/patient-pages/ — Next.js patient web pages
- /playbooks/ — Voice, browser, patient, clinical playbooks (Tier 3, .md files)

## Patterns
- Refine views: Use @refinedev/supabase dataProvider. <List>, <Show> components. liveProvider for real-time.
- FastAPI endpoints: verify_practice_membership for user-triggered. Vendor signature for webhooks.
- MCP servers: Every tool requires practice_id + caller_user_id parameters.
- LangGraph: interrupt() for approvals. approval_queue stores proposals. POST /ai/resume to continue.
- Tests: pytest for backend, vitest for frontend. RLS regression tests in test_rls.py.

## Commands
- Backend test: cd packages/backend && python -m pytest tests/
- Frontend build: cd packages/frontend && npm run build
- Frontend dev: cd packages/frontend && npm run dev
- Lint Python: cd packages/backend && ruff check .
- Lint TypeScript: cd packages/frontend && npx eslint .
- Type check: cd packages/frontend && npx tsc --noEmit
- RLS test: cd packages/backend && python -m pytest tests/test_rls.py
- Supabase local: supabase start
- Schema diff: supabase db diff
```

### B. settings.json — Permissions + Hooks

Checked into the repo at `.claude/settings.json`. Defines what Claude Code can auto-execute (safe commands) and what it must never run (destructive commands). Hooks enforce safety on every file edit.

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npx tsc *)",
      "Bash(npx eslint *)",
      "Bash(npx vitest *)",
      "Bash(python -m pytest *)",
      "Bash(python -m ruff *)",
      "Bash(ruff *)",
      "Bash(supabase *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git branch *)",
      "Bash(git checkout *)",
      "Bash(git push *)",
      "Bash(docker compose *)",
      "Bash(docker logs *)",
      "Bash(docker ps *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(docker rm *)",
      "Bash(docker system prune *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/protect-files.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/post-edit-format.sh"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/end-of-turn-validate.sh"
          }
        ]
      }
    ]
  }
}
```

### C. Hooks (3 Shell Scripts in `.claude/hooks/`)

**protect-files.sh** — PreToolUse hook that blocks writes to DO NOT TOUCH zones.

Reads tool input from stdin JSON. Checks `file_path` against protected patterns:
- `supabase/migrations/` — Schema DDL
- `app/api/webhooks/` — Webhook signature verification
- `app/database.py` — Connection pool
- `.env` — Secrets
- `app/workflows/` — LangGraph state machine
- `app/memory/` — mem0 scoping

Exit 2 = block the edit. Exit 0 = allow. This means even if a domain expert asks Claude to "fix the migration file," Claude cannot do it.

**post-edit-format.sh** — PostToolUse hook that auto-formats after any Edit/Write.

- Python file (`.py`) → runs `ruff format <file>`
- TypeScript file (`.ts`, `.tsx`) → runs `npx prettier --write <file>`
- Exit 0 always (formatting is best-effort, never blocks)

**end-of-turn-validate.sh** — Stop hook that runs after Claude finishes a turn.

- Runs `ruff check` on changed Python files (git diff --name-only)
- Runs `npx tsc --noEmit` on changed TypeScript files
- Outputs warnings to stderr so Claude sees them on next turn
- Exit 0 always (advisory, not blocking — Claude sees the warnings and can fix)

### D. Subagents (5 Specialized Agents in `.claude/agents/`)

Each agent scopes Claude's knowledge and tools to a specific domain. Use them with: "Use the frontend agent to build the approval queue list view."

| Agent | File | Model | Scope | Tools |
|-------|------|-------|-------|-------|
| **frontend** | `frontend-agent.md` | sonnet (fast for UI) | Refine navigator workspace + patient web pages. Knows @refinedev/supabase patterns (dataProvider, authProvider, liveProvider). Knows Refine components (<List>, <Show>, <Edit>, <Create>). Knows approval_queue payload conventions (variants, channels). | Read, Grep, Glob, Edit, Write, Bash(npm *) |
| **backend** | `backend-agent.md` | sonnet | FastAPI endpoints, webhook handlers, agent integrations. Knows asyncpg with deo_api role. Knows verify_practice_membership. Knows webhook signature verification. Knows structured JSON logging. | Read, Grep, Glob, Edit, Write, Bash(python *) |
| **schema** | `schema-agent.md` | opus (security-critical) | Supabase DDL, RLS policies, migrations. Knows canonical RLS per-operation pattern. Knows practice_members is sole role source. Knows private schema policy. **READ-ONLY — schema agent advises, human applies.** | Read, Grep, Glob |
| **mcp** | `mcp-agent.md` | sonnet | MCP servers for LibreChat. Knows practice_id + caller_user_id requirement. Knows the 7 MCP servers. Knows deo_api role for DB access. | Read, Grep, Glob, Edit, Write, Bash(python *) |
| **playbook** | `playbook-agent.md` | sonnet | Voice, browser, patient, clinical playbooks. **SAFE for domain experts.** ONLY writes to /playbooks/ directory. Knows playbook format (voice, browser, clinical). | Read, Grep, Glob, Edit(playbooks/**), Write(playbooks/**) |

### E. Slash Commands (4 Commands in `.claude/commands/`)

Custom slash commands that any team member can invoke during a Claude Code session.

**`/implement <task-id>`** (`implement.md`) — Loads the task description from the sprint plan, reads relevant architecture sections, checks what files already exist, and starts implementation. Uses `$ARGUMENTS` for the task ID. Example: `/implement 2.3` loads the approval queue list view task.

**`/pre-commit`** (`pre-commit.md`) — Runs the full pre-commit check sequence:
1. `ruff check` + `ruff format --check` on Python
2. `eslint` + `prettier --check` + `tsc --noEmit` on TypeScript
3. `supabase db diff` for schema drift
4. `git diff --staged` to show what will be committed

**`/test`** (`test.md`) — Detects which package was modified (backend/frontend/patient-pages) and runs the appropriate test suite. Includes RLS regression tests if schema files changed.

**`/status`** (`status.md`) — Reads `SPRINT_STATE.md`, shows what tasks are done, in progress, and blocked. Shows the current day in the sprint.

### F. Task State Management — SPRINT_STATE.md

A state tracking file at `.claude/SPRINT_STATE.md` that gets updated after each task completion. This is how Claude Code sessions "remember" what was built in previous sessions.

```markdown
# Sprint State

## Current Day: 0
## Last Updated: 2026-02-23T00:00:00Z

## Completed Tasks
| Task | Files Created/Modified | Patterns Established | Completed By |
|------|----------------------|---------------------|-------------|
| (none yet) | | | |

## In Progress
| Task | Branch | Owner | Notes |
|------|--------|-------|-------|
| (none yet) | | | |

## Key Decisions Made
(none yet — will be populated as tasks complete)
```

**Rule:** After completing each task, the developer updates SPRINT_STATE.md with:
1. What files were created/modified
2. What patterns were established (naming conventions, import styles, component patterns)
3. Any decisions made that future tasks should follow

The next Claude Code session reads this automatically (referenced from CLAUDE.md) and follows established patterns.

---

## Section 0C: DEO Coding 101 — Your Personal Workflow

Each team member reads ONLY their section below. This tells you exactly what to install, how to start a session, what commands you have, what agents you can use, what you can and cannot do, and your step-by-step workflow.

### Karim (Founder, Non-Technical)

**Your role:** You write playbooks, payer rules, acceptance criteria, test fixtures, and edge-case catalogs. Starting Day 3, you also build Refine view pages (list views, detail views, UI components) using the `frontend` agent and Claude Code — cloning the golden reference pattern the Junior establishes in tasks 2.1-2.4. You do NOT write code that touches auth providers, data providers, RLS, payments, or agents.

**Setup (one-time):**
1. Install Claude Code: `brew install anthropic/brew/claude-code`
2. Authenticate: `claude auth`
3. Clone the repo: `git clone <repo-url> && cd deo-platform`

**Your daily workflow:**
1. Open terminal in `deo-platform/`
2. Run `claude` to start a session
3. Claude auto-loads CLAUDE.md (project context) — you don't need to explain the project
4. **For playbooks:** Use the `playbook` agent: "Use the playbook agent to write a voice playbook for BCBS auth follow-up"
5. **For Refine views (Days 3+):** Use the `frontend` agent: "Use the frontend agent to build the journey board list view following the approval queue pattern from 2.3"
6. Before committing: `/pre-commit` to check your work
7. Commit with: `git add <files> && git commit -m "descriptive message"`

**Your safe zones (you can freely edit):**
- `/playbooks/voice/*.md`
- `/playbooks/browser/*.md`
- `/playbooks/patient/*.md`
- `/playbooks/clinical/*.md` (propose, oncologist validates)
- `/playbooks/payer_rules/*.md`
- `/supabase/seed.sql` (seed data only)
- `/packages/frontend/src/pages/**` (Refine view pages — Days 3+, after golden reference is built)
- `/packages/frontend/src/components/**` (Refine UI components — Days 3+)

**Your DO NOT TOUCH zones (hooks will block you):**
- `/supabase/migrations/` — Tell the junior in plain English: "We need a field for referral source"
- `/packages/backend/` — All backend code
- `/packages/frontend/src/providers/` — Auth, data, live providers (Junior wires these)
- `/packages/frontend/src/App.tsx` — Route config and provider wiring (Junior owns)
- `.env` files — Never

**Your Refine workflow (Days 3+):**
1. The Junior builds the golden reference on Day 2-3: scaffold (2.1), role routing (2.2), approval queue list (2.3), approval queue detail (2.4)
2. You clone that pattern for remaining views: journey board (2.5), journey detail (2.6), task queue (2.7), patient list (2.8), AI feed (2.9), provider board (2.10)
3. Always tell Claude: "Follow the pattern from the approval queue list view in src/pages/approvals/list.tsx"
4. DevOps reviews your PRs — they check that you followed the pattern, didn't touch providers, and tests pass
5. If you need a new data relationship or query pattern that doesn't exist yet, describe it to the Junior — don't invent new provider configurations

**Your highest-value output:**
- Refine views that match your product vision exactly (no back-and-forth translation)
- Test fixtures (sample insurance cards, sample bills, IVR scenarios)
- Acceptance criteria ("When I click X, I expect Y")
- Edge-case catalogs (payer quirks, portal weirdness)

### Oncologist (Clinical Domain Expert)

**Your role:** You write clinical playbooks, define the clinical data model, and validate AI clinical outputs. You do NOT write code.

**Setup (one-time):** Same as Karim (install, auth, clone)

**Your daily workflow:**
1. Open terminal in `deo-platform/`
2. Run `claude` to start a session
3. Use the `playbook` agent for clinical playbooks: "Use the playbook agent to write the post-op triage playbook"
4. For the clinical data model (Day 1): Write `clinical_data_model.json` in plain JSON describing fields, types, and validation rules. The junior engineer converts this to DDL.

**Your safe zones:**
- `/playbooks/clinical/*.md`
- `/playbooks/patient/clinical_qa.md`
- `clinical_data_model.json` (your Day 1 deliverable)

**Your highest-value output:**
- Triage thresholds (fever > 101.5F → call office, chest pain → call 911)
- Recovery stage definitions (week-by-week what's normal)
- Safety rails for AI clinical responses
- Test cases: "If patient says X, AI should respond Y"

### Junior AI Engineer (Primary Coder)

**Your role:** You implement everything the architect designs. You use Claude Code extensively. You are the primary coder.

**Setup (one-time):** Same install + auth + clone

**Your daily workflow:**
1. Open terminal in `deo-platform/`
2. Run `claude` to start a session
3. Claude auto-loads CLAUDE.md + reads SPRINT_STATE.md (knows what's been built)
4. Check your task: `/status` to see what's next
5. Start work: `/implement 2.3` to load task context and begin
6. Use the right agent for the domain:
   - Refine views → ask Claude to "use the frontend agent"
   - FastAPI endpoints → ask Claude to "use the backend agent"
   - MCP servers → ask Claude to "use the mcp agent"
   - Schema questions → ask Claude to "use the schema agent" (read-only advice)
7. Before committing: `/pre-commit` (runs lint + typecheck + schema drift check)
8. After committing: Update SPRINT_STATE.md with what you built and patterns you established

**Branch naming:** `feat/<component>` (e.g., `feat/refine-approval-queue`, `feat/voice-agent`)

**Critical rules:**
- ALWAYS read the architect's design before implementing Tier 1 tasks
- NEVER modify files in the DO NOT TOUCH list without architect approval
- ALWAYS run `/pre-commit` before pushing
- ALWAYS update SPRINT_STATE.md after completing a task
- For Tier 1 PRs: fill out the security checklist in the PR template

**Your test workflow:**
- Python: `cd packages/backend && python -m pytest tests/`
- TypeScript: `cd packages/frontend && npm run test`
- RLS: `cd packages/backend && python -m pytest tests/test_rls.py`
- Full lint: `/pre-commit`

### Senior Architect (Designs + Reviews)

**Your role:** You design the hard parts and review all Tier 1 PRs. You do NOT implement — the junior implements your designs.

**Setup (one-time):** Same install + auth + clone

**Your workflow:**
1. Open terminal in `deo-platform/`
2. Run `claude` to start a session
3. Use the `schema` agent for database design: "Use the schema agent to review the RLS policies on gate_states"
4. For design work: Write your design as comments in the PR or as a design doc the junior reads
5. For reviews: Read the PR on GitHub. Use Claude Code to analyze the code if needed.

**Your review checklist (Tier 1 PRs):**
- RLS policies: per-operation pattern? practice_id direct? 2-practice isolation tested?
- Webhooks: signature verified? idempotency key? structured logging?
- Payments: fee calculation? Stripe test mode? error handling?
- Auth: verify_practice_membership on user-triggered endpoints?
- Schema: matches supabase db diff? No drift?
- LangGraph: state transitions correct? interrupt/resume pattern? checkpoint persistence?

**You own:** 12-15 hours of design + review across 10 days. The sprint is optimized around your time.

### DevOps Engineer

**Your role:** You set up infrastructure, CI/CD, Docker, monitoring, and Claude Code itself. You review Tier 2 PRs (pattern-following).

**Setup:** You ARE the setup. See Day 0 tasks (Group 0 in Section 6).

**Your workflow:**
1. Day 0: Set up Claude Code infrastructure for the entire team
2. Days 1-3: VPS, Docker, CI pipeline, GitHub, deployment pipeline
3. Days 4-10: Merge duty, Tier 2 PR reviews, infra fixes, monitoring
4. Use Claude Code with full access for infrastructure work

**Your Tier 2 review checklist:**
- Does the Refine view follow the pattern from task 2.3/2.4?
- Does the patient page follow the pattern from task 7.1?
- Does the MCP server follow the pattern from task 5.1/5.2?
- No modifications to DO NOT TOUCH zones?
- Tests pass?

---

## Section 1: Tech Stack

### Architecture Overview

```
                 +-------------------------------------------------------+
                 |                     SUPABASE                           |
                 |            Single Source of Truth + Auth               |
                 |                                                       |
                 |  PostgreSQL (all tables) | Auth (GoTrue, JWT, RLS)    |
                 |  Realtime (live UI)      | Storage (files)            |
                 |  Auto-API (PostgREST)    | PGVector (mem0 embeddings) |
                 +---+------+------+------+------+------+------+--------+
                     |      |      |      |      |      |      |
        +------------+  +---+  +---+  +---+  +---+  +---+  +--+
        v             v      v      v      v      v         v
  +-----------+ +--------+ +------+ +-----+ +------+ +--------+
  | LIBRECHAT | |FASTAPI | |TWILIO| |PLAID| |REFINE| |STRIPE  |
  | (AI Chat  | |(Python)| |(SMS +| |(Bank| |(Admin| |CONNECT |
  | Navigator)| |Agents  | |Voice)| |data)| | UIs) | |(Pay)   |
  +-----------+ +---+----+ +--+---+ +--+--+ +------+ +---+----+
                    |          |        |                  |
           +--------+-----+---+        |             +----+----+
           |        |     |   |        |             |         |
           v        v     v   v        v             v         v
      +--------+ +------+ +--------+ +------+   +-----+ +--------+
      |VOICE AI| |BROWSER| |PATIENT | |PLAID |  |PAY  | |NFC TAP |
      |(Phone) | |AGENT  | |AI AGENT| |Sync  |  |FLOW | |(iPad)  |
      +--------+ +------+ +--------+ +------+  +-----+ +--------+
```

### Stack Detail

| Tool | Role | Why This Tool | Cost |
|------|------|---------------|------|
| **Supabase** (Pro plan) | Database + Auth + Storage + Realtime + Auto-API | Single platform replaces 4 separate services (database, auth, real-time, file storage). Row-Level Security is the single permission model. The `@refinedev/supabase` data provider gives Refine instant CRUD and real-time subscriptions with zero backend code for reads/writes. | $25/month |
| **Refine** (headless React admin, MIT) | Navigator workspace + Provider board | Headless React framework. `@refinedev/supabase` data provider means list views, detail pages, forms, and filters are declarative -- adding a new view takes minutes. Role-based routing: navigator sees full menu, provider sees read-only views. Deployed on Vercel. | $0 (MIT) + ~$20/month Vercel |
| **FastAPI** (Python, Docker on VPS) | AI agents ONLY | LangGraph workflows, voice/browser/patient agents, MCP servers, webhooks (Twilio/Plaid/Stripe), mem0 integration. Does NOT serve CRUD for Refine -- Refine talks directly to Supabase via PostgREST. FastAPI connects to Supabase Postgres via `asyncpg` with `deo_api` role (custom role with full DML on public schema, no superuser privileges). `SUPABASE_SERVICE_ROLE_KEY` is used ONLY for Storage and Auth admin operations. | Shared VPS ~$20-40/month |
| **LangGraph** (MIT, Python) | Orchestrator -- 5-gate patient journey state machine (Gates 1-5: administrative) | Each patient journey is a LangGraph workflow graph. `interrupt()` pauses the workflow when human approval is needed and writes to the `approval_queue` table. `resume()` continues after navigator approves in Refine. Checkpoint persistence in Supabase Postgres survives server restarts. Clinical guidance runs as a separate parallel agent, not a gate. | $0 (MIT) |
| **LibreChat** (MIT, Docker on VPS) | Navigator AI chat sidebar | Multi-model (Claude, GPT). MCP server integration so the navigator can query patient data and payer rules via natural language. Self-hosted. Embedded as an iframe in the Refine layout. | $0 (MIT), shared VPS |
| **mem0** (Apache 2.0, self-hosted) | Patient memory layer | PGVector in Supabase Postgres. Stores fuzzy memory (patient preferences, communication style, clinical context). Every agent reads/writes. Hard facts (auth numbers, CPT codes, dates) go in structured Supabase tables, NOT mem0. | $0 (self-hosted) |
| **MCP Servers** (7 servers, Python) | Domain logic as durable infrastructure | `deo-patient`, `deo-auth`, `deo-clinical`, `deo-approval`, `deo-tasks`, `deo-billing`, `deo-payer`. Python modules inside FastAPI. LibreChat connects to them for navigator AI reasoning. Any future MCP client can consume them. | $0 (Python modules) |
| **Twilio** (HIPAA BAA) | Patient SMS + Voice AI telephony | SMS is the primary patient channel. Voice AI places outbound calls to insurers and facilities via Twilio SIP trunk. | ~$150-300/month |
| **Stripe Connect** | Payment facilitation | Patient pays via Stripe Payment Link (delivered by SMS). ACH transfer ($0.80/tx). Provider receives payout minus DEO 2% fee. No banking license needed. | ~$0.80/transaction |
| **Plaid** | Bank data (read-only) | Patient links bank account during onboarding. Daily transaction sync. Healthcare spending detection (MCC codes 8011-8099). | ~$25-50/month |
| **Next.js on Vercel** | Patient web pages + NFC session views | Lightweight pages linked from SMS: journey status (`/j/[token]`), bill verification (`/bill/[token]`), payment (`/pay/[token]`), consent (`/consent/[token]`), visit summaries, NFC session views (`/session/[token]?room=[id]`). | Shared Vercel |
| **Claude API** (Anthropic BAA) | AI brain | Orchestrator reasoning, patient agent, clinical reasoning, OCR, bill analysis, ambient visit extraction, auth/appeal drafting. Opus 4.6 for complex tasks. Sonnet 4.6 for commodity tasks. | ~$50-150/month |
| **NFC Hardware** | In-clinic presence | iPad + NFC reader per room (~$400/room). 3 rooms at Potter = ~$1,200 one-time. Patient has Apple/Google Wallet pass (no app install). | ~$1,200 one-time |

### Key Architectural Decision: Supabase Direct vs FastAPI

**Refine talks directly to Supabase** for all CRUD operations (reads, writes, filters, pagination, real-time subscriptions). This is possible because Supabase exposes PostgREST, and Refine's `@refinedev/supabase` data provider maps to it natively.

**FastAPI handles AI-only operations**: LangGraph workflows, agent execution, webhook processing, mem0 reads/writes, MCP server hosting. FastAPI connects to Supabase Postgres using `asyncpg` with the `deo_api` role (a custom Postgres role with full DML on the `public` schema but no superuser privileges). This role bypasses RLS because agents operate on behalf of multiple patients and need cross-patient access. The `SUPABASE_SERVICE_ROLE_KEY` is used ONLY for Supabase Storage uploads and Auth admin operations (e.g., creating patient auth accounts).

This split means: no FastAPI CRUD routes needed for Refine views. Fewer endpoints to build, test, and maintain.

### Database Schema Summary

The full schema has ~20 tables organized into 6 groups:

**Core entities:** `patients`, `patient_practices` (many-to-many junction), `patient_journeys`, `gate_states`, `clinical_thread`, `encounters`, `sessions`

**Medical and insurance:** `medical_records`, `payers`, `providers`, `insurance_plans`, `spending_records`, `payments`

**Practice and NFC:** `practices`, `rooms`, `room_prompts`, `practice_members` (links Supabase Auth users to practices for RLS)

**AI and workflow:** `approval_queue`, `tasks`, `timeline_events`, `agent_actions`, `messages`

**Memory:** `mem0_memories` (PGVector embeddings), `plaid_connections`, `payer_rules`

**Audit:** `access_logs`

**LangGraph:** `checkpoints`, `checkpoint_writes`, `checkpoint_blobs` (auto-created by `langgraph-checkpoint-postgres`)

All tables use UUIDs as primary keys (`gen_random_uuid()`). All have `created_at timestamptz default now()`. Foreign keys enforce referential integrity. The `practice_members` table bridges Supabase Auth users to practice-scoped data for RLS policies.

---

## Section 2: Team Model

| Role | Person | Timezone | Responsibilities |
|------|--------|----------|-----------------|
| **Karim** | Founder (non-technical) | California (PST) | Product decisions, domain context, payer playbooks, voice playbooks. Uses Claude Code for domain-logic tasks. Writes all `.md` playbook files. Reviews oncologist's clinical playbooks for domain accuracy. |
| **Senior Architect** | 20 years experience | Egypt (EET, UTC+2) | Designs the hard parts: database schema, LangGraph state machine, RLS policies, auth flow, error recovery, webhook chains, mem0 integration, real-time wiring, payment security. Reviews ALL architecture-critical PRs. Single source of truth for code quality. **This person is the bottleneck resource -- the schedule is optimized around their review capacity.** |
| **Oncologist** | Clinical domain expert | Egypt (EET, UTC+2) | Defines the clinical data model (what structured data to extract from medical records, recovery stages, triage thresholds). Writes clinical playbooks (surgical options, recovery guide, post-op triage, drain management, pre-op education). Validates AI clinical outputs for safety. |
| **Junior AI Engineer** | Physician + coder | Egypt (EET, UTC+2) | Primary coder. FastAPI, LangGraph agents, MCP servers, voice AI, browser agent, mem0, patient SMS agent, Refine views, patient web pages. Uses Claude Code extensively. Implements what the architect designs. |
| **DevOps Engineer** | Experienced | Available | VPS management, Docker (LibreChat + FastAPI), CI/CD pipeline, GitHub Actions, CODEOWNERS, automated PR routing, monitoring (Sentry), Supabase environment management, deployment pipeline. |

### Working Hours

The architect, oncologist, and junior engineer are all in Egypt timezone (EET, UTC+2). They collaborate synchronously during Egyptian business hours (9 AM - 6 PM EET). Karim is in California (PST, UTC-8), 10 hours behind Egypt. Overlap window: ~8 AM - 10 AM PST = ~6 PM - 8 PM EET. Karim's playbook work is asynchronous and does not block engineering.

### Architect Time Budget

The architect's time is the most constrained resource. Total architect involvement over 10 days: **~12-15 hours of design and review**.

| Activity | Day | Hours |
|----------|-----|-------|
| Schema + RLS design review | Day 2-3 | 2-3 hrs |
| LangGraph state machine design | Day 4 | 2-3 hrs |
| LangGraph + mem0 implementation review | Day 5 | 2 hrs |
| First 2 MCP server pattern review | Day 6 | 1 hr |
| Payment flow + voice agent + security review | Day 9 | 2-3 hrs |
| Final end-to-end + security audit | Day 10 | 2 hrs |
| **Total** | | **~12-15 hrs** |

---

## Section 3: Three-Tier Work Model

All work falls into one of three tiers based on blast radius (how much damage a mistake causes).

### TIER 1: Architect Designs + Reviews

**Blast radius: HIGH.** If these are wrong, the entire system breaks or has security holes. The architect designs the approach, the junior implements with Claude Code, and the architect reviews the PR before merge.

Components in Tier 1:
- Database schema and migrations (all DDL)
- Row-Level Security policies (all tables)
- LangGraph state machine (5-gate graph, interrupt/resume flow, checkpoint persistence)
- Auth flow (Supabase Auth -> JWT -> RLS claim mapping)
- Error recovery patterns (what happens when a voice call fails, portal times out, webhook drops)
- Webhook chains (Stripe/Twilio/Plaid -> FastAPI -> Supabase -> Refine real-time)
- mem0 integration (fuzzy vs hard fact boundary, patient isolation)
- Real-time wiring (Supabase Realtime -> Refine liveProvider)
- Payment security (Stripe Connect flow, ACH, fee calculation, idempotency)
- First 2 MCP servers (set the pattern for remaining 5)
- All AI agent core logic (patient agent, voice agent, browser agent)

### TIER 2: Pattern-Following

**Blast radius: LOW.** These follow patterns the architect already approved. The junior uses Claude Code to generate the implementation. DevOps verifies the pattern was followed using a checklist.

Components in Tier 2:
- Refine views (approval queue, journey board, task queue, patient detail, AI feed, provider views)
- Patient web pages (journey status, bill verification, payment, consent, visit summary)
- NFC session views
- MCP servers 3-7 (after first 2 are architect-approved and set the pattern)
- Wallet pass generation

### TIER 3: Domain Logic

**Blast radius: NONE (no code).** These are markdown files and seed data. No code review needed. Domain experts write them directly.

Components in Tier 3:
- Voice playbooks (bcbs_eligibility.md, uhc_eligibility.md, facility_scheduling.md, etc.)
- Browser playbooks (availity_eligibility.md, uhc_portal_auth.md, etc.)
- Patient playbooks (admin_qa.md, clinical_qa.md, onboarding.md)
- Clinical playbooks (surgical_options.md, recovery_guide.md, post_op_triage.md, drain_management.md)
- Payer rules (bcbs_texas.md, uhc.md)
- Room prompts (intake, nurse, doctor, post_op)
- Seed data (practices, rooms, payers, providers)

### Domain-Expert Vibe Coder Rails

DEO's team includes non-technical domain experts (Karim, Oncologist) who generate code via Claude Code. This works — but only if their output is fenced into safe zones and forced into reviewable, testable units.

#### What Domain Experts CAN Safely Produce

| Output Type | Examples | Why It's Safe |
|------------|---------|--------------|
| **Tier 3 content** | Playbooks, prompts, payer rules, room prompts, seed data | No code execution. Validated by real-world calls and clinical review. |
| **Acceptance criteria** | "When I click Approve, I expect X row updated + Y event created + UI updates within 2s" | Converts tacit domain knowledge into executable checks. Engineers implement to satisfy. |
| **Test fixtures + expected outputs** | Sample insurance cards for OCR, sample bills for verification, IVR outcome scenarios | Domain experts are surprisingly good at edge cases. |
| **Edge-case catalogs** | Payer quirks, IVR dead ends, portal weirdness, clinical exceptions | Captures knowledge that only domain experts have. |
| **Tier 2 Refine views** | List views, detail views, UI components (following golden reference pattern) | Low blast radius when cloning established patterns. Karim owns the PR for view pages, DevOps reviews. Auth/data providers remain engineer-owned. |

#### DO NOT TOUCH LIST (Non-Negotiable)

**The following areas are OFF LIMITS to domain-expert vibe coders, even with architect oversight.** These areas punish "looks correct" code — subtle mistakes cause silent data leaks, lost money, or broken workflows.

1. **RLS policies, auth, tokens, permissions** — Silent failures. A policy that "looks right" can leak cross-practice data or silently return empty results. Only the architect + junior engineer touch these.
2. **Payment and webhook handling** — Idempotency, signature verification, fee calculation, Stripe Connect flows. A missing idempotency check means double-charging patients.
3. **Anything involving secrets/keys** — Encryption keys, API keys, service_role, deo_api credentials. One log statement with a token = security incident.
4. **Schema migrations** — Domain experts can propose changes in plain English ("we need a field for referral source"). Only the junior engineer writes the DDL, only the architect approves.
5. **Concurrency/locking, background schedulers** — Advisory locks, SELECT FOR UPDATE, cron jobs, queue processing. Race conditions are invisible until they corrupt data.
6. **LangGraph state machine logic** — Gate transitions, interrupt/resume, checkpoint management. Wrong state transition = permanently stuck patient journey.
7. **mem0 scoping and isolation** — Patient memory boundaries. A scoping bug means Agent reads Patient A's memories when serving Patient B.

**The blunt rule:** If a domain expert can't explain "what database rows change and why," they should not be generating the code for that component — only the acceptance criteria.

#### Executable Definition of Done (Required for All Vibe Coder PRs)

Every PR from a domain expert (even Tier 2/3) must include 3 artifacts in the PR description:

1. **What user story it implements** — One sentence.
2. **How to test it locally** — Exact steps, not "it should work."
3. **Expected DB changes** — Which tables/rows change, and expected UI behavior.

If the domain expert can't specify these three things, the code is probably wrong. Return it for clarification before review.

#### Small Diff Rule

Non-technical coders produce sprawling edits. Guardrail: **one PR = one feature slice, max 10 changed files** unless the architect pre-approves the scope. Small diffs are reviewable. Large diffs are roulette.

#### Highest-Leverage Vibe Coder Output

The single highest-value thing domain experts can produce is **tests-first output**: test cases, fixtures, expected JSON outputs (OCR extraction, bill parsing), sample messages, and playbook flows. Engineers then implement to satisfy those tests. This flips the dynamic: domain experts provide the "truth," code conforms.

---

## Section 4: Automated Pipeline

The DevOps engineer builds this on Days 1-2. It is the foundation that enables parallel work by the rest of the team.

### Monorepo Structure

```
deo-platform/
|-- .claude/
|   |-- CLAUDE.md                    # Project memory (auto-loaded every session)
|   |-- settings.json                # Permissions, hooks (checked into git)
|   |-- settings.local.json          # Personal overrides (gitignored)
|   |-- SPRINT_STATE.md              # Task completion tracking (updated after each task)
|   |-- agents/                      # Specialized subagents
|   |   |-- frontend-agent.md        # Refine + Next.js patterns
|   |   |-- backend-agent.md         # FastAPI + LangGraph patterns
|   |   |-- schema-agent.md          # Supabase DDL + RLS patterns
|   |   |-- mcp-agent.md             # MCP server patterns
|   |   |-- playbook-agent.md        # Domain expert safe zone
|   |-- commands/                    # Slash commands
|   |   |-- implement.md             # /implement <task-id>
|   |   |-- pre-commit.md            # /pre-commit
|   |   |-- test.md                  # /test
|   |   |-- status.md                # /status
|   |-- hooks/
|   |   |-- protect-files.sh         # Block writes to DO NOT TOUCH zones
|   |   |-- post-edit-format.sh      # Auto-format after edits
|   |   |-- end-of-turn-validate.sh  # Lint + typecheck after each turn
|
|-- packages/
|   |-- backend/                  # FastAPI (Python, Docker)
|   |   |-- app/
|   |   |   |-- main.py
|   |   |   |-- config.py
|   |   |   |-- database.py      # asyncpg to Supabase Postgres (deo_api role)
|   |   |   |-- api/
|   |   |   |   |-- webhooks/    # twilio.py, plaid.py, stripe.py
|   |   |   |   |-- patient/     # token-auth patient page data
|   |   |   |-- agents/          # patient_agent.py, voice_agent.py, browser_agent.py
|   |   |   |-- workflows/       # journey_workflow.py, gate_*.py, checkpointer.py
|   |   |   |-- mcp_servers/     # deo_patient.py through deo_payer.py
|   |   |   |-- memory/          # mem0 client + scoping
|   |   |   |-- services/        # claude.py, twilio_client.py, stripe_client.py
|   |   |-- requirements.txt
|   |   |-- Dockerfile
|   |   |-- tests/
|   |
|   |-- frontend/                 # Refine (TypeScript, React)
|   |   |-- src/
|   |   |   |-- App.tsx
|   |   |   |-- providers/       # supabaseClient.ts, authProvider.ts
|   |   |   |-- pages/
|   |   |   |   |-- approvals/   # list.tsx, show.tsx
|   |   |   |   |-- journeys/    # list.tsx, show.tsx
|   |   |   |   |-- tasks/       # list.tsx, show.tsx
|   |   |   |   |-- patients/    # list.tsx, show.tsx
|   |   |   |   |-- agent-actions/ # list.tsx
|   |   |   |   |-- provider/    # journeys/list.tsx (read-only)
|   |   |   |-- components/
|   |   |-- package.json
|   |
|   |-- patient-pages/            # Next.js (TypeScript)
|   |   |-- app/
|   |   |   |-- j/[token]/       # Journey status
|   |   |   |-- bill/[token]/    # Bill verification
|   |   |   |-- pay/[token]/     # Payment
|   |   |   |-- consent/[token]/
|   |   |   |-- summary/[token]/
|   |   |   |-- session/[token]/ # NFC session view
|   |   |-- package.json
|
|-- supabase/
|   |-- migrations/               # SQL migration files (schema DDL)
|   |-- seed.sql                  # Seed data
|
|-- playbooks/
|   |-- voice/                    # bcbs_tx_eligibility.md, etc.
|   |-- browser/                  # availity_eligibility.md, etc.
|   |-- patient/                  # admin_qa.md, clinical_qa.md, etc.
|   |-- clinical/                 # surgical_options.md, recovery_guide.md, etc.
|   |-- payer_rules/              # bcbs_texas.md, uhc.md
|
|-- docker-compose.yml            # FastAPI + Worker + LibreChat
|-- .github/
|   |-- workflows/
|   |   |-- ci.yml                # Lint, type-check, build, test, secret scan
|   |   |-- deploy.yml            # Deploy on merge to main
|   |-- CODEOWNERS
|   |-- labeler.yml
```

### GitHub Actions CI Pipeline

On every PR to `main`, the following checks run automatically:

1. **lint-python** -- `ruff check` + `mypy` on `packages/backend/`
2. **lint-typescript** -- `eslint` + `tsc --noEmit` on `packages/frontend/` and `packages/patient-pages/`
3. **test-python** -- `pytest` on `packages/backend/tests/`
4. **test-typescript** -- `vitest` on `packages/frontend/`
5. **build** -- `npm run build` on both frontend packages (catches import errors, type errors)
6. **secret-scan** -- `gitleaks` to prevent committed secrets (.env files, API keys, tokens)
7. **auto-label** -- Labels the PR based on which files changed (schema, agent, workflow, mcp, webhook, refine-view, patient-page, playbook)
8. **rls-regression** -- Runs `pytest packages/backend/tests/test_rls.py` against Supabase local (`supabase start`). Creates test users (patient, navigator, provider across 2 practices). Runs a battery of queries per table and asserts allowed/denied outcomes. Also verifies no table has RLS disabled unless whitelisted in `private` schema. **This is the #1 vibe-coder safety net.**
9. **schema-drift** -- Runs `supabase db diff` and fails if the diff is not empty. Prevents schema changes made via Supabase dashboard from diverging from migration files. Policy: **schema changes only through `/supabase/migrations/`**.
10. **security-suite** -- Required for Tier-1 labeled PRs only. Runs: (a) RLS regression, (b) schema drift check, (c) webhook signature verification tests, (d) token auth tests (expired/wrong/rate-limit). Must pass alongside architect approval for any Tier-1 merge.

All 10 checks must pass before a PR can be merged. CODEOWNERS determines who must approve. For PRs with Tier-1 labels (schema, agent, workflow, webhook), the **security-suite** check is additionally required.

### CODEOWNERS

```
# Architect MUST approve (Tier 1 -- high blast radius):
/supabase/migrations/                          @architect
/packages/backend/app/workflows/               @architect
/packages/backend/app/agents/                  @architect
/packages/backend/app/memory/                  @architect
/packages/backend/app/api/webhooks/            @architect
/packages/backend/app/database.py              @architect
/packages/backend/app/config.py                @architect

# DevOps can approve (Tier 2 -- pattern-following):
/packages/frontend/src/pages/                  @devops
/packages/patient-pages/                       @devops
/packages/frontend/src/components/             @devops

# No code review needed (Tier 3 -- domain content):
/playbooks/                                    @karim @oncologist

# DevOps owns infrastructure:
/.github/                                      @devops
/docker-compose.yml                            @devops
/packages/backend/Dockerfile                   @devops
```

### PR Template (Tier-1 Checklist)

Every PR uses a template. For Tier-1 PRs (auto-detected by label), the checklist is **required** (CI enforces non-empty checklist):

```markdown
## What This PR Does
[One sentence]

## Tier-1 Security Checklist (required if labeled schema/agent/workflow/webhook)
- [ ] RLS policies: tested with 2-practice isolation? (or N/A)
- [ ] Tokens/secrets: no secrets in logs, no hardcoded keys? (or N/A)
- [ ] Webhooks: signature verified + idempotency key checked? (or N/A)
- [ ] Payments: fee calculation correct + Stripe test mode verified? (or N/A)
- [ ] Auth: verify_practice_membership used on all user-triggered endpoints? (or N/A)
- [ ] Schema: migration file matches `supabase db diff` (no drift)?

## How to Test Locally
[Exact steps — not "it should work"]

## Expected DB Changes
[Which tables/rows change, what the UI should show]
```

### Staging Environment

DEO uses Supabase branching (free on Pro plan) as a lightweight staging environment:

- **Staging branch**: Created via `supabase branches create staging`. Shares the same project, separate database.
- **CI deploys to staging** on merge to `main`. All 10 CI checks run against staging.
- **Production deploy**: Manual approval or tagged release only. Never auto-deploy to prod.
- **FastAPI staging**: Separate Docker Compose profile (`docker-compose --profile staging up`) pointing at staging Supabase branch.

This gives staging/prod isolation without a second Supabase project ($0 extra vs $25/mo for separate project).

### Branch Strategy

```
main (protected -- requires 1 approval from CODEOWNERS match)
|
+-- feat/schema-v1              Architect designs, Junior implements
+-- feat/rls-policies           Architect designs, Junior implements
+-- feat/langgraph-6gate        Architect designs skeleton, Junior fills in
+-- feat/fastapi-scaffold       Junior implements, Architect reviews
+-- feat/refine-scaffold        Junior implements, DevOps approves
+-- feat/refine-approval-queue  Junior implements, DevOps approves
+-- feat/refine-journey-board   Junior implements, DevOps approves
+-- feat/patient-sms-agent      Junior implements, Architect reviews
+-- feat/voice-agent            Junior implements, Architect reviews
+-- feat/browser-agent          Junior implements, Architect reviews
+-- feat/mcp-patient            Junior implements, Architect reviews (first 2)
+-- feat/mcp-remaining          Junior implements, DevOps approves
+-- feat/stripe-payment-flow    Junior implements, Architect reviews
+-- feat/patient-pages          Junior implements, DevOps approves
+-- feat/nfc-session            Junior implements, DevOps approves
+-- infra/vps-docker            DevOps implements, Architect reviews
+-- infra/ci-cd                 DevOps implements
+-- infra/monitoring            DevOps implements
+-- content/voice-playbooks     Karim writes, no review
+-- content/browser-playbooks   Karim writes, no review
+-- content/clinical-playbooks  Oncologist writes, Karim reviews domain
+-- content/payer-rules         Karim writes, no review
```

### Deployment Pipeline

On merge to `main`:

1. **Backend**: SSH into VPS, `git pull`, `docker-compose up -d --build` (FastAPI + Worker + LibreChat rebuild)
2. **Frontend**: Vercel auto-deploys `packages/frontend` (Refine navigator/provider workspace)
3. **Patient Pages**: Vercel auto-deploys `packages/patient-pages` (Next.js patient web pages)
4. **Migrations**: `npx supabase db push` applies any new SQL migrations to Supabase (staging branch first, then prod on manual approval)

### Integration Smoke Tests (Nightly + On Merge to Main)

These run after deployment to staging and catch the integration failures that unit tests miss:

| # | Test | What It Validates | Frequency |
|---|------|------------------|-----------|
| S1 | **Twilio webhook signature** | Send valid payload → 200. Send forged payload (wrong signature) → 403. | Every merge |
| S2 | **Stripe webhook idempotency** | Send same `payment_intent.succeeded` event twice → only 1 `payments` row created. | Every merge |
| S3 | **Patient token page auth** | Valid token → 200. Expired token → 401. Wrong token → 404. Rate limit (>30 req/min) → 429. | Every merge |
| S4 | **Approval resume flow** | Create approval_queue row → call `POST /ai/resume` → verify gate_states advances. | Every merge |
| S5 | **RLS 2-practice isolation** | Navigator A queries patients → sees only Practice A data. Navigator B → only Practice B. Cross-practice → empty. | Every merge |
| S6 | **Fax/Email webhook routing** | Simulate inbound fax → document classified and stored. Simulate inbound email → classified and routed. | Nightly |

Smoke tests use Supabase local + Stripe CLI + Twilio test credentials. They run in CI (not against production).

### Engineering Rules (Non-Negotiable)

These rules apply to ALL code, regardless of who writes it:

1. **No new endpoint without idempotency + auth middleware + structured logging.** Every FastAPI endpoint must have: `verify_practice_membership` (user-triggered) or vendor signature check (webhook), an idempotency mechanism for state-changing operations, and structured JSON logging (no PHI in logs).

2. **No background scheduler without a single source of truth + a lock.** Every scheduled task must use: a `tasks` table row or external cron as the source of truth, and a PostgreSQL advisory lock or `SELECT FOR UPDATE` to prevent duplicate execution.

3. **Any table containing secrets/tokens goes in `private` schema + no PostgREST exposure + encrypted fields.** This is already enforced for `private.plaid_connections` (pgp_sym_encrypt). Apply the same pattern to any future secret storage.

4. **No endpoint returns more data than the caller needs.** SELECT specific columns, not `SELECT *`. Especially on patient-facing endpoints.

---

## Section 5: Points of Failure Map

Each point of failure is where two systems connect and things can go wrong. The architect OWNS each of these -- designs the approach, reviews the implementation, and signs off.

### POF-1: Supabase Auth -> RLS

**What breaks:** JWT claims must match RLS policy expectations. If `auth.uid()` returns null or the wrong user, all queries fail silently (return empty sets) or return data belonging to other practices.

**Why it matters:** This is the security boundary. If RLS is wrong, navigators see other practices' patients, providers see data they should not, or patients see each other's records.

**Design principle:** Every practice-scoped table has a direct `practice_id` column. RLS policies check `practice_members.practice_id = [table].practice_id` -- no join chains through patient_journeys or patients. This makes RLS policies simple, auditable, and performant.

**How to test:** Create test users for each role (patient, navigator, provider). For each user, verify:
- They can only read/write data belonging to their practice (via `practice_members` table and direct `practice_id` on each table)
- Patients can only see their own records
- Providers can only read, not write
- Navigators can read and write within their practice scope
- FastAPI `deo_api` role bypasses RLS (needed for agent operations)

**Owner:** Architect designs RLS policies. Junior implements. Architect reviews.

### POF-2: LangGraph interrupt() -> Refine Approval -> LangGraph resume()

**What breaks:** LangGraph pauses a workflow with `interrupt()` and writes a row to the `approval_queue` table (including the `langgraph_thread_id` and `langgraph_checkpoint_id`). Navigator sees this in Refine and clicks "Approve." Refine calls a FastAPI endpoint that calls `LangGraph.resume()` with the checkpoint ID. If the checkpoint ID is stale, the thread was garbage-collected, or the server restarted without proper checkpoint recovery, the journey gets permanently stuck.

**Why it matters:** This is the core human-in-the-loop mechanism. If it breaks, no prior auth gets submitted, no appeals get filed, and no payments get collected.

**How to test:**
1. Start a workflow that hits Gate 2 (Authorization)
2. Verify `interrupt()` fires and an `approval_queue` row is created
3. Verify the row is visible in Refine
4. Click "Approve" in Refine
5. Verify FastAPI receives the approval and calls `resume()` correctly
6. Verify the workflow continues from the correct checkpoint
7. **Chaos test:** Restart the FastAPI Docker container between steps 2 and 4. Verify the workflow resumes correctly after restart.

**Owner:** Architect designs the interrupt/resume flow and checkpoint persistence strategy. Junior implements. Architect reviews.

### POF-3: FastAPI (deo_api role) -> Supabase -> Refine (liveProvider real-time)

**What breaks:** FastAPI writes to Supabase using the `deo_api` role (bypasses RLS). Supabase Realtime broadcasts the change. Refine's `liveProvider` picks it up and updates the UI. If the Realtime subscription is stale, the channel is not configured for the table, or the RLS policies block the Realtime broadcast for the navigator's auth context, the navigator sees stale data.

**Why it matters:** The navigator needs to see AI actions as they happen. If the approval queue does not update in real-time, the navigator misses time-sensitive approvals (auth deadlines, clinical escalations).

**How to test:** FastAPI writes a `timeline_event` row. Verify the Refine UI updates within 2 seconds without a manual refresh. Test for each table the navigator monitors: `approval_queue`, `patient_journeys`, `tasks`, `agent_actions`, `timeline_events`.

**Owner:** Architect designs the Realtime channel configuration and RLS interaction. Junior implements. Architect reviews.

### POF-4: Voice Agent -> Twilio -> BCBS/UHC IVR

**What breaks:** Voice AI places a call via Twilio SIP trunk, navigates an IVR tree, waits on hold, and speaks to a human agent. If the IVR path changed (BCBS updates their phone tree), DTMF tones fail to register, hold time exceeds 30 minutes, or the AI misunderstands the human agent's response, the call fails and the eligibility/auth data is not captured.

**Why it matters:** Without eligibility verification, the entire journey stalls at Gate 1. Without auth status follow-ups, authorizations expire.

**How to test:**
1. Manual IVR walkthrough: Karim calls each number and documents the current IVR path
2. Automated test with playbook: Voice AI executes the playbook against the real IVR
3. Verify captured data matches manual walkthrough results
4. Test failure paths: wrong IVR option, hold timeout, dropped call

**Owner:** Karim documents IVR paths in playbook `.md` files. Junior implements voice agent. Architect reviews the agent architecture. Karim validates call outcomes.

### POF-5: Webhook Chain (Stripe/Twilio/Plaid -> FastAPI -> Supabase -> Refine)

**What breaks:** External service sends a webhook to FastAPI. FastAPI processes it and writes to Supabase. Supabase Realtime updates Refine. If webhook signature verification fails (security), FastAPI crashes mid-processing (data loss), or the Supabase write fails (partial state), data is lost and the system is in an inconsistent state.

**Why it matters:** Stripe payment webhooks trigger Gate 5 completion and provider payouts. Twilio webhooks deliver patient messages. Plaid webhooks trigger spending record creation. If any webhook is lost, money, messages, or data is lost.

**How to test for each webhook source:**
1. Simulate the webhook payload (Stripe CLI, Twilio test events, Plaid sandbox)
2. Verify FastAPI receives and validates the signature
3. Verify the correct database rows are created/updated
4. Verify Refine updates in real-time
5. **Idempotency test:** Send the same webhook twice. Verify no duplicate records.
6. **Failure test:** Kill FastAPI mid-processing. Verify the webhook is retried and processed correctly on the next attempt.

**Owner:** Architect designs webhook processing (idempotency keys, transaction boundaries, retry handling). Junior implements. Architect reviews.

### POF-6: mem0 -> PGVector -> Agent Reads Stale/Wrong Memory

**What breaks:** mem0 uses an LLM to extract "facts" from conversations and stores them as embeddings in PGVector. If the LLM extraction is lossy (turns "member ID: XYZ123" into "patient has BCBS"), the agent gives the patient wrong information. If patient memory isolation fails, Agent reads Patient A's memory when serving Patient B.

**Why it matters:** Patients ask "what's my member ID?" and "when is my surgery?" The AI must return exact data, not fuzzy approximations.

**How to test:**
1. Write a memory with exact data: "Auth number TX2024-8847, approved 2026-03-15"
2. Read it back via mem0 search
3. Verify the exact data is recoverable
4. **If mem0 loses exact data (expected):** Verify the agent falls back to a structured Supabase query for hard facts
5. **Isolation test:** Write memory for Patient A. Search as Patient B. Verify zero results.

**Mitigation built into architecture:** mem0 is ONLY for fuzzy context (preferences, communication style, clinical context). Hard facts (auth numbers, dates, CPT codes, member IDs, dollar amounts) ALWAYS come from structured Supabase tables. The agent's prompt explicitly states: "For exact data (numbers, dates, codes), query the database. For context and preferences, query mem0."

**Owner:** Architect designs the two-layer memory architecture and scoping rules. Junior implements. Architect reviews.

### POF-7: Multi-Agent Race Condition on gate_states Table

**What breaks:** Two agents try to update the same gate simultaneously. Example: the voice agent completes an eligibility call at the same time the browser agent completes a portal check. Both try to set Gate 1 status to `COMPLETED`. Without proper locking, one update overwrites the other, or the gate transitions to an invalid state.

**Why it matters:** Gate state is the source of truth for journey progress. Invalid states cause the LangGraph workflow to make wrong routing decisions.

**How to test:**
1. Start two concurrent eligibility checks (voice + browser) for the same journey
2. Both complete simultaneously
3. Verify the final gate state is `COMPLETED` (not corrupted)
4. Verify only one `timeline_event` records the completion (no duplicates)

**Mitigation:** Use PostgreSQL advisory locks or `SELECT ... FOR UPDATE` on the gate_states row before updating. Or use Supabase's database functions (RPC) with built-in serialization.

**Owner:** Architect designs the locking strategy. Junior implements. Architect reviews.

---

## Section 6: Atomic Component Breakdown

Every component is broken into the smallest possible independently testable tasks. Each task:
- Takes 1-4 hours with Claude Code
- Is testable in isolation (does not need other components to verify)
- Has clear inputs and outputs
- Specifies which tier it belongs to (1, 2, or 3)
- Specifies who implements and who reviews

### Group 0: Claude Code Infrastructure (Day 0) -- DevOps Only

Everything the DevOps engineer sets up BEFORE anyone else touches code. This group has no dependencies on any other group — it is purely infrastructure for the development workflow itself.

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 0.1 | Install Claude Code for all 5 team members. Each person: `brew install anthropic/brew/claude-code` (macOS), authenticate via `claude auth`. Verify each person can run `claude` and connect to Anthropic API. | -- | DevOps | None | Each team member runs `claude --version` and `claude auth` successfully. | None |
| 0.2 | Create `.claude/` directory in deo-platform repo root. Write: CLAUDE.md (project memory), settings.json (permissions + hooks), 5 agent files (frontend, backend, schema, mcp, playbook), 4 command files (implement, pre-commit, test, status), 3 hook scripts (protect-files, post-edit-format, end-of-turn-validate). Commit to repo. See Section 0B for exact contents of each file. | -- | DevOps | None | Claude Code session reads CLAUDE.md automatically. `/pre-commit` command works. `/test` command works. | None |
| 0.3 | Verify protect-files.sh hook: attempt to edit a file in `supabase/migrations/` → BLOCKED. Attempt to edit `.env` → BLOCKED. Attempt to edit `packages/frontend/src/pages/` → ALLOWED. Verify post-edit-format.sh: edit a `.py` file → ruff formats it. Edit a `.tsx` file → prettier formats it. Verify end-of-turn-validate.sh: introduce a lint error → warning shown after Claude finishes. | -- | DevOps | None | All 3 hooks fire correctly. Block/allow decisions match DO NOT TOUCH list. | 0.2 |
| 0.4 | Initialize SPRINT_STATE.md with empty task table. Add reference to it in CLAUDE.md. Verify new Claude Code sessions can read sprint state. | -- | DevOps | None | New session sees sprint state. `/status` command shows empty table. | 0.2 |
| 0.5 | Verify role-appropriate access: (a) Open Claude Code as Karim in `/playbooks/` → playbook-agent available, can write `.md` files, CANNOT edit migrations or webhooks. (b) Open Claude Code as Junior → full access, all agents available. (c) Open Claude Code as Architect → schema-agent available, read-only analysis mode. | -- | DevOps | None | Each role has appropriate access. Domain experts cannot touch DO NOT TOUCH zones. | 0.2, 0.3 |
| 0.6 | Distribute Section 0C (DEO Coding 101) to each team member. Walk each person through their specific section. Verify they understand their workflow, commands, agents, and boundaries. | -- | DevOps | None | Each team member reads their section of 0C and understands their workflow. | 0.5 |

### Group 1: Foundation (Days 1-2) -- BLOCKS EVERYTHING

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 1.1 | Oncologist defines clinical data model: clinical_thread fields, medical_records.structured_data shape, recovery stages enum, triage threshold values, clinical playbook structure template | 3 | Oncologist | Karim (domain) | Document review -- JSON schema for clinical data | None |
| 1.2 | Supabase project setup: create project on Pro plan, enable PGVector extension (`create extension vector`), enable `pgcrypto` extension, configure auth providers (email/password for navigator+provider, phone OTP for patients via Twilio) | 1 | DevOps | Architect | Login works for each auth method. PGVector queries work. | None |
| 1.3 | Core schema DDL migration: `patients` (global, no practice_id), `patient_practices` (many-to-many junction: patient_id + practice_id, unique constraint), `patient_journeys` (with `last_activity_at` timestamptz, `last_activity_summary` text for heartbeat system + provider board), `gate_states`, `clinical_thread`, `encounters`, `sessions` tables with all columns, constraints, indexes. NOTE: `patients` is a global entity — the practice relationship is many-to-many via `patient_practices`. All other practice-scoped tables have a direct `practice_id` column. | 1 | Junior + Claude Code | Architect | Tables exist. Insert sample rows. FK constraints reject invalid references. Unique constraints on `gate_states(journey_id, gate)` and `patient_practices(patient_id, practice_id)`. A patient can be linked to 2 practices. `last_activity_at` and `last_activity_summary` columns exist on `patient_journeys`. | 1.1 (clinical_thread shape) |
| 1.4 | Support schema DDL migration: `medical_records`, `insurance_plans`, `spending_records`, `payments`, `payers`, `providers` tables | 1 | Junior + Claude Code | Architect | Tables exist. FK constraints work. Insert sample insurance plan linked to a patient. | 1.3 |
| 1.5 | Practice schema DDL migration: `practices`, `rooms`, `room_prompts`, `practice_members` (columns: `id`, `practice_id` FK, `user_id` referencing `auth.users`, `role` enum: navigator/provider/admin) | 1 | Junior + Claude Code | Architect | Tables exist. `practice_members` links to `auth.users`. Insert practice + room + member. | 1.3 |
| 1.6 | Workflow schema DDL migration: `approval_queue` (with `langgraph_thread_id`, `langgraph_checkpoint_id`, `rejection_reason`, `navigator_correction`, `claimed_by`, `claimed_at`), `tasks`, `timeline_events`, `agent_actions`, `messages` tables | 1 | Junior + Claude Code | Architect | Tables exist. FK constraints work. `approval_queue` has all LangGraph fields including rejection_reason, navigator_correction, claimed_by, claimed_at. | 1.3 |
| 1.7 | Memory schema DDL migration: `mem0_memories` table with PGVector index (`ivfflat`, `vector_cosine_ops`), `plaid_connections`, `payer_rules`, `access_logs` tables | 1 | Junior + Claude Code | Architect | PGVector index created. Insert a test embedding. Similarity search returns results. | 1.3 |
| 1.7a | `referral_network` table DDL: tracks provider-to-provider referral relationships. Columns: referring_provider_id, receiving_provider_id, practice_id, referral_type, notes, is_active. RLS policies scoped to practice. | 1 | Junior + Claude Code | Architect | Table exists. FK constraints work. RLS tested. | 1.4 |
| 1.7b | `patient_history` table DDL: prior surgeries, conditions, medications, allergies, family/social history. Columns: patient_id, practice_id, history_type, description, date_recorded, source, structured_data. RLS scoped to practice + patient self-access. | 1 | Junior + Claude Code | Architect | Table exists. Patient sees own history. Navigator sees practice history. Cross-practice isolation verified. | 1.3 |
| 1.7c | ~~REMOVED — Gate 0 eliminated. Clinical guidance is a parallel consultative agent, not a gate. No `clinical_decisions` table needed. Provider makes clinical decisions in-person at the practice, not in Refine.~~ | -- | -- | -- | -- | -- |
| 1.8 | RLS policies for `patients` table: (a) patients can read/update own row via `auth.uid() = id` or phone match, (b) practice members can read patients linked to their practice via `practice_members`, (c) navigators can read+write patients in their practice, (d) providers can only read patients in their practice | 1 | Junior + Claude Code | Architect | Login as each role. Verify correct data visibility. Verify cross-practice isolation. | 1.3, 1.5 |
| 1.9 | RLS policies for `patient_journeys`, `encounters`, `sessions`, `gate_states`, `clinical_thread` -- every practice-scoped table has a direct `practice_id` column. RLS policies check `practice_members.practice_id = [table].practice_id` -- no join chains. | 1 | Junior + Claude Code | Architect | Each role sees only data from their practice. Patient sees only their own journeys. | 1.8 |
| 1.10 | RLS policies for all remaining tables: `medical_records`, `insurance_plans`, `spending_records`, `payments`, `approval_queue`, `tasks`, `timeline_events`, `agent_actions`, `messages`, `mem0_memories`, `payer_rules`, `access_logs` | 1 | Junior + Claude Code | Architect | Full RLS coverage. No table is accessible without proper auth context. | 1.9 |
| 1.11 | Supabase Storage buckets: `medical-records`, `bills`, `insurance-cards`, `generated-docs`, `visit-audio`. RLS policies on each bucket matching table-level access patterns. | 1 | Junior + Claude Code | Architect | Upload a file to each bucket as navigator. Download as patient (own files only). Verify cross-practice isolation. | 1.8 |
| 1.12 | Seed data SQL: Potter practice, 3 rooms (Intake, Nurse Station, Dr. Potter Office), room prompts for each, BCBS + UHC payers, Dr. Potter provider, test navigator user, test provider user, 1 test patient with journey + gate_states + insurance_plan | 1 | Junior + Claude Code | DevOps | Run seed script. All data visible in Supabase dashboard. Login as each test user works. | 1.5, 1.8 |

### Group 2: Refine Navigator Workspace (Days 2-6) -- Hybrid Split

**Split:** The Junior builds the foundation (providers, auth, role routing) and one golden reference view (approval queue). Karim clones the golden reference pattern for all remaining views using the `frontend` agent + Claude Code. This lets Karim iterate on product vision directly without back-and-forth, while the Junior focuses on FastAPI/LangGraph/MCP (Groups 3-5).

**GOLDEN REFERENCE (Junior builds — Days 2-3):**

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 2.1 | Refine project scaffold: `create-refine-app` with `@refinedev/supabase`. Configure `supabaseClient` with project URL and anon key. Configure `authProvider` (Supabase Auth email login). Configure `dataProvider` (`@refinedev/supabase`). Configure `liveProvider` (Supabase Realtime). | 2 | Junior + Claude Code | Architect | App loads in browser. Login with test navigator email works. Supabase connection verified. | 1.2 |
| 2.2 | Role-based routing: read user role from `practice_members` table after login. Navigator role -> full menu (approvals, journeys, tasks, patients, AI feed). Provider role -> restricted menu (journeys read-only, payouts). Redirect unauthorized routes. | 2 | Junior + Claude Code | Architect | Login as navigator -> full menu visible. Login as provider -> limited menu. Direct URL to `/approvals` as provider -> redirect. | 2.1 |
| 2.3 | Approval queue list view (**GOLDEN REFERENCE for `<List>`**): `<List>` component reading from `approval_queue` table. Columns: patient name (joined), action_type, confidence_score, reasoning (truncated), deadline, status. Sortable by deadline and confidence. Filterable by status (PENDING, APPROVED, REJECTED). Color-code by urgency (deadline < 24h = red). **This is the template all other list views clone.** | 2 | Junior + Claude Code | DevOps | List renders with seed data. Sorting works on all sortable columns. Filters work. | 2.1, 1.6 |
| 2.4 | Approval queue detail + actions (**GOLDEN REFERENCE for `<Show>`**): `<Show>` page for single approval. Full reasoning, evidence JSON rendered, action payload displayed. Three buttons: Approve, Reject, Edit. `navigator_notes` text field. On Approve: update `approval_queue` row status to APPROVED, set `reviewed_by` and `reviewed_at`. Renders conditionally based on `action_payload`: standard approve/reject for single actions, `<VariantSelector>` for variant payloads (`action_payload.type === "variants"`), `<ChannelActionButton>` for channel-specific execution. (LangGraph resume integration comes in Group 3.) **This is the template all other detail views clone.** | 2 | Junior + Claude Code | DevOps | Click into approval. See full details. Click Approve -> status changes to APPROVED in Supabase. Variant payload renders cards. Channel button shows correct label. | 2.3 |
| 2.11 | Real-time subscriptions: Configure `liveProvider` subscriptions on `approval_queue`, `patient_journeys`, `tasks`, `agent_actions`, `timeline_events`. When any of these tables change, the corresponding Refine list view updates without page refresh. | 2 | Junior + Claude Code | DevOps | Change a row in Supabase dashboard -> Refine view updates within 2 seconds. Verify for each subscribed table. | 2.1 |
| 2.12 | LibreChat sidebar: iframe embedded in Refine layout (side panel that can be toggled open/closed). LibreChat URL points to VPS-hosted instance. Navigator can chat with AI while viewing structured data in Refine. | 2 | Junior + Claude Code | DevOps | Toggle sidebar -> LibreChat loads. Navigator can send a message and get a response. | 2.1, 8.2 |

**VIEW PAGES (Karim clones golden reference — Days 3-6):**

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 2.5 | Journey board list view: `<List>` reading from `patient_journeys` with nested `gate_states`. Group/filter by `current_gate`. Each row shows: patient name (joined), procedure_type, payer name (joined), current gate, days in current gate (calculated from `gate_states.entered_at`), next action (from most recent `timeline_event`). **Clone the `<List>` pattern from 2.3.** | 2 | Karim + Claude Code | DevOps | List renders grouped by gate. Days-in-gate calculation correct. | 2.3, 1.3 |
| 2.6 | Journey detail view with tabs: `<Show>` page. Tabs: Timeline (list of `timeline_events` for this journey), Encounters (list of encounters with sessions nested), Clinical (clinical_thread data + clinical agent conversation), Insurance (insurance_plan + spending_records), Gates (all 5 gate_states with status). **Clone the `<Show>` pattern from 2.4.** | 2 | Karim + Claude Code | DevOps | All tabs load correct related data from seed. Tab switching works. | 2.5 |
| 2.7 | Task queue list view: `<List>` from `tasks` table. Columns: title, task_type, priority, status, assigned_to, deadline. Sortable by priority and deadline. Filterable by status and task_type. **Clone the `<List>` pattern from 2.3.** | 2 | Karim + Claude Code | DevOps | List renders. Sorting and filters work. | 2.3, 1.6 |
| 2.8 | Patient list + detail view: List shows all patients in practice. Detail `<Show>` page with tabs: Info (patient fields), Journeys (linked journeys), Messages (SMS conversation), Insurance (plans), Spending (spending_records). **Clone `<List>` from 2.3 and `<Show>` from 2.4.** | 2 | Karim + Claude Code | DevOps | List + detail render with seed data. All tabs load related data. | 2.3, 1.3 |
| 2.9 | AI activity feed list view: `<List>` from `agent_actions` table. Columns: timestamp, agent_type, action_type, patient name (joined), confidence_score, routing_decision, execution_status. Filterable by agent_type and confidence_score range. **Clone the `<List>` pattern from 2.3.** | 2 | Karim + Claude Code | DevOps | List renders. Filters work. | 2.3, 1.6 |
| 2.10 | Provider read-only journey grid: Same data as 2.5 but with color-coded gate indicators (green = COMPLETED, yellow = IN_PROGRESS, red = BLOCKED/FAILED, gray = NOT_STARTED). **Last-activity line** under each gate showing `last_activity_summary` + `last_activity_at` from `patient_journeys` (e.g., "Last: Follow-up call to BCBS, Tuesday 9:15 AM"). **Stalled badge** appears when `last_activity_at` > 72h ago. No edit actions. Only visible to provider role. | 2 | Karim + Claude Code | DevOps | Login as provider -> sees grid. Gate colors correct. Last-activity line shows under each gate. Seed a journey with `last_activity_at` > 72h -> stalled badge appears. No edit buttons visible. | 2.2, 2.5 |
| 2.13 | `<SuggestedAction>` component: Inline suggested next action on journey detail page (task 2.6). Queries latest PENDING approval for the current journey from `approval_queue`. Renders muted/grey card with one-line description, "Accept" button (calls `POST /ai/resume`), "Edit" link (expands payload), "Dismiss" link (rejects). Auto-refreshes via Supabase Realtime. **Clone the approve/reject pattern from 2.4.** | 2 | Karim + Claude Code | DevOps | Seed a PENDING approval for a journey. Navigate to journey detail. Suggested action card appears inline. Accept -> status changes. Dismiss -> status changes to REJECTED. | 2.6, 2.4 |
| 2.14 | `<VariantSelector>` component: Card-based variant selection rendered when `approval_queue.action_payload.type === "variants"`. Each variant rendered as a selectable card with label + description. Radio-style selection with separate "Confirm" button (prevents accidental selection). On confirm: calls `POST /ai/resume` with `selected_variant` in request body. Falls back to standard approve/reject when payload type is not "variants". | 2 | Karim + Claude Code | DevOps | Seed an approval with variant payload. Component renders cards. Select variant + confirm -> resume called with correct `selected_variant`. Non-variant payload renders standard view. | 2.4 |
| 2.15 | `<ChannelActionButton>` component: Channel-specific execution button. Reads `execution_channel` from `approval_queue.action_payload`. Maps to button label + icon: voice="Make a Call" (phone icon), fax="Send a Fax" (fax icon), sms="Send SMS" (chat icon), browser="Submit on Portal" (globe icon), email="Send Email" (envelope icon), internal="Execute" (default). Shows spinner after click. Error state reverts to PENDING with toast. | 2 | Karim + Claude Code | DevOps | Seed approvals with different `execution_channel` values. Each renders correct label + icon. Click -> spinner shows. | 2.4 |
| 2.16 | Approval queue claiming: Click unclaimed PENDING approval to claim it (sets `claimed_by` = current user, `claimed_at` = now via Supabase update). Show claimed-by avatar/name badge on each row. "My Claims" toggle filter shows only items claimed by current navigator. Already-claimed items show "Claimed by [name]" indicator. Supabase Realtime updates claim status across all navigator sessions instantly. | 2 | Karim + Claude Code | DevOps | Click unclaimed approval -> `claimed_by` set. Badge shows. Other browser sees claim update in <2s. "My Claims" filter works. | 2.3, 2.4 |
| 2.17 | Task queue self-assignment: Click unassigned task to self-assign (`assigned_to` = current user). Show assigned-to badge on each row. "My Tasks" toggle filter shows only tasks assigned to current navigator. **Clone the claiming pattern from 2.16.** | 2 | Karim + Claude Code | DevOps | Click unassigned task -> `assigned_to` set. Badge shows. Filter works. | 2.7, 2.16 |

### Group 3: FastAPI + LangGraph (Days 2-5) -- Architect Designs

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 3.1 | FastAPI project scaffold: Dockerfile, `asyncpg` connection pool to Supabase Postgres using `deo_api` role (bypasses RLS, no superuser), health check endpoint at `/health`, CORS configuration for Refine + patient pages origins, environment variable loading from `.env`. `SUPABASE_SERVICE_ROLE_KEY` loaded for Storage/Auth admin only. | 1 | Junior + Claude Code | Architect | `docker build` succeeds. `/health` returns 200. DB query returns data. | 1.2 |
| 3.2 | LangGraph journey workflow skeleton: Define the 5-gate graph with `StateGraph`. State schema includes: `journey_id`, `patient_id`, `current_gate`, `gate_results` dict, `confidence_scores` dict. Nodes: `check_eligibility`, `authorize`, `schedule`, `calculate_responsibility`, `settle`. Edges: conditional transitions based on gate completion. Workflow starts at Gate 1 (Eligibility). Compile the graph. Clinical guidance is a separate parallel agent (Group 4), not a gate in this graph. | 1 | Architect designs | Architect self-reviews | Graph compiles. Walking through nodes manually produces correct state transitions. Gate 1 -> Gate 2 -> ... -> Gate 5. | 3.1 |
| 3.3 | LangGraph checkpoint persistence: Configure `PostgresSaver` (from `langgraph-checkpoint-postgres`) pointing to Supabase Postgres. Verify checkpoint tables auto-created. Test: start a workflow, pause it, restart FastAPI container, verify workflow state survives. | 1 | Junior + Claude Code | Architect | Workflow pauses. Container restarts. Workflow resumes from checkpoint. No data loss. | 3.2 |
| 3.4 | Gate 1 (Eligibility) subgraph: Node dispatches voice agent or browser agent (mocked for now). On success: updates `gate_states` row to `COMPLETED`, creates `timeline_event`, transitions to Gate 2. On failure: updates gate to `BLOCKED`, creates task for navigator. | 1 | Junior + Claude Code | Architect | Mock success -> gate transitions NOT_STARTED -> IN_PROGRESS -> COMPLETED. Mock failure -> gate goes to BLOCKED, task created. | 3.2 |
| 3.5 | Gate 2 (Authorization) subgraph with interrupt: Node drafts auth package (mocked). Confidence = LOW. Calls `interrupt()`. Creates `approval_queue` row with `langgraph_thread_id` and `langgraph_checkpoint_id`. Workflow pauses. On `resume()` with approval: submits auth (mocked), starts 3-day follow-up timer. On `resume()` with rejection: creates task for navigator. | 1 | Junior + Claude Code | Architect | `interrupt()` pauses workflow. `approval_queue` row created with correct LangGraph IDs. `resume()` with APPROVED -> workflow continues. `resume()` with REJECTED -> task created. | 3.2 |
| 3.6 | Gate 3 (Scheduling) subgraph: Node dispatches voice agent to call facility (mocked). On success: updates `surgery_date` on `patient_journeys`, updates gate to COMPLETED. On failure: creates task for navigator with partial info. | 1 | Junior + Claude Code | Architect | Mock success -> `surgery_date` populated, gate COMPLETED. | 3.2 |
| 3.7 | Gate 4 (Patient Responsibility) subgraph: Node reads `insurance_plans` data, calculates OOP estimate based on deductible status + coinsurance rate, sends estimate to patient via Twilio SMS (mocked). Updates gate to COMPLETED. | 1 | Junior + Claude Code | Architect | OOP estimate calculated correctly from plan data. SMS send called (mocked). Gate COMPLETED. | 3.2 |
| 3.8 | Gate 5 (Settlement) subgraph: Node creates Stripe Payment Link (mocked), sends via SMS (mocked). Waits for payment webhook. On payment received: updates `payments` table, calculates DEO fee, triggers provider payout (mocked), updates gate to COMPLETED. On dispute: `interrupt()` -> navigator. | 1 | Junior + Claude Code | Architect | Payment link created (mocked). Payment webhook -> gate COMPLETED, fee calculated correctly. Dispute -> `interrupt()`. | 3.2 |
| 3.9 | Approval resume endpoint: `POST /api/approvals/{id}/resolve` receives `{action: "approve"|"reject"|"edit", navigator_notes: "...", edited_payload: {...}}` from Refine. Updates `approval_queue` row. Calls `LangGraph.resume()` with the `langgraph_thread_id` and `langgraph_checkpoint_id` from the approval row. Returns 200. | 1 | Junior + Claude Code | Architect | Call endpoint with `approve` -> `approval_queue` updated, LangGraph workflow resumes. Call with `reject` -> workflow terminates gracefully. | 3.5, 2.4 |
| 3.10 | Confidence routing utility: Function that takes an `action_type` and `confidence_score`, returns routing decision. `SUBMIT_AUTH`/`SEND_APPEAL`/`CLINICAL_ESCALATION`/`INITIATE_PAYMENT` always return `INTERRUPT`. Score >= 0.85 returns `AUTO_EXECUTE`. Score >= 0.50 returns `FLAG_FOR_REVIEW`. Score < 0.50 returns `INTERRUPT`. | 1 | Junior + Claude Code | Architect | Unit tests for each confidence level and each always-interrupt action type. | 3.2 |
| 3.11 | Scheduled workflow nodes: Scheduled tasks run in a dedicated worker container (not the FastAPI web process). Uses PostgreSQL advisory locks to prevent duplicate execution. Tasks: (a) auth follow-up check every hour (gates IN_PROGRESS > 3 business days), (b) stuck gate detector every hour (gates > 7 days), (c) weekly patient digest SMS (Monday 9 AM CT), (d) Plaid transaction sync (daily 2 AM UTC), (e) checkpoint cleanup (weekly, prune > 90 days), (f) stale claim expiry every 10 min (clear `claimed_by`/`claimed_at` on `approval_queue` rows where `claimed_at` > 30 min ago and status = PENDING), **(g) heartbeat monitor every hour (query journeys where `last_activity_at` < 48h, select template from `patient/status_updates.md` by gate × days-in-gate, dispatch Patient SMS Agent, update `last_activity_at` + `last_activity_summary`)**, **(h) stalled indicator every hour (query journeys where `last_activity_at` < 72h, set stalled flag for provider board)**. Each task acquires an advisory lock before executing. | 1 | Junior + Claude Code | Architect | Seed a journey with gate stuck for 8 days. Run scheduler. Verify follow-up action triggered. Verify advisory lock prevents duplicate execution when two worker instances run. Seed a stale claim (>30 min). Run expiry task. Verify claim cleared. **Seed a journey with `last_activity_at` > 48h. Run heartbeat monitor. Verify SMS sent and `last_activity_at` updated. Seed journey > 72h. Verify stalled indicator set.** | 3.2 |

### Group 4: AI Agents (Days 4-7) -- Architect Reviews

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 4.1 | mem0 integration: Configure mem0 with PGVector backend pointing to Supabase Postgres. Patient memory scoping: all mem0 operations include `user_id=patient_id` metadata. Write methods: `add_memory(patient_id, text)`. Read methods: `search_memory(patient_id, query, limit)`. Verify patient isolation. | 1 | Junior + Claude Code | Architect | Write memory for Patient A. Search for Patient A -> found. Search for Patient B -> empty. | 1.7, 3.1 |
| 4.2 | Patient SMS agent core: Twilio webhook at `POST /webhooks/twilio/sms` receives inbound SMS. Validates Twilio signature. Looks up patient by phone number in `patients` table. Reads mem0 memory + structured data (insurance, journey, gates). Sends to Claude with system prompt from `patient/admin_qa.md` playbook. Stores message pair (inbound + outbound) in `messages` table. Responds via Twilio. | 1 | Junior + Claude Code | Architect | Send test SMS "hello" -> get response. Send "what's my deductible?" -> get answer from insurance_plans data. Messages stored in DB. | 4.1, 3.1 |
| 4.3 | Patient agent admin Q&A: Agent answers deductible, auth status, scheduling, and OOP questions by querying structured Supabase data (insurance_plans, gate_states, patient_journeys). Prompt template injects current journey state and insurance data. | 1 | Junior + Claude Code | Architect | "What's my deductible?" -> correct answer from insurance_plans.deductible_total and deductible_met. "When is my surgery?" -> correct surgery_date from patient_journeys. | 4.2 |
| 4.4 | Clinical agent (standalone, parallel to admin pipeline): Two modes of operation: **(a) Reactive** — patient texts a clinical question, agent answers using assembled medical_records + clinical_thread + clinical_qa.md playbook. **(b) Proactive (playbook-driven triggers)** — playbooks define trigger rules: "if gate X completes, send message Y" / "if surgery_date is N days away, send pre-op education" / "if post-op day N, check in about recovery milestone Z" / "if patient reports symptom X AND condition Y, send message Z." The clinical agent evaluates these rules on gate transitions, timeline events, and scheduled checks, then sends proactive SMS when conditions match. Safety rails: emergency symptoms (chest pain, difficulty breathing, high fever) ALWAYS escalate to navigator via task creation. All clinical responses include disclaimer. Conservative thresholds defined by oncologist in playbooks. **This agent never gates the admin pipeline — it runs alongside it.** | 1 | Junior + Claude Code | Architect + Oncologist | Reactive: "Is this swelling normal?" -> conservative answer with disclaimer. "I'm having chest pain" -> immediate escalation, told to call 911. Proactive: Set surgery_date 7 days from now -> pre-op education SMS sent automatically. Complete Gate 2 (auth approved) -> "Great news, your insurance approved the procedure" SMS sent. Post-op day 3 -> "How are you feeling? Any concerns about your drains?" SMS sent. | 4.2 |
| 4.5 | Voice AI agent framework: Twilio SIP trunk integration for outbound calls. Playbook `.md` file loaded at runtime and injected as system prompt. Call state machine: dial -> IVR navigation (DTMF) -> hold -> speak to human -> capture data -> hang up. Outcome recorded in `agent_actions` + `timeline_events`. | 1 | Junior + Claude Code | Architect | Place test call to a test number. Navigate a mock IVR (press 1, press 2). Record outcome in DB. | 3.1 |
| 4.6 | Voice AI BCBS eligibility playbook execution: Load `voice/bcbs_tx_eligibility.md`. Execute IVR path [1, 3, 2]. Capture: in_network_status, deductible_remaining, coinsurance_rate, prior_auth_required. On success: update `gate_states` for Gate 1. On failure: create task for navigator. | 1 | Junior + Claude Code | Architect | Call executes with playbook data. Data captured -> insurance_plans updated, gate_states updated. | 4.5, 3.4 |
| 4.7 | Browser agent framework: Playwright headless browser running inside FastAPI Docker container. Playbook `.md` file defines step-by-step portal navigation. Login with stored credentials. Navigate pages. Capture data from specific page elements. Screenshot on failure. | 1 | Junior + Claude Code | Architect | Log into a test web page. Navigate to a specific page. Capture text from a specific element. Verify captured text matches expected. | 3.1 |
| 4.8 | Browser agent Availity eligibility: Load `browser/availity_eligibility.md`. Login to Availity sandbox. Navigate to eligibility check. Enter member_id + date_of_birth + provider_npi. Capture eligibility result. Update `gate_states` for Gate 1. | 1 | Junior + Claude Code | Architect | Eligibility data captured from Availity sandbox. gate_states updated. | 4.7 |
| 4.9 | Insurance card OCR: Endpoint at `POST /api/ocr/insurance-card` receives image (from Supabase Storage URL or direct upload). Claude Vision extracts: member_id, group_number, plan_type, payer_name, subscriber_name. Returns structured JSON. On success: creates/updates `insurance_plans` row. | 1 | Junior + Claude Code | Architect | Upload test insurance card image. Verify extracted fields match card. insurance_plans row created. | 3.1 |
| 4.10 | Bill verification engine: Endpoint receives bill image URL. Claude Vision extracts: provider, date, CPT codes, charges, patient responsibility, payer payments. Cross-references against: (a) encounter CPT codes, (b) insurance_plans allowed amounts, (c) previous EOBs. Flags: overcharges, duplicates, unbundling errors, balance billing. Returns structured discrepancy report. | 1 | Junior + Claude Code | Architect | Upload test bill image. Verify correct extraction. Insert a known overcharge -> verify flagged. | 3.1 |
| 4.11 | Fax Agent: Inbound fax processing via Twilio Fax/eFax webhook at `POST /webhooks/fax`. Downloads PDF, uploads to Supabase Storage, Claude Vision classifies document type (auth decision, medical records, denial letter, unknown). Routes: auth decision -> update gate_states; records -> process into medical_records; denial -> trigger appeal in LangGraph; unknown -> create task for navigator. Logs to agent_actions + timeline_events. Outbound fax: generates cover sheet + document, sends via Twilio Fax API, tracks delivery. | 1 | Junior + Claude Code | Architect | Receive test fax -> classified correctly, stored in Storage, routed to correct handler. Send test fax -> delivered, logged. | 3.1 |
| 4.12 | Email Agent: Inbound email processing via SendGrid Inbound Parse webhook at `POST /webhooks/email`. Parses sender, subject, body, attachments. Claude classifies and extracts: appointment confirmation -> update scheduling; referral letter -> medical_records; payer communication -> route to gate; unknown -> task for navigator. Attachments stored in Supabase Storage. Outbound email: compose from template + patient data, send via SendGrid/SES, track delivery/bounce. | 1 | Junior + Claude Code | Architect | Receive test email -> classified correctly, attachments stored, routed. Send test email -> delivered, logged. | 3.1 |

### Group 5: MCP Servers (Days 5-7)

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 5.1 | MCP server framework: Base class with Supabase connection (asyncpg, deo_api role). MCP tool registration pattern. Each tool is a Python async function that queries Supabase and returns structured data. Framework for stdio transport (LibreChat) and direct Python calls (internal agents). | 1 | Junior + Claude Code | Architect | Framework compiles. Register a test tool. Call it. Get expected result. | 3.1 |
| 5.2 | deo-patient MCP server: Tools: `get_patient(patient_id)`, `search_patients(query)`, `get_journey(journey_id)`, `list_journeys(patient_id)`, `get_encounters(journey_id)`, `get_sessions(encounter_id)`, `get_insurance(patient_id)`. Each returns structured data from Supabase. | 1 | Junior + Claude Code | Architect | Each tool returns correct data from seed. `search_patients("Potter")` returns test patient linked to Potter practice. | 5.1 |
| 5.3 | deo-payer MCP server: Tools: `get_payer_rules(payer_id, procedure_type)`, `get_playbook(playbook_name)` (reads `.md` file from `playbooks/` directory), `get_auth_requirements(payer_id, cpt_codes)`. | 1 | Junior + Claude Code | Architect (reviews first 2 MCP servers to set pattern) | `get_playbook("voice/bcbs_tx_eligibility")` returns file contents. `get_payer_rules` returns structured rules from `payer_rules` table. | 5.1 |
| 5.4 | deo-auth MCP server: Tools: `get_auth_status(journey_id)`, `draft_auth_package(journey_id)`, `check_auth_deadline(journey_id)`. Follows pattern from 5.2/5.3. | 2 | Junior + Claude Code | DevOps | Each tool returns correct data. Pattern matches 5.2/5.3. | 5.1 |
| 5.5 | deo-clinical MCP server: Tools: `get_medical_records(patient_id)`, `get_clinical_thread(journey_id)`, `get_recovery_stage(journey_id)`, `search_clinical_history(patient_id, query)`. | 2 | Junior + Claude Code | DevOps | Each tool returns correct data. Pattern matches. | 5.1 |
| 5.6 | deo-approval MCP server: Tools: `list_pending_approvals(practice_id)`, `approve_action(approval_id, notes)`, `reject_action(approval_id, notes)`, `get_approval_detail(approval_id)`. | 2 | Junior + Claude Code | DevOps | Each tool returns correct data. Pattern matches. | 5.1 |
| 5.7 | deo-tasks MCP server: Tools: `list_tasks(filters)`, `create_task(journey_id, title, type, priority)`, `complete_task(task_id, notes)`, `get_task_detail(task_id)`. | 2 | Junior + Claude Code | DevOps | Each tool returns correct data. Pattern matches. | 5.1 |
| 5.8 | deo-billing MCP server: Tools: `verify_bill(bill_image_url, journey_id)`, `get_spending_summary(patient_id)`, `get_hsa_eligible(patient_id)`, `create_payment_link(journey_id, amount)`, `get_payment_status(journey_id)`. | 2 | Junior + Claude Code | DevOps | Each tool returns correct data. Pattern matches. | 5.1 |
| 5.9 | LibreChat MCP connection: Configure LibreChat to connect to all 7 MCP servers. Test: navigator asks "What's the auth status for the test patient?" in LibreChat -> LibreChat calls deo-patient and deo-auth MCP tools -> returns correct answer. | 1 | Junior + Claude Code | Architect | Navigator query in LibreChat -> correct data returned from Supabase via MCP tools. | 5.2-5.8, 8.2 |

### Group 6: External Integrations (Days 6-8)

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 6.1 | Twilio SMS webhook handler: `POST /webhooks/twilio/sms`. Validate Twilio request signature (reject forged webhooks). Extract `From` phone, `Body` text, `MediaUrl` (if image attached). Route to patient agent (4.2). Return TwiML response. Handle rate limiting (30 messages/hour per phone). | 1 | Junior + Claude Code | Architect | Send SMS to Twilio number -> FastAPI receives, validates signature, routes to agent, responds. Forged request -> 403. | 4.2 |
| 6.2 | Stripe Connect provider onboarding: Create Connected Account for Potter Plastic Surgery. Store `stripe_connected_account_id` on `practices` table. Generate onboarding link for Potter to complete KYC. **Start this on Day 1 -- KYC verification takes 1-3 business days.** | 1 | Junior + Claude Code | Architect | Connected account created in Stripe test mode. Onboarding link generated. After KYC: test payout works. | 3.1 |
| 6.3 | Stripe Payment Link creation: Given a `journey_id` and `amount`, create a Stripe Payment Link with the connected account as the destination. Link uses ACH payment method. Application fee = 2% of amount. Store `stripe_payment_link_id` on `payments` row. Send link to patient via Twilio SMS. Fallback: if Payment Links don't support the required Connect fee flow, use Stripe Checkout Sessions or PaymentIntents with `application_fee_amount`. The webhook handler already handles both event types. | 1 | Junior + Claude Code | Architect | Payment link created. Link is accessible in browser. Payment link ID stored in DB. SMS sent with link. | 6.2, 3.8 |
| 6.4 | Stripe payment webhook handler: `POST /webhooks/stripe`. Validate Stripe signature. On `payment_intent.succeeded`: update `payments` row (status = completed, provider_payout calculated). Create `timeline_event`. Trigger LangGraph Gate 5 completion. On `payment_intent.payment_failed`: update payments row, notify navigator. Idempotency: check if already processed by `stripe_payment_intent_id`. | 1 | Junior + Claude Code | Architect | Simulate payment success via Stripe CLI -> `payments` row updated, gate advances. Simulate failure -> navigator notified. Send same webhook twice -> no duplicate processing. | 6.3 |
| 6.5 | Plaid Link integration: Endpoint to create Plaid Link token (`POST /api/plaid/link-token`). Endpoint to exchange public token for access token (`POST /api/plaid/exchange`). Store access token in `plaid_connections` table. Patient links bank via web page. | 1 | Junior + Claude Code | Architect | Patient opens Plaid Link in sandbox mode. Links test bank. Access token stored. | 3.1 |
| 6.6 | Plaid transaction sync: Background task runs daily. For each active `plaid_connections` row, call Plaid transactions sync. Filter for healthcare MCC codes (8011-8099 medical, 5912 pharmacy). Create `spending_records` rows. Update `insurance_plans.oop_spent`. Optionally send SMS notification to patient. | 1 | Junior + Claude Code | Architect | Run sync on Plaid sandbox. Healthcare transactions detected. `spending_records` created. `oop_spent` updated. | 6.5 |
| 6.7 | Wallet pass generation: Apple Wallet (`.pkpass`) and Google Wallet pass with embedded `wallet_pass_token` matching `patients.wallet_pass_token`. Pass contains patient name and a unique token. Endpoint to generate and serve pass file. SMS with download link sent during onboarding. | 2 | Junior + Claude Code | DevOps | Generate pass. Download via link. Verify token matches patient record. | 3.1 |

### Group 7: Patient Web Pages (Days 7-9) -- Pattern Following

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 7.1 | Next.js project scaffold on Vercel: Create Next.js app in `packages/patient-pages`. Configure Supabase client (anon key for public data, token-based auth for patient data). All pages use URL token for authentication (`patients.auth_token`). Token security: 256-bit entropy (gen_random_bytes(32), URL-safe base64, 43 chars). Rate limit: 30 req/min per IP per token. Headers: `Referrer-Policy: no-referrer`, `Cache-Control: no-store`. Token rotation on password reset or navigator action. | 2 | Junior + Claude Code | DevOps | Deploys to Vercel. Loads in browser. Token validation works. Rate limit returns 429 after 30 req/min. Security headers present. | None |
| 7.2 | Journey status page (`/j/[token]`): Visual pipeline showing 5 gates with status indicators (green/yellow/red/gray). Current gate highlighted. Clinical thread shown as a parallel sidebar (recent clinical agent messages, upcoming proactive messages). Plain English descriptions ("Your insurance has been verified", "We're waiting for authorization from BCBS"). Next expected action and timeline. | 2 | Junior + Claude Code | DevOps | Page loads with test token. Gates display correct status from seed data. Clinical thread sidebar shows messages. | 7.1 |
| 7.3 | Bill verification results page (`/bill/[token]`): Shows extracted bill data, any flagged discrepancies (highlighted in red), plain English explanation of each line item, recommended action ("This charge appears correct" or "We found an overcharge of $XX"). | 2 | Junior + Claude Code | DevOps | Page loads. Bill data renders correctly. Discrepancies highlighted. | 7.1 |
| 7.4 | Payment page (`/pay/[token]`): Shows verified amount, DEO's explanation of what is being paid, and either a Stripe Payment Link redirect or embedded Stripe payment element. Confirmation after payment. | 2 | Junior + Claude Code | DevOps | Page loads. Payment link works in Stripe test mode. | 7.1, 6.3 |
| 7.5 | Consent form page (`/consent/[token]`): Digital consent form for DEO representation. Patient reads terms, signs (typed name + checkbox), submits. Consent status stored on `patients` table. | 2 | Junior + Claude Code | DevOps | Form submits. Consent stored in DB. Page shows "already signed" on revisit. | 7.1 |
| 7.6 | Visit summary page (`/summary/[token]`): Displays encounter summary from ambient capture (structured JSON rendered as readable sections: what was discussed, decisions made, follow-ups, clinical thread updates). | 2 | Junior + Claude Code | DevOps | Page loads. Summary renders correctly from seed encounter data. | 7.1 |
| 7.7 | NFC session view (`/session/[token]?room=[id]`): On load: verify `wallet_pass_token`, look up room by ID, look up room prompt, create new `sessions` row linked to current encounter (or create new encounter if none today). Load patient data per room prompt configuration. Display room-specific data surface. Show data from prior sessions in this encounter (DAG flow). | 2 | Junior + Claude Code | DevOps | Navigate to URL with valid token + room ID. Session created in DB. Room-specific data displays. Prior session data visible. | 7.1, 1.5 |

### Group 8: DevOps Infrastructure + Safety Rails (Days 1-3, 9-10)

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 8.1 | VPS setup: Provision server (Hetzner, Railway, or Render). Install Docker + Docker Compose. Configure domain (api.deo.health or similar). SSL via Let's Encrypt or provider-managed. SSH key access for team. Firewall: only 80/443 open. | -- | DevOps | Architect | SSH works. Docker runs. HTTPS works on domain. | None |
| 8.2 | Docker Compose: 3 containers -- FastAPI (web API, Dockerfile in `packages/backend/`), Worker (scheduled tasks with advisory locks, same Dockerfile with `CMD ["python", "-m", "app.worker"]`), and LibreChat (official image, navigator AI chat). Health checks on all three. Auto-restart on failure (`restart: unless-stopped`). Shared network for inter-container communication. Volume mounts for persistent data. Environment variables via `.env` file (not committed to git). | -- | DevOps | Architect | `docker-compose up` -> all 3 services healthy. `docker-compose ps` shows running. Kill FastAPI -> auto-restarts. Kill Worker -> auto-restarts. | 8.1 |
| 8.3 | GitHub repo setup: Create `deo-platform` monorepo. Initialize with monorepo structure (see Section 4). Branch protection on `main`: require 1 approval, require CI pass, no direct pushes. Create CODEOWNERS file. | -- | DevOps | Architect | PR to main requires approval. Direct push to main rejected. CODEOWNERS routes correctly. | None |
| 8.4 | GitHub Actions CI: Implement the CI pipeline (lint, type-check, build, test, secret scan, auto-label, RLS regression, schema drift, security suite). See Section 4 for details. CI checks 8-10 added after dependencies are ready. | -- | DevOps | Architect | PR triggers CI. All 10 checks run. PR with lint error -> CI fails, merge blocked. Tier-1 PR without security-suite -> blocked. | 8.3 |
| 8.5 | Auto-labeling: Implement PR auto-labeling based on changed files (schema, agent, workflow, mcp, webhook, refine-view, patient-page, playbook). | -- | DevOps | -- | PR with schema change gets "schema" label. PR with playbook change gets "playbook" label. | 8.4 |
| 8.6 | Supabase CLI setup: Install Supabase CLI. Link to project. Configure local dev environment (`supabase start`). Set up migrations workflow (`supabase migration new`, `supabase db push`). Document: how to create a migration, how to apply it, how to roll back. | -- | DevOps | Architect | `supabase db push` applies migrations to remote project. `supabase migration new` creates a new migration file. | 1.2 |
| 8.7 | Deployment pipeline: Implement the deploy workflow (see Section 4). Push to main -> FastAPI + LibreChat redeploy on VPS, Refine + patient pages redeploy on Vercel, migrations applied to Supabase. | -- | DevOps | Architect | Merge PR to main -> all 4 deployments execute. Verify new code is live. | 8.2, 8.4 |
| 8.8 | Monitoring: Sentry integration in FastAPI (error tracking + alerting). Sentry integration in Refine (frontend errors). Docker health check monitoring (alert if container unhealthy for > 5 minutes). Uptime check on `/health` endpoint. | -- | DevOps | -- | Throw an exception in FastAPI -> Sentry alert received. Container goes unhealthy -> alert received. | 8.2 |
| 8.9 | RLS regression test suite: `test_rls.py` that creates test users (patient, navigator, provider across 2 practices) against `supabase start` local instance. Battery of queries per table: assert allowed/denied outcomes for each role. Verify no table has RLS disabled unless in `private` schema. Runs as CI check #8 on every PR. | 1 | Junior + Claude Code | Architect | Run suite -> all assertions pass. Intentionally break an RLS policy -> test fails. Add table without RLS -> test fails (deny-by-default check). | 1.8, 1.9, 1.10 |
| 8.10 | Schema drift CI check: `supabase db diff` must return empty on every PR. If any schema change was made outside of `/supabase/migrations/` (e.g., via dashboard clicking), CI fails. Add to CI pipeline as check #9. | -- | DevOps | Architect | Make a schema change via migration -> CI passes. Make a schema change via dashboard -> CI fails. | 8.6 |
| 8.11 | Integration smoke test suite: 6 smoke tests (Twilio sig verify, Stripe idempotency, patient token auth, approval resume flow, RLS 2-practice isolation, fax/email webhook routing). Runs against Supabase local + Stripe CLI + Twilio test credentials. Runs on every merge to main + nightly. | 1 | Junior + Claude Code | Architect | All 6 smoke tests pass against test infrastructure. Intentionally break a signature -> test fails. | 3.1, 6.1, 6.4 |
| 8.12 | PR template + Tier-1 checklist: Create `.github/pull_request_template.md` with the Tier-1 security checklist (RLS, tokens, webhooks, payments, auth, schema drift). For PRs with Tier-1 labels, CI verifies the checklist is not empty. | -- | DevOps | -- | Open PR with Tier-1 label and empty checklist -> CI warns. Fill checklist -> CI passes. | 8.3 |
| 8.13 | Staging environment: Create Supabase branch for staging (`supabase branches create staging`). Configure Docker Compose staging profile. CI deploys to staging on merge to main. Prod deploy requires manual approval or tagged release. | -- | DevOps | Architect | `docker-compose --profile staging up` works. Staging branch has separate data from prod. | 8.1, 8.6 |

### Group 9: Playbooks + Domain Content (Days 1-10) -- No Code Review

| # | Task | Tier | Owner | Reviewer | Test | Depends On |
|---|------|------|-------|----------|------|-----------|
| 9.1 | Voice playbook: `voice/bcbs_tx_eligibility.md` -- BCBS Texas member services phone number, IVR path (1->3->2), required info (member_id, DOB, NPI, CPT codes), data to capture (in_network_status, deductible_remaining, coinsurance_rate, prior_auth_required, auth_phone_number), success criteria, failure protocol, hold time limits | 3 | Karim | -- | Karim calls BCBS and validates the IVR path matches | None |
| 9.2 | Voice playbook: `voice/uhc_eligibility.md` -- same structure as 9.1 for UHC | 3 | Karim | -- | Karim calls UHC and validates | None |
| 9.3 | Voice playbooks: `voice/bcbs_tx_auth_status.md`, `voice/uhc_auth_status.md` | 3 | Karim | -- | -- | None |
| 9.4 | Voice playbook: `voice/facility_scheduling.md` -- Red Bud Surgery Center direct dial, scheduling script, data to capture (available dates, OR time, pre-op requirements) | 3 | Karim | -- | -- | None |
| 9.5 | Browser playbooks: `browser/availity_eligibility.md`, `browser/availity_auth_submission.md` -- step-by-step portal navigation, page URLs, form fields, data to capture, screenshot points | 3 | Karim | -- | -- | None |
| 9.6 | Browser playbooks: `browser/uhc_portal_eligibility.md`, `browser/uhc_portal_auth.md` | 3 | Karim | -- | -- | None |
| 9.7 | Patient playbook: `patient/admin_qa.md` -- system prompt for patient SMS agent when handling administrative questions. Defines tone (warm, clear, no jargon), data sources to query, response format, escalation triggers, example Q&A pairs | 3 | Karim | -- | -- | None |
| 9.8 | Patient playbook: `patient/clinical_qa.md` -- system prompt for clinical questions. Safety rails: emergency symptoms list, mandatory escalation triggers, disclaimer text, conservative answer thresholds. **Oncologist writes this with clinical accuracy.** | 3 | Oncologist | Karim (domain) | Clinical accuracy review | None |
| 9.9 | Clinical playbook: `clinical/surgical_options.md` -- DIEP flap vs implant vs fat transfer. Pros, cons, recovery timeline, outcomes by anatomy/BMI/radiation history. Personalization hooks for the AI. | 3 | Oncologist | -- | Clinical accuracy | None |
| 9.10 | Clinical playbooks: `clinical/recovery_guide.md` (week-by-week timeline, what is normal, when to call), `clinical/pre_op_education.md` (labs, medications to stop, what to bring, day-of expectations) | 3 | Oncologist | -- | -- | None |
| 9.11 | Clinical playbook: `clinical/post_op_triage.md` -- symptom checker logic. For each symptom (fever, swelling, redness, pain, drainage changes): severity thresholds, immediate escalation criteria (e.g., fever > 101.5F -> call office, chest pain -> call 911), conservative response templates | 3 | Oncologist | -- | -- | None |
| 9.12 | Clinical playbook: `clinical/drain_management.md` -- output tracking guidance, color/consistency interpretation, when to call, removal criteria | 3 | Oncologist | -- | -- | None |
| 9.13 | Payer rules: `payer_rules/bcbs_texas.md` -- auth requirements for DIEP (CPT 19364, 38999), required documentation (letter of medical necessity, path report, imaging), phone numbers, fax numbers, portal URLs, typical turnaround times, appeal deadlines, WHCRA citation | 3 | Karim | -- | -- | None |
| 9.14 | Payer rules: `payer_rules/uhc.md` -- same structure as 9.13 for UHC | 3 | Karim | -- | -- | None |
| 9.15 | Navigator SOP: `ops/navigator_sop.md` -- Soft patient ownership rules (e.g., "Mariam owns BCBS patients, Sarah owns UHC patients"), claim-before-work protocol, handoff procedure when unavailable, stale claim behavior (auto-releases after 30 min), escalation path for overload, daily standup checklist, shift start/end procedures. This is an **operational document**, not code — the claiming model enforces nothing, SOP enforces discipline. | 3 | Karim | -- | Team reads and confirms clarity | None |
| 9.16 | Heartbeat playbook: `patient/status_updates.md` -- **Heartbeat messages for every silent gap in the 5-gate journey.** Keyed to `gate × days-in-gate`. Each template has variable placeholders (`[PAYER]`, `[DATE]`, `[FACILITY]`, `[AMOUNT]`, `[CURRENT_STEP]`). The scheduled worker (task 3.11g) reads this file hourly and dispatches Patient SMS Agent. **Full template structure:** Gate 1 (Eligibility): Day 0 welcome + "verifying your insurance with [PAYER]", Day 1 "still waiting on [PAYER]", Day 2 "Day 2: still verifying, we follow up daily", Day 3+ escalation "calling [PAYER] directly today." Gate 2 (Authorization): Day 0 "auth submitted to [PAYER], typical 5-7 business days", Day 2 "auth is with [PAYER], next follow-up [DAY]", Day 5 "called [PAYER] today, still in review", Day 7 "Day 7: still pending, following up tomorrow", denial received "initially denied, don't worry — your surgeon is scheduling a P2P review", P2P scheduled "Dr. Potter will speak with [PAYER] reviewer on [DATE]", P2P completed "spoke with reviewer, waiting on written decision 1-2 days." Gate 3 (Scheduling): Day 0 "auth approved! scheduling surgery at [FACILITY]", Day 1 "coordinating with [FACILITY] on dates", Day 2+ "OR availability can take a few days." Gate 4 (Patient Responsibility): Day 0 "estimated cost is $[AMOUNT]", Day 2 "reminder: $[AMOUNT] due before [DATE]." Gate 5 (Settlement): Day 0 "payment link sent, surgery confirmed for [DATE]", Day 3 "reminder — payment of $[AMOUNT] due before [DATE]." Cross-gate fallback: "Quick update — no news yet on [CURRENT_STEP]. We're on it. Next check-in: [DATE]." Gate → BLOCKED: "We hit a snag with [STEP]. Working on it, update within 24 hours." | 3 | Karim | -- | All 5 gates have at least 3 templates each. Variable placeholders match Supabase fields. | None |
| 9.17 | Transition messages playbook: `patient/transition_messages.md` -- **Event-driven messages with timing SLAs.** These fire immediately on events (not on the hourly schedule). Each template has a `max_delay` field. Templates: auth_denied → reassurance within 15 min, p2p_scheduled → patient notification within 1 hour, gate_transition → status update immediately, gate_blocked → "we hit a snag" within 15 min, auth_approved → "great news" immediately, surgery_scheduled → date confirmation immediately, payment_received → receipt + confirmation immediately, journey_completed → "all done" summary immediately. Each template includes the exact SMS text with variable placeholders. | 3 | Karim | -- | All major events have templates. Each has a `max_delay` SLA. Variable placeholders match Supabase fields. | None |

---

## Section 7: Development Sequencing (Day-by-Day)

### Day 0: Claude Code Infrastructure (DevOps Only)

**Everything the DevOps engineer sets up BEFORE anyone else touches code.** This happens the day before the sprint officially starts. No one else needs to be available.

| Person | Tasks | Output |
|--------|-------|--------|
| DevOps | 0.1 (Claude Code install for all 5 team members) | All team members can run `claude` in terminal |
| DevOps | 0.2 (.claude/ directory with CLAUDE.md, settings.json, hooks, agents, commands) | Claude Code reads project context automatically. Hooks enforce safety. |
| DevOps | 0.3 (Verify hooks work — test protect-files blocks migration edits, post-edit formats, end-of-turn validates) | Hooks fire correctly. Protected files blocked. Formatting runs. |
| DevOps | 0.4 (SPRINT_STATE.md initialized) | State tracking file ready for task completion logging |
| DevOps | 0.5 (Test each team member's setup: Karim can only write playbooks, Junior has full access, Architect gets schema-agent) | Role-appropriate access verified for each person |
| DevOps | 0.6 (Distribute DEO Coding 101 to each team member, walk through their workflow) | Each person understands their Claude Code workflow |

**End of Day 0:** Every team member has Claude Code installed, authenticated, and tested. The repo has project memory, safety hooks, specialized agents, and slash commands. Day 1 starts with full tooling in place.

### Day 1: Foundation

**Everyone starts simultaneously. No dependencies on each other.**

| Person | Tasks | Output |
|--------|-------|--------|
| DevOps | 8.1 (VPS setup), 8.3 (GitHub repo + CODEOWNERS), 8.6 (Supabase CLI), 8.12 (PR template), 8.13 (staging branch) | Working VPS with Docker. GitHub repo with branch protection + PR template. Supabase CLI linked. Staging branch created. |
| Oncologist | 1.1 (Clinical data model JSON document) | `clinical_data_model.json` defining: clinical_thread fields, medical_records.structured_data shape, recovery_stages enum, triage thresholds |
| Junior + Architect | 1.2 (Supabase project setup -- PGVector, auth providers) | Working Supabase project. PGVector enabled. Auth configured. |
| Karim | 9.1 (BCBS voice playbook), 9.2 (UHC voice playbook) | Two validated voice playbook `.md` files in `playbooks/voice/` |
| Karim | 6.2 (START Stripe Connect onboarding for Potter -- takes 1-3 days) | Stripe Connected Account created. KYC link sent to Potter (or simulated in test mode). |

### Day 2: Schema + Scaffolds

**Schema is the critical path. Everything else waits for tables to exist.**

| Person | Tasks | Output |
|--------|-------|--------|
| Junior + Architect | 1.3, 1.4, 1.5, 1.6, 1.7 (ALL schema DDL) -- **ARCHITECT REVIEWS ALL 5 MIGRATIONS** | All ~20 tables created in Supabase. PGVector index working. FKs enforced. |
| Junior (parallel) | 2.1 (Refine scaffold) -- can start before schema review is complete | Refine app loads, connects to Supabase, auth works |
| DevOps | 8.2 (Docker Compose), 8.4 (CI pipeline), 8.10 (schema drift check) | FastAPI + Worker + LibreChat containers running on VPS. CI pipeline active on GitHub. Schema drift check enforced. |
| Karim | 9.5, 9.6 (browser playbooks), 9.7 (patient admin_qa playbook) | Browser playbook `.md` files + patient admin playbook |
| Oncologist | 9.8 (patient clinical_qa playbook), 9.9 (surgical options playbook) | Clinical safety playbook + surgical options guide |

**Architect Review Point #1 (end of Day 2): Schema DDL** -- 2-3 hours. Review all 5 migration files. Verify table relationships, column types, constraints, indexes. This is the foundation everything builds on.

### Day 3: RLS + Seed + First Refine Views

| Person | Tasks | Output |
|--------|-------|--------|
| Junior + Architect | 1.8, 1.9, 1.10 (ALL RLS policies) -- **ARCHITECT REVIEWS** | Every table has RLS. Cross-practice isolation verified. |
| Junior | 1.11 (Storage buckets + RLS), 1.12 (seed data) | Storage working. Seed data loaded. Test users can log in. |
| Junior (after seed) | 2.2, 2.3, 2.4 (role routing, approval queue list + detail) -- **GOLDEN REFERENCE views** | Navigator sees approval queue with seed data. Approve/reject buttons work. This is the template Karim clones. |
| Junior | 8.9 (RLS regression test suite) -- **after RLS policies are reviewed** | `test_rls.py` passes for all tables. Deny-by-default check works. CI check #8 active. |
| DevOps | 8.5 (auto-labeling), 8.7 (deployment pipeline) | PRs auto-labeled. Push to main triggers deploy. |
| Karim | 9.3 (auth status voice playbooks), 9.4 (facility scheduling playbook) | More voice playbook `.md` files |
| Karim (after 2.3/2.4 merged) | 2.5, 2.6 (journey board list + detail) -- **first views cloning golden reference** | Journey board shows seed journeys grouped by gate. Journey detail tabs load. |
| Oncologist | 9.10 (recovery guide + pre-op education) | Clinical playbook `.md` files |

**Architect Review Point #2 (end of Day 3): RLS Policies** -- 1-2 hours. Critical security review. Test each role's data visibility.

### Day 4: LangGraph + More Refine Views

| Person | Tasks | Output |
|--------|-------|--------|
| Architect | 3.2 (LangGraph 5-gate graph design -- **KEY DELIVERABLE**) | Graph definition file. State schema. Node signatures. Edge conditions. Starts at Gate 1 (Eligibility). Clinical guidance is a separate parallel agent, not a gate. This is the blueprint the junior fills in. |
| Junior | 3.1 (FastAPI scaffold), 3.3 (checkpoint persistence) | FastAPI Docker container running. `/health` returns 200. Checkpoints survive restart. |
| Junior | 2.11 (real-time subscriptions), 2.12 (LibreChat sidebar) | Real-time updates working. LibreChat embedded. |
| Karim | 2.7 (task queue list), 2.8 (patient list + detail) -- **cloning golden reference** | Task queue and patient views working with seed data. |
| Oncologist | 9.11 (post-op triage playbook), 9.12 (drain management) | Final clinical playbooks |
| DevOps | Merge duty + any infra fixes | CI/CD fully operational |

**Architect Review Point #3 (Day 4): LangGraph Design** -- 2-3 hours. The architect designs the graph, then reviews the junior's scaffold implementation.

### Day 5: Gates + mem0 + Remaining Refine Views

| Person | Tasks | Output |
|--------|-------|--------|
| Junior | 3.4 (Gate 1 subgraph), 3.5 (Gate 2 subgraph with interrupt) | Gate 1 transitions correctly. Gate 2 pauses, creates approval_queue row, resumes on approval. |
| Junior | 4.1 (mem0 integration) | mem0 reads/writes working. Patient isolation verified. |
| Junior | Create DEO_MEMORY_ARCHITECTURE.md standalone document | Memory architecture doc covering: two-layer design (mem0 fuzzy + Supabase hard facts), decision matrix, agent query patterns, navigator memory management in Refine, correction workflows, switching cost analysis. |
| Karim | 2.9 (AI feed), 2.10 (provider board with **last-activity line + stalled badge**) -- **cloning golden reference** | AI activity feed working. Provider read-only grid working. Last-activity line shows under each gate. Stalled badge appears for >72h inactivity. |
| Karim | 9.13 (BCBS payer rules), 9.14 (UHC payer rules) | Payer rules `.md` files |
| Karim | 9.16 (heartbeat playbook: `patient/status_updates.md`) | Heartbeat message templates for all 5 gates × days-in-gate. Variable placeholders defined. |

**Architect Review Point #4 (end of Day 5): LangGraph Gates + mem0** -- 2 hours. Review Gate 1+2 implementation, interrupt/resume flow, mem0 scoping.

### Day 6: SMS Agent + MCP Servers + Provider Board

| Person | Tasks | Output |
|--------|-------|--------|
| Junior | 4.2, 4.3 (patient SMS agent + admin Q&A) | Patient can text DEO and get admin answers |
| Junior | 5.1, 5.2, 5.3 (MCP framework + deo-patient + deo-payer servers) | MCP framework working. First 2 servers returning correct data. |
| Karim | 2.13, 2.14, 2.15 (navigator interaction components: SuggestedAction, VariantSelector, ChannelActionButton) -- **cloning approve/reject pattern from 2.4** | Suggested action, variant selector, and channel buttons render correctly. |
| Karim | 2.16, 2.17 (approval claiming + task self-assignment) -- **cloning list view patterns from 2.3/2.7** | Claim-on-click works. Claimed-by badge shows. "My Claims"/"My Tasks" filters work. Real-time claim updates across sessions. |
| Karim | 9.15 (Navigator SOP: soft patient ownership, claim protocol, handoff, escalation) | `ops/navigator_sop.md` written and reviewed by team |

**Architect Review Point #5 (Day 6): First 2 MCP Servers** -- 1 hour. Sets the pattern for remaining 5 servers. If the pattern is right, 5.4-5.8 are Tier 2 (DevOps approves).

### Day 7: Voice Agent + Patient Pages + Remaining MCP

| Person | Tasks | Output |
|--------|-------|--------|
| Junior | 4.5, 4.6 (voice agent framework + BCBS eligibility execution) | Voice agent can place a call and navigate an IVR. |
| Junior | 7.1, 7.2 (patient pages scaffold + journey status page) | Patient pages deployed on Vercel. Journey status page works. |
| Junior | 5.4, 5.5 (deo-auth + deo-clinical MCP servers) | 4 of 7 MCP servers working |

### Day 8: Browser Agent + Integrations

| Person | Tasks | Output |
|--------|-------|--------|
| Junior | 4.7, 4.8 (browser agent + Availity eligibility) | Browser agent can log into Availity sandbox and capture data |
| Junior | 6.1 (Twilio webhook handler) | Inbound SMS -> FastAPI -> patient agent -> response |
| Junior | 6.2, 6.3, 6.4 (Stripe Connect + payment link + webhook) | Payment link created, payment webhook processed, Gate 5 advances |
| Junior | 3.6, 3.7, 3.8 (Gate 3, 4, 5 subgraphs) | All 5 gates implemented (using mocks for external calls where needed) |

### Day 9: Polish + Remaining Components

| Person | Tasks | Output |
|--------|-------|--------|
| Junior | 6.5, 6.6 (Plaid link + transaction sync) | Bank linking works. Healthcare transactions detected. |
| Junior | 4.4 (clinical Q&A with safety rails) | Clinical questions get safe, conservative answers. Emergency escalation works. |
| Junior | 4.9, 4.10 (insurance card OCR + bill verification) | OCR extracts card data. Bill verification flags overcharges. |
| Junior | 3.9, 3.10, 3.11 (approval resume endpoint, confidence routing, scheduled nodes incl. stale claim expiry + **heartbeat monitor + stalled indicator**) | Refine approve -> LangGraph resumes. Confidence levels route correctly. Stuck gates get follow-up. Stale claims auto-released after 30 min. **Heartbeat SMS dispatched for journeys >48h inactive. Stalled indicator set for >72h.** |
| Karim | 9.17 (transition messages playbook: `patient/transition_messages.md`) | Event-driven message templates with timing SLAs for all major events (auth denial, P2P, gate transitions). |
| Junior | 5.6, 5.7, 5.8, 5.9 (remaining MCP servers + LibreChat connection) | All 7 MCP servers working. Navigator can query via LibreChat. |
| Junior | 8.11 (integration smoke test suite) | All 6 smoke tests pass. Webhook sig verify, Stripe idempotency, token auth, approval resume, RLS isolation, fax/email routing all green. |

**Architect Review Point #6 (Day 9): Payment + Voice + Security** -- 2-3 hours. Review Stripe webhook handling (idempotency, fee calculation), voice agent architecture, overall security posture. **Also review: RLS regression suite (8.9), integration smoke tests (8.11), and security-suite CI job (CI check #10).**

### Day 10: Integration Testing + Final

| Person | Tasks | Output |
|--------|-------|--------|
| ALL | End-to-end test #1: Full patient journey (see Section 8) | Complete flow from SMS signup to payment |
| Junior | 7.3-7.7 (remaining patient pages + NFC session view) | All patient web pages working |
| Junior | 2.12 (LibreChat sidebar in Refine) | Navigator has AI chat sidebar |
| Junior | 6.7 (wallet pass generation) | Apple/Google Wallet pass downloadable via SMS link |
| DevOps | 8.8 (monitoring -- Sentry + uptime) | Error alerts working |
| Architect | Final security review: RLS audit, webhook signature verification, token handling, deo_api/service_role exposure, CORS | Security sign-off |

---

## Section 8: Integration Test Plan

### End-to-End Flow #1: Full Patient Journey (Day 10)

This is the critical test. Walk through the entire pipeline:

1. Patient texts "START" to DEO Twilio number
2. Patient AI agent responds with onboarding flow (name, DOB, insurance info)
3. Patient sends insurance card photo via SMS
4. Claude Vision OCR extracts member_id, group, payer -> `insurance_plans` row created
5. Patient Journey auto-created. LangGraph starts at Gate 1 (Eligibility).
6. Voice AI calls BCBS (or browser agent checks Availity) for eligibility
7. Eligibility verified -> Gate 1 COMPLETED. Timeline event created.
8. LangGraph advances to Gate 2. AI drafts auth package. Confidence = LOW.
8a. **(Heartbeat test):** Simulate 48h passing with no timeline_event. Run heartbeat monitor. Verify patient receives gate-specific heartbeat SMS from `patient/status_updates.md` (e.g., "Day 2: Your auth is with BCBS. We follow up every 3 business days"). Verify `last_activity_at` updated on patient_journeys.
9. `interrupt()` fires. `approval_queue` row created.
10. Navigator sees the approval in Refine approval queue (verify real-time update < 2s)
11. Navigator reviews reasoning, clicks Approve
12. Refine calls `POST /api/approvals/{id}/resolve` -> FastAPI -> `LangGraph.resume()`
13. Browser agent submits auth on Availity (mocked if sandbox not available)
14. Auth approved (simulated). Gate 2 COMPLETED.
14a. **(Transition message test):** Verify patient receives immediate status SMS from `patient/transition_messages.md` (e.g., "Great news — your authorization has been approved! We're now scheduling your surgery."). Verify `last_activity_summary` updated.
15. LangGraph advances to Gate 3. Voice AI calls Red Bud for OR.
16. Surgery scheduled. Gate 3 COMPLETED. `surgery_date` populated.
17. Clinical agent (proactive): detects surgery_date set, sends pre-op education SMS per clinical playbook trigger.
18. LangGraph advances to Gate 4. AI calculates OOP estimate from plan data.
19. SMS sent to patient: "Your estimated out-of-pocket is $2,400."
20. Gate 4 COMPLETED.
21. Patient texts clinical question: "Is it normal to feel nervous before surgery?" -> Clinical agent responds with reassurance + safety rails (parallel, does not block pipeline).
22. (Simulate post-procedure) Bill received. AI verifies. Stripe Payment Link created.
23. SMS sent to patient with payment link.
24. Patient pays (Stripe test mode). Webhook fires.
25. `payments` row updated. Provider payout = $2,352 (minus 2% fee). Gate 5 COMPLETED.
26. Journey status = COMPLETED.
27. Clinical agent (proactive): detects journey COMPLETED + post-op day 1, sends recovery check-in SMS per clinical playbook trigger.
28. Provider board shows green across all 5 gates.
29. **(Provider board test):** Verify provider board shows `last_activity_summary` line under each gate (e.g., "Last: Payment received, [timestamp]"). Verify no stalled badges on completed journey.
30. **(Stalled indicator test):** Seed a second journey stuck at Gate 2 with `last_activity_at` > 72h. Verify provider board shows "Stalled" badge. Verify heartbeat SMS was sent at 48h mark.

**Pass criteria:** All 30 steps complete without manual intervention (except step 11, which is the intentional navigator human-in-the-loop approval). Clinical agent messages (steps 17, 21, 27) run in parallel — they never block gate transitions. Heartbeat messages (step 8a) fire automatically for inactive journeys. Transition messages (step 14a) fire immediately on gate transitions. Provider board (steps 29-30) shows last activity and stalled indicators.

### End-to-End Flow #2: NFC In-Clinic Visit (Day 10)

1. Navigate to `/session/{patient_token}?room=intake` (simulating NFC tap at intake room)
2. Verify: Session 1 created in DB. Intake view loads: vitals form, allergies, medications, insurance status.
3. Enter vitals data in the session view. Verify data saved to `sessions.session_data`.
4. Navigate to `/session/{patient_token}?room=nurse` (simulating NFC tap at nurse room)
5. Verify: Session 2 created. Nurse view loads: Session 1 data (vitals) + surgical history + pre-op checklist.
6. Navigate to `/session/{patient_token}?room=doctor` (simulating NFC tap at doctor's office)
7. Verify: Session 3 created. Doctor view loads: Sessions 1+2 data + full medical records + AI-generated summary + insurance auth status.
8. Visit ends. Encounter record created (or Session 3 triggers encounter creation).

**Pass criteria:** Data flows forward through the session DAG. Each room sees all prior room data plus its own room-specific content.

### End-to-End Flow #3: Navigator AI Chat (Day 10)

1. Navigator opens LibreChat sidebar in Refine
2. Types: "What's the auth status for [test patient name]?"
3. LibreChat calls deo-patient MCP server (finds patient) + deo-auth MCP server (gets auth status)
4. Returns: "Patient X is at Gate 2 (Authorization) - IN PROGRESS. Auth submitted to BCBS 3 days ago."
5. Navigator types: "What does BCBS require for DIEP auth?"
6. LibreChat calls deo-payer MCP server -> reads `payer_rules/bcbs_texas.md`
7. Returns: structured auth requirements (CPT codes, documentation needed, phone numbers)

**Pass criteria:** Navigator gets accurate, real-time data from the database through natural language queries.

---

## Section 9: What Can Go Wrong

An honest list of things that will probably go wrong during the sprint, with mitigations.

### 1. Refine @refinedev/supabase Bugs

**What:** The `@refinedev/supabase` data provider is well-maintained but edge cases exist. Custom filters on joined tables, nested relation queries, and real-time subscriptions on complex views may not work out of the box.

**Likelihood:** HIGH (at least 1-2 issues).

**Mitigation:** Budget 1 day of debugging time across the sprint. If a specific Refine query does not work via the data provider, fall back to a custom Supabase RPC function (server-side function that returns the exact shape Refine needs).

### 2. LangGraph interrupt/resume Across Server Restarts

**What:** Checkpoints must survive Docker container restarts. If the `PostgresSaver` configuration is wrong, or if the checkpoint serialization fails on complex state objects, workflows get permanently stuck after a restart.

**Likelihood:** MEDIUM.

**Mitigation:** Test checkpoint persistence on Day 4 (task 3.3), NOT Day 10. Start a workflow, pause it at `interrupt()`, restart the Docker container, then call `resume()`. If this does not work on Day 4, there is time to fix it. If discovered on Day 10, the sprint fails.

### 3. Voice AI IVR Navigation

**What:** BCBS and UHC IVR trees change without notice. The IVR path documented in the playbook may be outdated by the time the voice agent tries it. First real call will almost certainly fail on at least one branch.

**Likelihood:** HIGH (IVR paths change frequently).

**Mitigation:** Karim calls each number on Day 1 and documents the current IVR path (tasks 9.1, 9.2). The voice agent is tested against the documented path. Budget 2-3 additional manual walkthroughs during the sprint to catch changes. The playbook is a living document -- update it every time the IVR changes.

### 4. mem0 Losing Exact Data

**What:** mem0 uses an LLM to extract "facts" from text. It is probabilistic. It might store "patient has BCBS" instead of "member_id: XYZ123, group: 456789." If the agent relies on mem0 for exact data, it will give wrong answers.

**Likelihood:** HIGH (this is a known limitation of mem0).

**Mitigation:** The architecture enforces a strict boundary: mem0 = fuzzy context only. Hard facts = structured Supabase queries. The agent's system prompt explicitly says: "For exact data (member IDs, auth numbers, dates, dollar amounts, CPT codes), query the database. Never rely on memory for exact values." Test this on Day 5 (task 4.1).

### 5. Supabase Realtime Latency or Missed Events

**What:** Supabase Realtime broadcasts Postgres changes to connected clients. At MVP scale this is fine (< 1s latency). But if the Realtime channel is not configured for a specific table, or if RLS blocks the broadcast for the navigator's auth context, the navigator sees stale data.

**Likelihood:** MEDIUM.

**Mitigation:** Test real-time on Day 3 (task 2.11), not Day 10. For each table the navigator monitors, change a row in the Supabase dashboard and verify the Refine view updates within 2 seconds. If Realtime does not work for a specific table, fall back to 5-second polling on that table.

### 6. Stripe Connect Onboarding Friction

**What:** Potter needs to complete Stripe Connect KYC (identity verification, bank account linking). This takes 1-3 business days. If started on Day 8, it will not be complete by Day 10.

**Likelihood:** HIGH (KYC always takes longer than expected).

**Mitigation:** **Start Stripe Connect onboarding on Day 1 (task 6.2).** Create the Connected Account in test mode immediately. Send the KYC onboarding link to Potter (or complete it yourself in test mode). By Day 8 when the payment flow is being tested, the account should be verified.

### 7. Browser Agent Portal Blocking

**What:** Availity and UHC portals may block headless browsers (Playwright). CAPTCHAs, 2FA requirements, rate limiting, and bot detection are all common on healthcare portals.

**Likelihood:** HIGH (most payer portals have anti-bot measures).

**Mitigation:** First test in sandbox/test environments. If blocked in production: (a) use a residential proxy, (b) use navigator's actual browser session cookies, (c) fall back to navigator doing the portal check manually. The browser agent is additive automation -- the navigator can always do the work manually as in v2.

### 8. Merge Conflicts from Parallel Work

**What:** Three engineers (junior, devops, architect) + Karim generating code in parallel means large diffs from different branches touching shared files (`App.tsx`, `docker-compose.yml`, `seed.sql`).

**Likelihood:** HIGH (guaranteed with parallel work).

**Mitigation:** (a) Branch strategy keeps concerns separated (schema branch never touches Refine code, Refine branch never touches FastAPI code). (b) Daily merges to main -- do not let branches diverge for more than 2 days. (c) `seed.sql` is append-only (never edit existing seed rows, only add new ones). (d) `docker-compose.yml` changes go through DevOps only.

### 9. Supabase RLS Blocking Legitimate Queries

**What:** RLS policies are restrictive by default (deny all, then allow specific patterns). A too-restrictive policy silently returns empty results instead of throwing an error. The junior might think a query is broken when it is actually an RLS policy blocking the request.

**Likelihood:** HIGH (this catches everyone the first time).

**Mitigation:** (a) Always test queries first with `service_role` (bypasses RLS) to confirm the data exists. (b) Then test with the user's JWT to confirm RLS allows access. (c) When debugging empty results, check RLS first. (d) Supabase dashboard has an "RLS Debugger" tool -- use it.

### 10. Vibe Coder Output Looks Correct But Breaks Silently

**What:** Domain experts (Karim, Oncologist) and the junior engineer use Claude Code to generate code. The generated code passes lint, compiles, and often passes unit tests — but has subtle integration bugs: RLS policies that silently leak or block, webhook handlers missing idempotency, token pages exposing data unintentionally, race conditions in gate state updates.

**Likelihood:** HIGH (this is the #1 failure mode for AI-assisted code generation).

**Mitigation:** The 5 safety rails added to Section 4:
- (a) **RLS regression test suite** (CI check #8) catches silent RLS leaks/blocks across all tables and roles.
- (b) **Schema drift check** (CI check #9) prevents dashboard clicking from diverging schema.
- (c) **Integration smoke tests** (6 tests on every merge) catch webhook, token, and payment integration bugs.
- (d) **PR template with Tier-1 checklist** forces the submitter to think about RLS/tokens/webhooks/payments before requesting review.
- (e) **Staging environment** prevents accidental prod breaks during the 10-day sprint.

Combined with the **Do Not Touch list** (Section 3), this ensures domain experts produce specs/tests/playbooks while engineers own the blast-radius code.

### 11. Day 10 Integration Test Reveals Missing Pieces

**What:** The end-to-end test on Day 10 will almost certainly reveal integration issues that were not caught in unit tests: missing foreign key data, incorrect state transitions, SMS messages not formatting correctly, payment link URLs not resolving.

**Likelihood:** CERTAIN.

**Mitigation:** The end-to-end test is budgeted for the entire Day 10, not a 1-hour smoke test. Expect 4-6 hours of debugging and fixing integration issues. The goal is not zero bugs -- it is a working demo flow that can be walked through in front of Potter's team.

### 12. Claude Code Session Drift

**What:** The junior runs 40+ tasks across 10 days using Claude Code. Each session starts fresh unless CLAUDE.md is maintained. By Day 5, Claude Code sessions produce code that contradicts patterns established on Day 2 — different naming conventions, different import styles, different error handling. The architect wastes review cycles catching inconsistencies instead of reviewing logic.

**Likelihood:** HIGH without CLAUDE.md infrastructure. LOW with Day 0 infrastructure in place.

**Mitigation:** Day 0 infrastructure (Section 0B): CLAUDE.md auto-loads project context every session, SPRINT_STATE.md tracks what was built and what patterns were established, hooks enforce formatting consistency, subagents scope Claude's knowledge to the relevant domain. After each task, the developer updates SPRINT_STATE.md. The next session reads it automatically and follows established patterns. The end-of-turn-validate hook catches lint and type errors before they propagate.

### 13. Non-Technical Founder Owns Refine Views (Hybrid Split Risk)

**What:** Karim (non-technical founder) builds Refine view pages (tasks 2.5-2.10, 2.13-2.15) using Claude Code's `frontend` agent, cloning the golden reference pattern the Junior establishes in tasks 2.1-2.4. The risk: Karim introduces subtle bugs that look correct in the UI but break data relationships, misuse Supabase query patterns, or accidentally modify provider/auth wiring. A secondary risk: Claude Code generates TypeScript that passes lint but has incorrect type assertions, wrong join semantics, or missing error handling that an engineer would catch.

**Likelihood:** MEDIUM. The golden reference pattern reduces risk significantly, but Karim cannot debug TypeScript errors when Claude Code gets stuck. Time lost escalating to the Junior could offset time saved.

**Mitigation:**
1. **Golden reference first (non-negotiable):** Karim does NOT start views until tasks 2.1-2.4 are merged and working. The Junior's approval queue list (2.3) and detail (2.4) are the exact templates to clone.
2. **CODEOWNERS gate:** `/packages/frontend/src/providers/` and `/packages/frontend/src/App.tsx` require Junior or Architect approval. Karim's PRs cannot modify these files.
3. **protect-files.sh hook:** Blocks edits to `providers/`, `App.tsx`, and any file importing `createClient` or `authProvider` directly.
4. **DevOps reviews all Karim PRs:** Checks that the view follows the golden reference pattern, doesn't introduce new provider configurations, and tests pass.
5. **Escalation protocol:** If Karim hits a TypeScript error Claude Code can't resolve in 15 minutes, he stops and describes the issue in plain English for the Junior. Do not burn hours debugging generated code — that defeats the purpose of the split.
6. **Daily pattern sync:** Karim reads SPRINT_STATE.md at the start of each session to see if the Junior introduced new patterns (e.g., a shared component, a utility hook) that Karim's views should use instead of duplicating logic.

---

## Appendix A: Key Schema Reference (Quick Reference for All Tables)

For the architect and junior engineer -- the complete table list with key columns.

```
patients (GLOBAL — no single practice_id, uses junction table)
  id (uuid PK), user_id (FK auth.users, nullable), phone (unique),
  auth_token (unique, 256-bit), first_name, last_name, date_of_birth, email,
  wallet_pass_token (unique), stripe_customer_id, signup_status, created_at, updated_at

patient_practices (JUNCTION — many-to-many: patients <-> practices)
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  enrolled_at, status (active|inactive), created_at
  UNIQUE(patient_id, practice_id)

patient_journeys
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  procedure_type, procedure_variant, current_gate (default ELIGIBILITY),
  status, payer_id (FK payers), insurance_plan_id (FK insurance_plans),
  provider_id (FK providers), facility, surgery_date, langgraph_thread_id,
  created_at, updated_at

gate_states
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  gate (text),
  -- gate values: ELIGIBILITY, AUTHORIZATION, SCHEDULING,
  --              PATIENT_RESPONSIBILITY, SETTLEMENT
  status (NOT_STARTED|IN_PROGRESS|COMPLETED|BLOCKED|FAILED),
  entered_at, completed_at, notes
  UNIQUE(journey_id, gate)

clinical_thread
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  treatment_decided, clinical_notes (jsonb), patient_concerns (jsonb),
  recovery_stage, recovery_milestones (jsonb), updated_at

encounters
  id (uuid PK), journey_id (FK patient_journeys), patient_id (FK patients),
  practice_id (FK practices), encounter_type, visit_date, summary_json (jsonb),
  clinical_thread_update (jsonb), cpt_codes (jsonb), diagnoses (jsonb),
  follow_ups (jsonb), patient_approved, created_at

sessions
  id (uuid PK), encounter_id (FK encounters), patient_id (FK patients),
  room_id (FK rooms), session_data (jsonb), ai_summary (text),
  ambient_capture (bool), started_at, ended_at

medical_records
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  source_provider, record_type, structured_data (jsonb), raw_file_url,
  retrieval_status, requested_at, received_at, processed_at, created_at

payers
  id (uuid PK), name, payer_code (unique), phone, portal_url

providers
  id (uuid PK), name, npi, specialty, practice_id (FK practices)

insurance_plans
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  payer_id (FK payers), plan_type, member_id, group_number, deductible_total,
  deductible_met, oop_max, oop_spent, coinsurance_rate, raw_ocr_data (jsonb),
  created_at

spending_records
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  journey_id (FK patient_journeys), source (plaid|bill_upload|plan_estimate),
  amount, merchant_name, category, is_healthcare, hsa_eligible, status,
  transaction_date, created_at

payments
  id (uuid PK), journey_id (FK patient_journeys), patient_id (FK patients),
  practice_id (FK practices), stripe_payment_intent_id, stripe_payment_link_id,
  amount, deo_fee, provider_payout,
  status (pending|link_sent|processing|completed|failed), created_at

practices
  id (uuid PK), name, address, phone, stripe_connected_account_id, created_at

rooms
  id (uuid PK), practice_id (FK practices), name, room_type, nfc_reader_id,
  created_at

room_prompts
  id (uuid PK), room_id (FK rooms), prompt_text, data_sections (jsonb),
  is_active, created_at

practice_members
  id (uuid PK), practice_id (FK practices), user_id (references auth.users),
  role (navigator|provider|admin), created_at

approval_queue
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  langgraph_thread_id, langgraph_checkpoint_id,
  action_type (SUBMIT_AUTH|SEND_APPEAL|CLINICAL_ESCALATION|
  INITIATE_PAYMENT|...), action_payload (jsonb), confidence_score, reasoning,
  evidence (jsonb), deadline,
  status (PENDING|APPROVED|REJECTED|EDITED), reviewed_by, reviewed_at,
  navigator_notes, rejection_reason, navigator_correction (jsonb), created_at

tasks
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  title, description, task_type, priority (LOW|MEDIUM|HIGH|URGENT), status
  (PENDING|IN_PROGRESS|COMPLETED|CANCELLED), assigned_to, deadline,
  completed_at, completion_notes, created_at

timeline_events
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  encounter_id (FK encounters), session_id (FK sessions),
  actor (AI|NAVIGATOR|PATIENT|SYSTEM|VOICE_AI|BROWSER_AGENT|FAX_AGENT|
  EMAIL_AGENT|EGYPT_OPS), event_type, title, description, metadata (jsonb),
  created_at

agent_actions
  id (uuid PK), journey_id (FK patient_journeys), practice_id (FK practices),
  agent_type (patient_agent|voice_agent|browser_agent|fax_agent|email_agent|
  ocr_agent), action_type, input_summary, output_summary, confidence_score,
  routing_decision (AUTO_EXECUTE|FLAG_FOR_REVIEW|INTERRUPT_FOR_APPROVAL),
  execution_status, model_used, tokens_used, created_at

messages
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  channel (sms|whatsapp), direction (inbound|outbound),
  role (patient|assistant|navigator), content, media_url, twilio_sid,
  created_at

mem0_memories
  id (text PK), patient_id (FK patients), agent_id, content, embedding
  (vector(1536)), metadata (jsonb), created_at, updated_at
  INDEX: ivfflat on embedding using vector_cosine_ops

plaid_connections
  id (uuid PK), patient_id (FK patients), plaid_item_id (unique),
  plaid_access_token, institution_name, status, last_synced_at, created_at

payer_rules
  id (uuid PK), payer_id (FK payers), rule_type, procedure_type, rule_data
  (jsonb), playbook_file, effective_date, expiration_date, created_at

access_logs
  id (uuid PK), user_type, user_identifier, patient_id (FK patients),
  endpoint, method, ip_address, user_agent, created_at

referral_network
  id (uuid PK), referring_provider_id (FK providers), receiving_provider_id (FK providers),
  practice_id (FK practices), referral_type, notes, is_active, created_at
  UNIQUE(referring_provider_id, receiving_provider_id, practice_id)

patient_history
  id (uuid PK), patient_id (FK patients), practice_id (FK practices),
  history_type (prior_surgery|condition|medication|allergy|family_history|social_history),
  description, date_recorded, source, structured_data (jsonb), is_active, created_at

-- clinical_decisions table REMOVED (Gate 0 eliminated — clinical guidance is a parallel
-- consultative agent, not a gate. Provider makes clinical decisions in-person.)
```

---

## Appendix B: Playbook Template

Every playbook `.md` file follows this structure:

```markdown
# [PLAYBOOK NAME]

## Agent
[voice_ai | browser_agent | patient_agent | clinical_ai]

## Channel
[phone | web_portal | sms | internal]

## Target
[Who/what this playbook targets -- e.g., "BCBS Texas member services (800-XXX-XXXX)"]

## Context Required
[What data the agent needs before executing -- e.g., member_id, DOB, NPI, CPT codes]

## Steps
1. [Step 1]
2. [Step 2]
3. ...

## Data to Capture
- [ ] [Field 1]
- [ ] [Field 2]
- ...

## Success Criteria
[What must be true for the playbook to be considered successful]

## Failure Protocol
[What to do if the playbook fails -- escalation, retry, navigator task creation]

## Safety Rails (clinical playbooks only)
[Mandatory escalation triggers, disclaimers, conservative thresholds]
```

---

## Appendix C: Environment Variables Reference

All environment variables needed across the system. **Never commit these to git.** Use `.env` files locally and GitHub Secrets / VPS environment for production.

```
# Supabase
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...          # Storage + Auth admin ONLY — never use for data queries
DEO_API_DB_URL=postgresql://deo_api:xxx@db.xxx.supabase.co:5432/postgres  # deo_api role for ALL data queries — NOT postgres superuser, NOT service_role

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Twilio
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1...

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_CONNECT_ACCOUNT_ID=acct_...  (Potter's connected account)

# Plaid
PLAID_CLIENT_ID=...
PLAID_SECRET=...
PLAID_ENV=sandbox  (sandbox | development | production)

# LibreChat
LIBRECHAT_URL=http://librechat:3080  (internal Docker network)

# Sentry
SENTRY_DSN=https://...@sentry.io/...

# Fax
FAX_PROVIDER=twilio  (twilio | efax)
TWILIO_FAX_NUMBER=+1...  (or eFax account)
EFAX_API_KEY=...  (if using eFax)

# Email (SendGrid)
SENDGRID_API_KEY=SG...
DEO_EMAIL_ADDRESS=nav@deo.health
SENDGRID_INBOUND_WEBHOOK_SECRET=...

# Encryption
PLAID_ENCRYPTION_KEY=...  (for pgp_sym_encrypt on Plaid tokens)

# FastAPI Database
DEO_API_PASSWORD=...  (password for deo_api Postgres role)

# General
ENVIRONMENT=development  (development | staging | production)
DEO_FEE_RATE=0.02  (2%)
```

---

**End of document.** The architect and DevOps engineer should be able to start working immediately from this plan. Every task has a clear owner, reviewer, test criteria, and dependency chain. When in doubt, the architect decides.
