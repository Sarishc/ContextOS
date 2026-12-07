<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg" />
  <img src="docs/assets/banner-light.svg" width="100%" alt="ContextOS: query internal knowledge and let the model call tools. Open source prototype. Architecture: React and TypeScript UI, FastAPI with rate limits and metrics, Gemini function calling, MiniLM embeddings with FAISS, Celery, Redis and PostgreSQL." />
</picture>

**ContextOS answers questions about a team's internal documents with cited sources, and can call tools (search, read-only SQL, tickets, messages) on the user's behalf.**

| | |
| :-- | :-- |
| **Status** | Open-source prototype. Not deployed. The Jira and Slack tools run against in-memory mocks |
| **Stack** | React 19 · TypeScript · Vite · FastAPI · Gemini API · sentence-transformers · FAISS · PostgreSQL · Redis · Celery |
| **CI** | Frontend build + `npm audit`, backend compile check ([workflow](.github/workflows)) |
| **Docs** | [Backend architecture](backend/ARCHITECTURE.md) · [RAG pipeline](backend/RAG_PIPELINE.md) · [Gemini integration](backend/GEMINI_INTEGRATION.md) · [Observability](backend/OBSERVABILITY.md) |

## The problem

Answers about how a team works live in docs, tickets, chat threads and databases. Search finds documents; it doesn't answer the question, and it can't take the next step. ContextOS puts a retrieval pipeline and a tool-calling agent behind one chat interface. Every answer shows its sources, and every tool call is recorded.

## What it does

- **Document ingestion and semantic search:** text is chunked, embedded with `all-MiniLM-L6-v2` and indexed in FAISS. See [`chunking_service.py`](backend/app/services/chunking_service.py), [`embedding_service.py`](backend/app/services/embedding_service.py) and [`vector_store.py`](backend/app/services/vector_store.py).
- **Gemini function-calling agent:** the model picks tools and the backend executes them ([`gemini_agent.py`](backend/app/services/gemini_agent.py), [`gemini_tools.py`](backend/app/services/gemini_tools.py)). The tools are:
  - `search_knowledge_base`
  - `execute_safe_sql` and `get_database_tables`
  - Jira tools: get, search and create a ticket
  - Slack tools: search, read channel and post
- **Read-only SQL guard:** a query must start with `SELECT`, must not match a denylist of write and DDL patterns, and is capped at 2,000 characters before it runs ([`safe_sql.py`](backend/app/services/safe_sql.py)).
- **Agent for the UI:** the chat interface calls `/agent/query`, which retrieves RAG context first and then calls the Gemini function-calling agent ([`agent_v2.py`](backend/app/api/endpoints/agent_v2.py)). An older keyword-routed agent with no LLM call is still served at `/agent/v1/chat` ([`agent/rag_agent.py`](backend/app/services/agent/rag_agent.py)).
- **Background work:** ingestion and long jobs run on Celery with Redis ([`celery_app.py`](backend/app/services/celery_app.py), [`tasks.py`](backend/app/services/tasks.py)).
- **Operations:**
  - Liveness and readiness probes.
  - Prometheus metrics.
  - Gemini token and cost tracking.
  - Per-client rate limiting ([`core/`](backend/app/core)).

## Architecture

```mermaid
flowchart LR
  UI["React UI<br/>chat · data viewer"] -->|/api/v1/agent/query| CTX["RAG context first"] --> GA["Gemini agent<br/>function calling"]
  CLIENT["API client"] -->|/api/v1/agent/v1/query| GA
  CLIENT -->|/api/v1/agent/v1/chat| KA["Keyword agent<br/>no LLM call"]
  CTX --> RAG
  KA --> RAG
  GA --> TOOLS["Tools<br/>search · safe SQL · Jira* · Slack*"]
  TOOLS --> RAG["Retrieval<br/>MiniLM → FAISS"]
  TOOLS --> PG[("PostgreSQL")]
  API["FastAPI<br/>rate limits · metrics · health"] -.- KA & GA
  API --> CEL["Celery workers"] --> RED[("Redis")]
```

