# T0_PROJECT_SCAFFOLD_EXAMPLE.md

A fully filled-in example of [../templates/CODEX_IMPLEMENTATION_PROMPT.md](../templates/CODEX_IMPLEMENTATION_PROMPT.md) using the [AI_RECEIPT_TO_VOUCHER](../project-presets/AI_RECEIPT_TO_VOUCHER.md) preset.

The project-specific content below (receipts, vouchers, MockExtractor, service names) comes entirely from the preset — the template itself is project-agnostic.

> Note: a scaffold prompt is sent only when the user has explicitly decided to start scaffolding. Never before.

```markdown
# Implementation Prompt

## Ticket ID

T0-01

## Phase / scope boundary

Phase 0: Local Prototype

Anything belonging to a later phase is out of scope for this ticket.

## Goal

Create the minimal project scaffold for the "AI Receipt-to-Voucher Automation" local prototype: a FastAPI app skeleton with a service layer, a MockExtractor, and a health endpoint, runnable locally without any API keys.

## Context

Project: AI Receipt-to-Voucher Automation — a portfolio-oriented FastAPI service that converts receipt/tax-invoice data into structured voucher drafts and Excel closing outputs.
Tech stack: Python, FastAPI, Pydantic, pytest, httpx, openpyxl.

Architecture context:
Service-layer architecture. The service layer will later grow these modules: extractor, account_recommender, amount_validator, voucher_generator, excel_exporter, job_service, storage_service, usage_service. In this ticket, only create extractor.py (MockExtractor) and empty-but-importable stubs for the rest.

Background:
This is a new empty repository. Phase 0 is a mock-based local prototype only. Real OCR/LLM, auth, database, and deployment are out of scope.

Current state:
Empty repository.

## Files to create

- app/main.py
- app/services/__init__.py
- app/services/extractor.py
- app/services/account_recommender.py (stub)
- app/services/amount_validator.py (stub)
- app/services/voucher_generator.py (stub)
- app/services/excel_exporter.py (stub)
- app/services/job_service.py (stub)
- app/services/storage_service.py (stub)
- app/services/usage_service.py (stub)
- app/models/schemas.py
- tests/test_health.py
- tests/test_extractor.py
- requirements.txt
- .env.example
- README.md (minimal run instructions only)

## Files to modify

(none — new repository)

Do not create or modify any file outside these two lists. If you believe another
file must change, stop and report it under "Known limitations" instead of
changing it.

## Detailed instructions

1. app/main.py: FastAPI app with a GET /health endpoint returning {"status": "ok"}.
2. app/services/extractor.py: define an Extractor interface (abstract base class or Protocol) with an extract(input) method, and a MockExtractor implementation that returns a fixed, realistic receipt payload (vendor name, date, line items with amounts, VAT, total) without calling any external API.
3. app/models/schemas.py: Pydantic models for the receipt extraction result and a voucher draft (leave voucher draft minimal; it will be extended in a later ticket).
4. Stub service files: each contains a class with a docstring describing its future responsibility and no logic. They must be importable.
5. requirements.txt: fastapi, uvicorn, pydantic, pytest, httpx, openpyxl only. No LLM/OCR SDKs.
6. .env.example: placeholder keys with comments, e.g. EXTRACTOR_MODE=mock. The app must run when .env is absent.
7. tests/test_health.py: assert GET /health returns 200 and {"status": "ok"}.
8. tests/test_extractor.py: assert MockExtractor returns a payload that validates against the Pydantic schema.
9. README.md: only "how to install and run locally" (venv, pip install, uvicorn command, pytest command). No feature claims.

## Acceptance criteria

- `uvicorn app.main:app` starts with no .env file and no API keys.
- GET /health returns 200.
- MockExtractor returns schema-valid mock data deterministically.
- All service modules import without error.
- `pytest -v` passes with at least 2 tests.

## Test command

pytest -v

Run this command yourself and paste the real output in your final response.

## Non-goals

The following are explicitly NOT part of this ticket:

- Voucher generation logic and Excel export logic (separate tickets).
- Auth, database, object storage, usage tracking (Phase 1).
- Real OCR/LLM API calls (Phase 2).

## Do not do

- Do not add React, Vue, or Next.js.
- Do not add Kubernetes.
- Do not add payment features.
- Do not implement SAP/ERP integration.
- Do not implement real OCR/LLM API calls.
- Keep MockExtractor available.
- Keep the app runnable without API keys in local mode.
- Do not add Docker unless explicitly requested.

Do not expand scope beyond this ticket. One ticket, one goal. If you finish
early, stop — do not add "obvious next steps" on your own.

## Final response format

1. Changed files
2. Summary of changes
3. Test results — paste real output
4. Known limitations
5. Next recommended ticket
```
