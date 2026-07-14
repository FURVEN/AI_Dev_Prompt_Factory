# T0_PROJECT_SCAFFOLD_EXAMPLE.md

A filled example of [`CODEX_IMPLEMENTATION_PROMPT.md`](../templates/CODEX_IMPLEMENTATION_PROMPT.md) using the [`AI_RECEIPT_TO_VOUCHER`](../project-presets/AI_RECEIPT_TO_VOUCHER.md) preset.

The ticket deliberately creates only a runnable health-check scaffold. Service modules and the MockExtractor are separate tickets so “one prompt = one goal” remains credible.

> A scaffold prompt is sent only after a human explicitly decides to create the application in its own repository.

```markdown
# Implementation Prompt

## Ticket ID

T0-01

## Phase / scope boundary

Phase 0: Local Prototype

Anything belonging to a later phase is out of scope for this ticket.

## Goal

Create a minimal FastAPI health-check scaffold that starts locally without secrets.

## Context

Project: AI Receipt-to-Voucher Automation — a portfolio-oriented FastAPI service.
Tech stack: Python, FastAPI, Pydantic, pytest, and httpx. No OCR/LLM SDK.

Architecture context:
Keep route handlers thin. Business services will be added in later Phase 0 tickets; this ticket establishes only the application entry point and health check.

Standing constraints:
- Bind local development to loopback by default.
- Startup and tests must work without `.env`, API keys, network, database, or object storage.
- Add only the dependencies required by the health endpoint and its test.

Background:
The target application repository is empty. Its first checkpoint must be runnable and independently testable before domain modules are introduced.

Current state:
No application files exist.

## Files to create

- app/__init__.py
- app/main.py
- tests/test_health.py
- requirements.txt
- .env.example
- .gitignore
- README.md

## Files to modify

(none)

Every path above is relative to the target application repository. Do not create or modify any other file.

## Detailed instructions

1. Define a FastAPI application in `app/main.py`.
2. Add `GET /health`, returning status 200 and exactly `{"status": "ok"}`.
3. Add one offline test using FastAPI's test client or httpx-compatible test transport.
4. List only the direct runtime/test dependencies needed by this ticket in `requirements.txt`; report every added dependency and why it is needed.
5. Set `EXTRACTOR_MODE=mock` in `.env.example` as documentation only. The app must not require it yet.
6. Ignore `.env`, virtual environments, Python caches, test caches, coverage output, and build artifacts in `.gitignore`.
7. Keep README content to verified install, run, and test commands. Do not claim receipt extraction or voucher features exist.

## Acceptance criteria

- `uvicorn app.main:app --host 127.0.0.1` starts without `.env` or API keys.
- `GET /health` returns 200 and exactly `{"status": "ok"}`.
- The focused health test and the complete suite pass offline.
- No receipt, voucher, OCR, auth, database, storage, or frontend logic exists.
- `.env` and common local/generated Python artifacts are ignored.

## Verification commands

Run the smallest relevant check first:

pytest tests/test_health.py -v

Run the complete established suite last:

pytest -v

Include exit codes and redacted output for both commands.

## Non-goals

- Domain schemas, services, MockExtractor, receipt input, voucher generation, and Excel export.
- Auth, persistence, deployment, usage tracking, real OCR/LLM, or ERP integration.
- Frontend, Docker, queues, caches, or background jobs.

## Do not do

- Do not add React, Vue, Next.js, Kubernetes, payment, SAP, or ERP features.
- Do not call an external service or require a secret.
- Do not add a database, object storage, or real OCR/LLM SDK.
- Do not create speculative service stubs “for later.”
- Do not touch files outside the declared lists.

## Final response format

1. Changed files
2. Summary of changes and dependencies added
3. Acceptance criteria status
4. Focused and full-suite results with exit codes and redacted output
5. Known limitations
6. Next recommended one-goal ticket
```