<sub>* Jira and Slack are in-memory mock services ([`mock_services.py`](backend/app/services/mock_services.py)).</sub>

## Engineering decisions

| Decision | Why | Trade-off |
| :-- | :-- | :-- |
| Retrieve first, then let Gemini call tools | Grounding context is in the prompt before the model chooses a tool | Every query pays for a retrieval, even when no document is needed |
| Local embeddings (MiniLM) + FAISS | No embedding API cost; runs offline | Single-node index; no metadata filtering |
| SQL tool behind a SELECT-only check and a denylist | The model can read data without being able to change it | A denylist is weaker than a SQL parser or a read-only DB role, which would be the stronger control. `ALLOWED_KEYWORDS` in `safe_sql.py` is defined but not enforced yet |
| Temperature 0 for the agent | Repeatable tool selection | Less varied answers |

## Quick start

Prerequisites: Docker, Node 20+, and a [Gemini API key](https://aistudio.google.com/apikey) for the function-calling agent.

```bash
git clone https://github.com/Sarishc/ContextOS.git && cd ContextOS

# Backend: API, PostgreSQL, Redis, Celery
cd backend
GEMINI_API_KEY=<your-key> docker compose up -d
curl localhost:8000/api/v1/health

# Frontend
cd .. && npm install
VITE_API_URL=http://localhost:8000/api/v1 npm run dev   # http://localhost:5173
```

OpenAPI docs are at `http://localhost:8000/docs`.

### Configuration

| Variable | Where | Purpose |
| :-- | :-- | :-- |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | backend (compose env) | Gemini agent, used by the UI. Without a key, the UI chat fails; only the keyword agent at `/agent/v1/chat` works |
| `DATABASE_URL` / `POSTGRES_*` | backend | PostgreSQL connection (set in `docker-compose.yml`) |
| `REDIS_HOST`, `REDIS_PORT` | backend | Cache and Celery broker |
| `VITE_API_URL` | frontend | API base URL, including `/api/v1` |

## API

All routes are under `/api/v1`.

| Method | Path | What it does |
| :-- | :-- | :-- |
| `POST` | `/agent/query` | RAG context, then the Gemini function-calling agent (used by the UI) |
| `POST` | `/agent/v1/query` | Gemini function-calling agent |
| `POST` | `/agent/v1/chat` | Keyword-routed agent, no LLM call |
| `GET` | `/agent/v1/tools` | List the registered tools |
| `POST` | `/rag/ingest` | Queue documents for ingestion (`/rag/ingest/sync` runs inline) |
| `POST` | `/rag/search` | Semantic search |
| `GET` | `/gemini/token-stats` | Token usage and cost |
| `GET` | `/health`, `/health/live`, `/health/ready` | Probes |
| `GET` | `/metrics` | Prometheus metrics |

## Testing

```bash
cd backend && make test     # pytest (scripts/test.sh)
npm run build               # type-checks and builds the UI
```

The automated test suite is thin: 3 health-check tests. Most validation so far has been manual; the reports are in [`backend/VALIDATION_FINDINGS.md`](backend/VALIDATION_FINDINGS.md).

## Security considerations

- Tool calls that change data (create ticket, post message) only reach mocks today. Wire real integrations behind explicit user confirmation.
- `execute_safe_sql` blocks write statements by pattern. Also give it a database role with read-only grants.
- Keep `GEMINI_API_KEY` in the environment, never in the repo.

## Known limitations

- Jira and Slack integrations are mocks.
- Test coverage is minimal (health checks only); there is no retrieval evaluation.
- The frontend's default `VITE_API_URL` omits `/api/v1`. Set it as shown above.
- The FAISS index lives on local disk; it is not shared across API replicas.
- Not deployed.
