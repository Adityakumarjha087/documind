# How DocuMind works

DocuMind is a retrieval-augmented generation (RAG) app: users upload documents into a workspace, the
backend splits and indexes them, and a chat endpoint answers questions from those documents with
citations to the exact chunk. This file describes how the pieces fit together; design trade-offs are in
[`docs/DECISIONS.md`](docs/DECISIONS.md).

## Architecture overview

| Part | Code | Runs on (production) |
|------|------|----------------------|
| Web app: Next.js 15 (App Router), React 19, Tailwind v4, TanStack Query, Zustand | `frontend/` | Vercel, project `documind` (<https://documind-liart-pi.vercel.app>) |
| API: FastAPI, async SQLAlchemy 2, Alembic, structlog | `backend/app` | Render web service `documind-api` (Docker, <https://documind-api-p4fe.onrender.com>) |
| Background jobs: Celery worker (ingestion, evaluation runs) | `backend/app/worker.py` | Docker Compose locally; the Render demo uses `INGESTION_MODE=inline` instead (jobs run as asyncio tasks inside the API process) |
| Database: PostgreSQL 16 with pgvector (HNSW) and full-text search (tsvector + GIN) | `backend/alembic/versions` | Hosted Postgres (Neon) |
| Broker / rate-limit store: Redis | `docker-compose.yml` | Not used by the Render demo (in-memory rate limiter in inline mode) |
| Object storage for original files: MinIO / any S3 API, or a local directory | `backend/app/storage.py` | `STORAGE_BACKEND=local` (temporary disk) on the Render demo |

The browser talks to the API directly (CORS); the frontend has no server-side API routes. The API URL is
baked into the frontend bundle at build time through `NEXT_PUBLIC_API_URL`.

## Request and data flow

```mermaid
flowchart TD
  subgraph Browser
    UI["Next.js pages<br/>(login, workspaces, chat, documents, eval, analytics, members)"]
    Store["Zustand auth store<br/>(tokens in localStorage)"]
    Q["TanStack Query cache"]
  end

  UI --> Q
  Q -- "REST + JSON<br/>Authorization: Bearer" --> API
  UI -- "POST …/messages<br/>Server-Sent Events" --> API
  Store -. "refresh on 401" .-> API

  subgraph Backend["FastAPI (backend/app)"]
    API["Routers: auth, workspaces, documents,<br/>chat, evals, analytics, health"]
    MW["Middleware: CORS, rate limit,<br/>request id + security headers"]
    Jobs["services/jobs.py<br/>enqueue_ingestion / enqueue_eval"]
    Pipe["rag/pipeline.py<br/>rewrite → retrieve → guardrail → stream"]
  end

  MW --> API
  API --> Jobs
  API --> Pipe
  Jobs -- "INGESTION_MODE=celery" --> Redis[(Redis)]
  Redis --> Worker["Celery worker<br/>ingest_document / run_eval"]
  Jobs -- "INGESTION_MODE=inline" --> Inline["asyncio task in API process"]

  Worker --> Ingest["services/ingestion.py<br/>parse → chunk → embed"]
  Inline --> Ingest
  Ingest --> Storage[("Storage<br/>S3 / MinIO / local dir")]
  Ingest --> PG[("PostgreSQL + pgvector")]
  Pipe --> PG
  Pipe --> LLM{{"LLM provider<br/>fake · OpenAI · Anthropic · Gemini · Ollama"}}
  Ingest --> EMB{{"Embedding provider<br/>hash · OpenAI · Gemini · Ollama"}}
  Pipe --> EMB
  Pipe --> RR{{"Reranker<br/>lexical · Cohere · none"}}
  API --> PG
```

### Ingestion

1. `POST /api/workspaces/{id}/documents` (multipart) or `…/documents/url` creates a `documents` row with
   status `queued` and stores the original file through `app/storage.py`.
2. `services/jobs.enqueue_ingestion` hands the document id to Celery (`documind.ingest_document`) or, in
   inline mode, to an in-process asyncio task.
3. `services/ingestion.ingest_document` moves the status through `parsing → chunking → embedding → ready`
   (or `failed` with an error message), updating `progress` so the UI can poll it:
   - `rag/parsing.py` turns PDF, DOCX, Markdown, TXT or fetched HTML into text segments with page and
     section metadata. URL fetching is SSRF-guarded (private, link-local and metadata IPs are rejected,
     including after redirects).
   - `rag/chunking.py` splits segments with the recursive (LangChain splitter) or semantic strategy and
     prepends the section heading to each chunk (a "contextual chunk header").
   - The configured embedding provider embeds every chunk; chunks are written with their vector and a
     generated `tsvector` column.
4. When a Celery worker starts it re-queues documents stuck in `queued` (lost broker messages).

### Answering a question

`POST /api/workspaces/{id}/conversations/{c}/messages` streams Server-Sent Events from
`rag/pipeline.answer_question`:

1. **Rewrite**: if the conversation has history, the LLM rewrites the follow-up into a standalone query
   (`rewrite` event).
2. **Retrieve** (`rag/retrieval.py`): a pgvector cosine search and a Postgres full-text search, each
   returning the top `RETRIEVAL_CANDIDATES`, always filtered by `workspace_id`, fused with Reciprocal Rank
   Fusion (`RRF_K`).
3. **Rerank** (`rag/rerank.py`) to the top `RETRIEVAL_TOP_K`, with scores normalised to [0, 1].
4. **Guardrail**: if the best score is below `MIN_RELEVANCE`, a fixed "insufficient context" answer is
   returned and the LLM is not called.
5. Otherwise the numbered sources are sent (`sources` event), the LLM streams the answer (`token` events),
   and a `done` event carries citations (which source numbers were cited) and token usage.
6. The user and assistant messages and a `query_logs` row (latency, tokens, estimated cost, grounded flag)
   are saved; analytics are computed from `query_logs` and `feedback`.

The frontend parses the stream in `src/lib/sse.ts` / `src/lib/use-chat-stream.ts` (a `fetch`-based SSE
reader, because `EventSource` cannot POST or send an Authorization header), renders citations as buttons,
and opens the cited chunk in the source panel via `GET …/chunks/{chunk}`.

### Authentication

- `POST /api/auth/register` and `/login` return a short-lived JWT access token and an opaque refresh token.
  Only a SHA-256 hash of the refresh token is stored (`refresh_tokens`).
- `/api/auth/refresh` rotates the refresh token; reusing an old one revokes the whole token family.
- The frontend keeps both tokens in a persisted Zustand store (`documind-auth` in localStorage) and
  `src/lib/api.ts` retries a request once after refreshing on a 401.
- Workspace access goes through membership checks in `app/deps.py`; non-members get 404 so workspace ids
  cannot be probed. Roles: `owner`, `admin`, `member`.

## Main components

### Backend (`backend/app`)

| Module | Responsibility |
|--------|----------------|
| `main.py` | App factory: CORS, rate-limit middleware, request id and security headers, router registration |
| `config.py` | All settings from environment variables; refuses unsafe production config (default JWT secret, `*` CORS, fake LLM without `DEMO_MODE`) |
| `db.py`, `models.py` | Async engine/session and the SQLAlchemy models |
| `deps.py`, `security.py` | Current-user and workspace-role dependencies; password hashing and JWTs |
| `routers/` | `auth`, `workspaces` (members, roles), `documents` (upload, URL, chunks, reindex, delete, raw search), `chat` (conversations, SSE answers, feedback), `evals`, `analytics`, `health` |
| `rag/` | Parsing, chunking, retrieval, reranking, prompts, the answer pipeline and RAGAS-style evaluation metrics |
| `llm/` | Provider protocol plus fake (offline, extractive), OpenAI, Anthropic, Gemini and Ollama LLMs; hash/OpenAI/Gemini/Ollama embedders; token pricing |
| `services/` | Ingestion and evaluation jobs and their dispatch (`jobs.py`) |
| `worker.py` | Celery app and tasks |
| `ratelimit.py` | Fixed-window limiter in Redis (in-memory fallback), stricter on auth routes |
| `seed.py`, `seed_data/` | Demo users, workspace, four documents, conversations, 14 days of analytics and a baseline eval run |

### Frontend (`frontend/src`)

| Path | Responsibility |
|------|----------------|
| `app/login`, `app/register` | Auth pages (`components/auth-form.tsx`) |
| `app/workspaces` | Picks or creates a workspace |
| `app/w/[workspaceId]/chat` | Conversation list, streaming chat, citations, source preview, feedback |
| `app/w/[workspaceId]/documents` | Upload (drag and drop), URL ingestion, library with live status |
| `app/w/[workspaceId]/eval` | Start evaluation runs and compare metrics |
| `app/w/[workspaceId]/analytics` | Query volume, latency, cost, grounded rate (admins) |
| `app/w/[workspaceId]/members` | Members and roles |
| `components/app-shell.tsx` | Sidebar navigation, workspace switcher, theme toggle, logout |
| `components/theme-toggle.tsx`, `components/providers.tsx` | `next-themes` (class strategy, OS default, stored in localStorage, no flash on load), React Query, toasts |
| `lib/` | API client with token refresh, auth store, React Query hooks, SSE parsing, citation helpers |

## Data model

| Table | Purpose |
|-------|---------|
| `users` | Accounts (email, name, password hash) |
| `refresh_tokens` | Hashed refresh tokens with a family id for reuse detection |
| `workspaces`, `memberships` | Tenants and per-workspace roles |
| `documents` | Uploaded files or URLs: source, status, progress, error, chunk strategy, page and chunk counts |
| `chunks` | Chunk text, page, section, `embedding vector(EMBEDDING_DIM)` (HNSW index) and generated `tsv` (GIN index); carries `workspace_id` for scoped retrieval |
| `conversations`, `messages` | Chat history; assistant messages keep the rewritten query, citations and a grounded flag |
| `feedback` | Thumbs up/down per message |
| `query_logs` | Per-answer latency, retrieval time, tokens, cost, provider/model, grounded flag (analytics source) |
| `eval_runs` | Evaluation runs with config, per-question results and summary metrics |

Migrations live in `backend/alembic/versions` and run automatically when the API container starts.

## External services

- **LLM providers** (optional): OpenAI, Anthropic, Google Gemini or a local Ollama server. The default
  `fake` provider is an offline extractive model, so everything works without keys.
- **Embeddings** (optional): OpenAI, Gemini or Ollama; default is an offline hashing embedder.
- **Cohere Rerank** (optional).
- **Hosting**: Vercel (frontend), Render (API), Neon (Postgres with pgvector).

## Local setup

Everything in Docker:

```bash
cp .env.example .env            # optional; defaults run offline
docker compose up -d --build    # postgres, redis, minio, backend, worker, frontend + one-off seed
```

App on <http://localhost:3000>, API docs on <http://localhost:8000/docs>. The demo account is listed in
the README.

Services by hand:

```bash
docker compose up -d postgres redis minio
cd backend && uv sync -p 3.12
uv run alembic upgrade head && uv run python -m app.seed
uv run uvicorn app.main:app --reload
uv run celery -A app.worker.celery_app worker -l INFO     # or set INGESTION_MODE=inline
cd ../frontend && npm ci && npm run dev
```

## Tests

| Suite | Command | Needs |
|-------|---------|-------|
| Backend lint, format, types | `cd backend && uv run ruff check . && uv run ruff format --check . && uv run mypy app` | nothing |
| Backend tests (unit + API integration, coverage gate 70% in CI) | `cd backend && uv run pytest --cov` | Postgres with pgvector at `TEST_DATABASE_URL` (default: the compose database `documind_test`) |
| Frontend lint, types, unit tests, build | `cd frontend && npm run lint && npm run typecheck && npm test && npm run build` | nothing |
| End-to-end (Playwright) | `cd frontend && npm run e2e` | the full stack running |

GitHub Actions (`.github/workflows/ci.yml`) runs the backend job against a pgvector service container, the
frontend job, then a Docker Compose stack with a smoke test and Playwright.

## Deployment

- **Frontend (Vercel)**: the Next.js app lives in `frontend/`. Production deploys are made from that
  directory with the API URL supplied at build time:
  `vercel deploy --prod --build-env NEXT_PUBLIC_API_URL=<api url>`. The public alias is
  <https://documind-liart-pi.vercel.app>.
- **API (Render)**: web service `documind-api`, built from `backend/Dockerfile` (root directory `backend`),
  auto-deployed from `main`. The container runs `alembic upgrade head`, seeds demo data when
  `SEED_ON_START=true`, then starts Uvicorn on `$PORT`. The free instance sleeps when idle, so the first
  request can take about a minute. Health: `/health` (liveness) and `/health/ready` (checks the database).
- **Database**: hosted Postgres with the `vector` extension, reached through `DATABASE_URL`
  (`postgres://` URLs and `sslmode` parameters are converted for asyncpg).

## Environment variables

Names only; defaults and descriptions are in the README and `backend/app/config.py`.

**Backend**: `ENVIRONMENT`, `DEMO_MODE`, `LOG_LEVEL`, `LOG_JSON`, `CORS_ORIGINS`, `DATABASE_URL`,
`REDIS_URL`, `INGESTION_MODE`, `SEED_ON_START`, `STORAGE_BACKEND`, `STORAGE_LOCAL_DIR`, `S3_ENDPOINT_URL`,
`S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET`, `S3_REGION`, `MAX_UPLOAD_MB`, `JWT_SECRET`, `JWT_ALGORITHM`,
`ACCESS_TOKEN_MINUTES`, `REFRESH_TOKEN_DAYS`, `RATE_LIMIT_ENABLED`, `RATE_LIMIT_REQUESTS`,
`RATE_LIMIT_WINDOW_SECONDS`, `RATE_LIMIT_AUTH_REQUESTS`, `LLM_PROVIDER`, `LLM_MODEL`, `LLM_MAX_TOKENS`,
`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `OLLAMA_BASE_URL`, `EMBEDDING_PROVIDER`,
`EMBEDDING_MODEL`, `EMBEDDING_DIM`, `CHUNK_STRATEGY`, `CHUNK_SIZE`, `CHUNK_OVERLAP`,
`RETRIEVAL_CANDIDATES`, `RETRIEVAL_TOP_K`, `RRF_K`, `RERANKER`, `COHERE_API_KEY`, `MIN_RELEVANCE`.

**Tests**: `TEST_DATABASE_URL`.

**Frontend**: `NEXT_PUBLIC_API_URL` (build time).

**Docker Compose only**: `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `MINIO_IMAGE`, `PUBLIC_API_URL`,
`FRONTEND_PORT`, `BACKEND_PORT`, `POSTGRES_PORT`, `REDIS_PORT`, `MINIO_PORT`, `MINIO_CONSOLE_PORT`.

The Render API service sets `CORS_ORIGINS`, `DATABASE_URL`, `DEMO_MODE`, `EMBEDDING_PROVIDER`,
`ENVIRONMENT`, `INGESTION_MODE`, `JWT_SECRET`, `LLM_PROVIDER`, `LOG_JSON`, `SEED_ON_START`,
`STORAGE_BACKEND` and `STORAGE_LOCAL_DIR`.
