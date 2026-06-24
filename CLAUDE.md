# Arbor Agent — CLAUDE.md

Arbor Agent is an agentic operations system for field contractors (GCs). It captures inbound field updates (calls, texts, uploads, voice notes), extracts structured information, surfaces items for human review, and produces draft quotes, follow-ups, and job history entries.

## Repo layout

```
gc_agent/          Python FastAPI backend + LangGraph agent
  api/             Public API (API-key auth) — quote PDF, voice intake
  db/              Supabase client, all SQL queries (queries.py is authoritative)
  nodes/           LangGraph node implementations (one file per node)
  routers/         Internal API routers (Clerk-authenticated /api/v1/*)
  tools/           Shared tool helpers (Supabase, ADE vision, call recordings)
  webhooks/        Twilio webhook handlers (SMS, WhatsApp, voice streaming)
  graph.py         LangGraph StateGraph wiring
  main.py          FastAPI app entry point, scheduler setup, CORS
  state.py         Pydantic domain models (AgentState, Job, Draft, OpenItem)
  auth.py          Clerk JWT validation
  prompts.py       All LLM prompt templates (current version: 5.0)
  telemetry.py     Per-node trace logging and model usage capture
  input_surface.py Normalized ingress payload contract (InboundInput → AgentState)
  voice_runtime.py Voice session state machine
  voice_streaming.py Deepgram real-time bridge
anthropic.py       Root-level shim — routes Anthropic-style calls to OpenAI
frontend/          React + TypeScript + Vite SPA (agent workspace)
fieldr-landing/    Marketing site (Vite/React, separate deploy)
supabase/          Database migrations (001–021) and diagnostic queries
docs/              Internal memos and planning docs
tests/             Python test suite (pytest)
scripts/           One-off utility scripts
```

## Tech stack

### Backend
- **Python 3.11**, FastAPI, Uvicorn
- **LangGraph** (`>=0.2`) — StateGraph orchestration, `PostgresSaver` checkpoint backend
- **Supabase** (`>=2.4`) — Postgres database + storage; client lives at `app.state.supabase_client`
- **OpenAI** — primary LLM provider (accessed via the `anthropic.py` shim using `OPENAI_API_KEY`)
- **Twilio** — SMS, WhatsApp delivery, inbound call handling, voice streaming
- **Deepgram** — real-time STT and TTS for voice sessions
- **LandingAI ADE** — vision/document extraction (`VISION_AGENT_API_KEY`)
- **APScheduler** — daily briefings and follow-up cron jobs
- **Clerk** — user auth; JWT validated in `gc_agent/auth.py`
- **reportlab** — PDF generation for quotes
- **pydantic v2** + **pydantic-settings**

### Frontend
- **React 18**, **TypeScript**, **Vite 5**
- **React Router v6** — client-side routing
- **Zustand** — global state (`frontend/src/store/appStore.ts`)
- **TanStack React Query v5** + **Axios** — server state and HTTP
- **Clerk React** — auth session management
- **Tailwind CSS v3** — styling; design tokens use CSS variables (`var(--bg)`, `var(--line)`)
- **Framer Motion** — animations (keep off eagerly-loaded components to avoid TDZ crashes)
- **Lucide React** — icons
- **date-fns** — date formatting
- **Vitest** + **@testing-library/react** — unit tests
- **Playwright** — e2e tests

## Local development

### Setup
```bash
python -m pip install -r requirements.txt
npm --prefix frontend install
```

### Run backend
```bash
uvicorn gc_agent.main:app --reload --host 0.0.0.0 --port 8000
```

Always use `gc_agent.main:app` as the entry point — it mounts both internal and public routes.

### Run frontend
```bash
npm --prefix frontend run dev
```

Frontend runs on `http://localhost:5173` by default. The dev proxy sends `/api` and `/public` requests to the backend.

### Environment
Copy `.env.example` to `.env` and fill in secrets. Required for basic operation:
- `OPENAI_API_KEY` — LLM calls (also aliased to `ANTHROPIC_API_KEY` by the shim)
- `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY`
- `CLERK_SECRET_KEY`

