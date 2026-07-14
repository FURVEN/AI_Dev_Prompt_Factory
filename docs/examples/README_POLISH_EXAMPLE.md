# README_POLISH_EXAMPLE.md

A filled example of [`README_POLISH_PROMPT.md`](../templates/README_POLISH_PROMPT.md) using the [`AI_RECEIPT_TO_VOUCHER`](../project-presets/AI_RECEIPT_TO_VOUCHER.md) preset.

The prompt supplies the verified state and commands, constrains the exact file, and requires an explicit list of claims deliberately not made.

```markdown
# README Polish Prompt

## Ticket ID

T0-D01

## Project / phase

AI Receipt-to-Voucher Automation (portfolio-oriented FastAPI service) — Phase 0: Local Prototype

## Goal

Align README.md with the verified mock-based local prototype without overstating planned capabilities.

## Verified current state

- FastAPI app with health, documented receipt input, voucher draft output, and Excel export.
- MockExtractor, account recommendation, amount validation, voucher generation, and Excel export are implemented.
- Job, local-storage, and usage components are explicitly local prototype adapters.
- The offline pytest suite passes without API keys.
- Auth, database, object storage, real OCR/LLM, deployment, and ERP integration are not implemented.

Treat this as the maximum claim set. If repository evidence disagrees, make the smaller claim and report the mismatch.

## Verified run and test commands

- `python -m venv .venv`
- Windows activation: `.venv\Scripts\Activate.ps1`
- `python -m pip install -r requirements.txt`
- `uvicorn app.main:app --host 127.0.0.1 --reload`
- `pytest -v`

## Files to create

(none)

## Files to modify

- README.md

Do not change code, tests, configuration, generated artifacts, or any other documentation file.

## Key messages

- The author extends RPA experience into AI automation.
- The current local system turns mock OCR-style receipt input into structured fields, voucher drafts, and Excel output.
- MockExtractor keeps the prototype runnable without keys and is the planned swap point for later OCR/LLM work.
- Private beta, real OCR/LLM, and ERP/RPA integration are roadmap phases, not current features.

## Required structure

1. Title and one-line pitch
2. Implemented today (explicitly mock-based)
3. Current architecture
4. Verified local setup, run, and test commands
5. Planned roadmap by Phase 1/2/3
6. Limitations and what the project demonstrates

## Acceptance criteria

- Every capability is either verified current behavior or labeled Planned.
- Setup, run, and test commands exactly match the verified commands above.
- Real OCR/LLM, tax validation, production storage, beta users, and ERP/SAP are never described as implemented.
- The first screenful communicates the RPA-to-AI-automation story and the mock boundary.
- Only README.md changes.

## Documentation validation

Manual review — confirm headings, relative links, commands, and every Implemented/Planned claim against repository evidence; no automated docs command exists.

## Non-goals

- Changing application behavior, dependencies, tests, configuration, or roadmap scope.
- Adding screenshots, metrics, architecture diagrams, or deployment instructions.

## Do not do

- Do not present the project as tax advice or tax-law validation.
- Do not invent users, accuracy, benchmarks, screenshots, or production claims.
- Do not blur mock extraction with real OCR/LLM.

## Final response format

1. Changed files
2. Summary
3. Acceptance criteria status
4. Manual documentation validation result
5. Claims deliberately not made
6. Repository/documentation mismatches not fixed
7. Next recommended one-goal ticket
```
