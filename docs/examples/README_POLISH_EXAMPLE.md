# README_POLISH_EXAMPLE.md

A fully filled-in example of [../templates/README_POLISH_PROMPT.md](../templates/README_POLISH_PROMPT.md) using the [AI_RECEIPT_TO_VOUCHER](../project-presets/AI_RECEIPT_TO_VOUCHER.md) preset.

The transferable pattern: the prompt hands the model the *actual* current state and *actual* run commands, requires an Implemented/Planned boundary in every section, and asks for a list of claims deliberately not made — an overstatement guard that works for any project.

```markdown
# README Polish Prompt

## Project / phase

AI Receipt-to-Voucher Automation (portfolio-oriented FastAPI service) — Phase 0: Local Prototype, aiming for a later private beta

## Goal

Rewrite README.md so it accurately presents AI Receipt-to-Voucher Automation as an AI Automation portfolio project with a working mock-based local prototype, without overstating what is implemented.

## Current actual state of the project

- FastAPI app with health endpoint, receipt input flow, voucher draft output, Excel export — all mock-based.
- MockExtractor implemented; account_recommender, amount_validator, voucher_generator, excel_exporter implemented; job/storage/usage services are local stubs.
- pytest suite passes offline; no API keys used anywhere.
- No auth, no database, no real OCR/LLM, no ERP integration.

(The README must not claim more than this.)

## Actual run commands

- python -m venv .venv && .venv\Scripts\activate
- pip install -r requirements.txt
- uvicorn app.main:app --reload
- pytest -v

(The README's instructions must match these exactly.)

## Files to create or modify

- README.md only. Do not change any code, tests, or config files.

## Key messages the README must convey

- The author extends RPA experience into AI Automation.
- The system structures OCR-style text into business data (receipt → structured fields).
- It generates voucher drafts and exports Excel closing files.
- It runs fully locally with a MockExtractor, no API keys required.
- The architecture can extend into a Private Beta service (auth/DB/storage are designed-for, not built).
- Roadmap: real OCR/LLM integration (Phase 2), RPA/ERP integration (Phase 3).

## Required structure

1. Project title + one-line pitch
2. What it does today — clearly labeled "Implemented (mock-based)"
3. Architecture overview (service layer, where MockExtractor is swapped later)
4. How to run locally (matching the actual commands above)
5. Roadmap by Phase (0 / 1 / 2 / 3) — clearly labeled "Planned"
6. What this project demonstrates (portfolio framing: RPA → AI Automation)

## Do not do

- Do not claim real OCR is implemented. Extraction is mock-based today.
- Do not claim ERP/SAP integration exists. It is a roadmap item only.
- Do not present this as a tax validation service or imply tax-law compliance.
- Do not invent features, screenshots, metrics, benchmarks, or user numbers.
- Do not blur the Implemented / Planned boundary in any section.
- Do not change any file other than README.md.

## Final response format

1. Changed files
2. Summary of changes
3. Claims you deliberately did NOT make (overstatement guard)
4. Any mismatch between README and actual code that editing README alone
   could not resolve
5. Next recommended ticket
```
