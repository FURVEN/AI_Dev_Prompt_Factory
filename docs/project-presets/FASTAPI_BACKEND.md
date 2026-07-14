# FASTAPI_BACKEND.md

Project preset for a **generic FastAPI backend service**. Copy this file per project and fill in the blanks; project-specific assumptions belong here, not in core templates.

> **Archetype only.** Do not use this file directly in a generated prompt. Copy it, replace every sentinel, and add concrete phase exit criteria.

## Variable values

| Variable | Value |
|---|---|
| `{PROJECT_NAME}` | (your service name) |
| `{PROJECT_TYPE}` | FastAPI backend service |
| `{IMPLEMENTATION_MODEL}` | Codex (or equivalent coding model) |
| `{REVIEW_MODEL}` | Claude Fable / Claude Code |
| `{TECH_STACK}` | Python, FastAPI, Pydantic, pytest, httpx. Add DB/ORM (e.g. SQLAlchemy + Alembic) only when the roadmap phase requires it. |
| `{RELATED_TEST_COMMAND}` | `python -m pytest {EXACT_TEST_PATH} -v`; replace `python` with the exact interpreter path from the approval-time worktree context |
| `{FULL_TEST_COMMAND}` | `python -m pytest -v` using that exact interpreter |
| `{DOCS_VALIDATION_COMMAND}` | Manual review unless the concrete project defines a trusted command |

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

## `{CONSTRAINTS}`

```text
- Bind local prototypes to loopback by default; public exposure is a later deployment decision.
- Keep local startup and the full test suite offline and secret-free unless the current phase explicitly approves an integration.
- Dependency add/update/remove/resolve/lock/install work requires a separate,
  human-approved `DEPENDENCY_CHANGE_PROMPT.md` ticket completed first.
- Do not enable debug mode or permissive cross-origin access outside an explicitly scoped local-development setting.
```

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not add a frontend framework (React, Vue, Next.js).
- Do not add Kubernetes or microservices.
- Do not add auth, DB, or external integrations before their phase.
- Do not add, update, remove, resolve, lock, or install dependencies outside the
  dedicated dependency ticket.
- Keep the app runnable locally without secrets (mock/in-memory mode).
```

## `{KNOWN_RISKS}`

- Business logic leaking into route handlers, making later phases require rewrites.
- Premature infrastructure (queues, caches, containers) before a real need.
- Config/env handling that breaks local no-secrets startup.
- Unbounded external API calls once integrations arrive — design usage limits early.

## Security review context to concretize

- `{DATA_CLASSIFICATION}`: name every request/response/file/log data class and whether it may enter model prompts or CI artifacts.
- `{TRUST_BOUNDARIES}`: client → route → service → dependency, plus any file, model, DB, queue, or external API boundary in the current phase.
- `{DEPLOYMENT_CONTEXT}`: Phase 0 defaults to loopback/no-secrets; replace with the exact host, proxy, origin, and environment when deployment is approved.
- `{APPROVED_CONTROLS}`: request limits, validation, timeouts, sensitive-log policy, host/origin policy, and dependency checks actually present now.
- `{KNOWN_EXCEPTIONS}`: none by archetype. A concrete exception requires a designated human approver, actual explicit decision, narrow scope, compensating controls, and an address-by date/phase/event.

## `{QA_CHECKLIST}` additions

- `uvicorn` starts with no `.env`; health endpoint returns 200.
- Endpoints have tests via `httpx`/`TestClient`, including failure responses (4xx paths).
- `.env.example` matches the variables the code actually reads.
- OpenAPI docs (`/docs`) reflect the real API surface.