Optional integrations (safe to omit locally; startup warnings will appear):
- Twilio (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_SMS_FROM`, `TWILIO_WHATSAPP_FROM`)
- Deepgram (`DEEPGRAM_API_KEY`)
- SMTP (`SMTP_HOST`, `SMTP_FROM_EMAIL`, etc.)
- LandingAI (`VISION_AGENT_API_KEY`)

## API surface

| Prefix | Auth | Purpose |
|---|---|---|
| `/api/v1/*` | Clerk JWT (`Authorization: Bearer <token>`) | Internal workspace endpoints |
| `/public/*` | API key (`GC_AGENT_API_KEYS` env) | Public quote/voice intake |
| `/webhook/*` | Twilio signature validation | Inbound Twilio events |
| `/health` | None | Railway health check |

### Internal routers (`/api/v1/`)
`queue`, `jobs`, `quotes` (via api/router), `analytics`, `ingest`, `budget`, `pricing`, `transcripts`, `voice`, `insights`, `responsibilities`

### Response envelope
All internal router endpoints return:
```json
{ "success": true, "data": <payload>, "error": null }
{ "success": false, "data": null, "error": "<message>" }
```

## LangGraph agent

### State model (`gc_agent/state.py`)
Key Pydantic models:
- `AgentState` — top-level graph state threaded through all nodes
- `Job` — a GC's construction job with open items
- `OpenItem` — tracked action tied to a job (types: quote, action, RFI, CO, sub-confirm, material, decision, approval, follow-up)
- `Draft` — ready-to-send communication prepared by the agent (types: CO, RFI, sub-message, follow-up, owner-update, material-order, transcript-review)

### Node pipeline (`gc_agent/nodes/`)
```
ingest → recall_context → extract_job_scope → clarify_missing
       → calculate_materials → generate_quote → update_memory
       → followup_trigger → send_and_track
```
Additional nodes: `parse_update`, `update_state`, `flag_risks`, `draft_actions`, `generate_briefing`, `query_handler`, `parse_call_transcript`

Nodes are **lazily imported** via `gc_agent/nodes/__init__.py`. Each node is an `async def` that accepts `AgentState` and returns `dict[str, Any]` matching AgentState fields.

### Adding a new node
1. Create `gc_agent/nodes/my_node.py` with `async def my_node(state: AgentState) -> dict[str, Any]`.
2. Register it in `gc_agent/nodes/__init__.py` `_NODE_MODULES` dict.
3. Wire it into `gc_agent/graph.py`.

## Database (`supabase/`)

Migrations are numbered `001`–`021` and must be applied in order. Core tables:

| Table | Purpose |
|---|---|
| `gc_users` | GC accounts (Clerk user ID, phone number) |
| `jobs` | Construction jobs per GC |
| `open_items` | Tracked action items per job |
| `draft_queue` | Pending agent-generated drafts for human review |
| `update_log` | Log of every inbound input processed |
| `briefing_log` | Daily briefing delivery status |
| `call_transcripts` | Stored voice call transcripts |
| `quotes` / `quote_drafts` | Quote lifecycle |
| `voice_call_sessions` | Real-time voice session state |

All SQL query logic lives in `gc_agent/db/queries.py`. Do not write ad-hoc Supabase queries inline in routers — add to `queries.py` and call from there.

## LLM / AI provider

The `anthropic.py` shim at the repo root emulates the Anthropic SDK interface but routes calls to OpenAI. Node files that `from anthropic import AsyncAnthropic` will pick up this shim automatically (it is on the Python path before the real package).

- Set `OPENAI_API_KEY` to configure the LLM provider.
- Set `OPENAI_MODEL` to select the model (default: `gpt-4.1-mini`).
- `generate_quote.py` specifically uses `claude-sonnet-4-20250514` as `MODEL_NAME` but reads the key from `OPENAI_API_KEY`.
- Prompt templates live exclusively in `gc_agent/prompts.py` (`PROMPTS_VERSION = "5.0"`). Do not embed prompts in node files.

## Auth conventions

- **Internal routes** use `Depends(get_current_gc)` from `gc_agent/auth.py`, which validates the Clerk JWT and returns the Clerk user ID string.
- **Public routes** use a separate API-key check in `gc_agent/api/auth.py`.
- Never skip auth on any endpoint that touches GC data.

## Frontend conventions

- All views are in `frontend/src/components/<domain>/`.
- Global state is in `frontend/src/store/appStore.ts` (Zustand). Prefer React Query for server state fetches.
- API calls are in `frontend/src/api/` — one file per domain.
- Types are in `frontend/src/types/index.ts` — add new types there.
- Tailwind design tokens: use `var(--bg)`, `var(--line)`, etc. from `globals.css`, not raw hex values.
- Do **not** use Framer Motion in components that are eagerly loaded in the router (causes TDZ crashes; see commit `cc6f171`).
- Routes: `/ → /today`, `/queue/:id`, `/quotes/:id`, `/jobs/:id`, `/analytics`

## Testing

### Backend
```bash
pytest tests/
```
Tests are in `tests/`. Use `pytest-asyncio` for async tests. Fixtures are in `tests/` root files; mock data in `gc_agent/tools/beta_fixtures.py` and `gc_agent/tools/phase1_fixtures.py`.

### Frontend
```bash
npm --prefix frontend run test:run   # vitest unit tests
npm --prefix frontend run typecheck  # TypeScript check
npm --prefix frontend run test:e2e   # Playwright e2e
```

## Deployment

| Target | Platform | Trigger |
|---|---|---|
| Backend | Railway (NIXPACKS) | GitHub Actions on push to `main` |
| Frontend | Vercel | Vercel Git integration on push to `main` |
| Landing site | Vercel | Vercel Git integration on push to `main` |

CI runs `pytest tests/` before deploying the backend. The workflow is in `.github/workflows/deploy.yml`.

Health check endpoint: `GET /health` (used by Railway restart policy).

## Scheduler

APScheduler runs inside the FastAPI process. Key jobs:
- **Daily briefing** — fires at `BRIEFING_HOUR` (default 6 AM) — generates and delivers a WhatsApp briefing to each active GC.
- **Follow-up processor** — runs periodically — calls `process_due_followups` to trigger overdue follow-up open items.

## Telemetry

`gc_agent/telemetry.py` provides:
- `trace_node_execution(name)` — decorator that logs node latency and model usage to Supabase
- `log_ingress_trace(...)` — records inbound input metadata
- `prompt_hash(text)` — stable SHA-256 hash for prompt version tracking
- `record_model_usage(...)` — captures token usage in the current async context

Every inbound request should carry a `trace_id` (UUID). Trace IDs flow from ingress through nodes and are stored on queue items, open items, and update log entries.

## Voice path

1. Twilio calls `/webhook/twilio/voice` on inbound call.
2. `voice_runtime.py` manages the session state machine (`upsert_voice_session`, `plan_voice_session`, `apply_voice_plan`).
3. Real-time audio streams via WebSocket to Deepgram (`voice_streaming.py` — `DeepgramLiveBridge` for STT, `DeepgramTTSBridge` for TTS).
4. When the call ends, the transcript is stored and processed via `nodes/parse_call_transcript.py`.
5. The processed transcript surfaces in the queue for human review.

## Key conventions

- **No inline SQL** — all database access goes through `gc_agent/db/queries.py`.
- **No prompt strings in node files** — all prompts live in `gc_agent/prompts.py`.
- **Pydantic for all boundaries** — use `BaseModel` for request/response bodies and state objects. No raw dicts at API boundaries.
- **`from __future__ import annotations`** at the top of every Python file.
- **Trace IDs everywhere** — generate a `uuid4().hex` trace ID at ingress and thread it through all downstream operations.
- **Never commit secrets** — real keys go in `.env` (gitignored). Templates in `.env.example` only.
- **`DatabaseError`** is the canonical exception from `gc_agent/db/queries.py`; catch it at the router layer and return a structured error response.
- Frontend API responses must be unwrapped from the `{ success, data, error }` envelope before passing to state.
