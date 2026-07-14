# FASTAPI_BACKEND.md

Project preset for a **generic FastAPI backend service**. Copy this file per project and fill in the blanks; project-specific assumptions belong here, not in core templates.

## Variable values

| Variable | Value |
|---|---|
| `{PROJECT_NAME}` | (your service name) |
| `{PROJECT_TYPE}` | FastAPI backend service |
| `{IMPLEMENTATION_MODEL}` | Codex (or equivalent coding model) |
| `{REVIEW_MODEL}` | Claude Fable / Claude Code |
| `{TECH_STACK}` | Python, FastAPI, Pydantic, pytest, httpx. Add DB/ORM (e.g. SQLAlchemy + Alembic) only when the roadmap phase requires it. |
| `{TEST_COMMAND}` | `pytest -v` |

## Suggested phase roadmap

| Phase | Scope |
|---|---|
| Phase 0 | Local prototype: app skeleton, health endpoint, core domain logic behind a service layer, in-memory or mock persistence, no auth |
| Phase 1 | Real persistence (DB + migrations), auth, deployment target |
| Phase 2 | Integrations (external APIs, background jobs) |

## `{ARCHITECTURE_CONTEXT}`

- Route handlers stay thin; business logic lives in a service layer.
- Pydantic models define request/response and domain schemas.
- External dependencies (DB, third-party APIs) sit behind swappable interfaces so Phase 0 can run on mocks/in-memory implementations.
- The app must start and its health endpoint respond without secrets present.

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not add a frontend framework (React, Vue, Next.js).
- Do not add Kubernetes or microservices.
- Do not add auth, DB, or external integrations before their phase.
- Do not add new dependencies without listing them in your response.
- Keep the app runnable locally without secrets (mock/in-memory mode).
```

## `{KNOWN_RISKS}`

- Business logic leaking into route handlers, making later phases require rewrites.
- Premature infrastructure (queues, caches, containers) before a real need.
- Config/env handling that breaks local no-secrets startup.
- Unbounded external API calls once integrations arrive — design usage limits early.

## `{QA_CHECKLIST}` additions

- `uvicorn` starts with no `.env`; health endpoint returns 200.
- Endpoints have tests via `httpx`/`TestClient`, including failure responses (4xx paths).
- `.env.example` matches the variables the code actually reads.
- OpenAPI docs (`/docs`) reflect the real API surface.
