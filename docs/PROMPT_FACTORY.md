# PROMPT_FACTORY.md

Operating manual for the AI Development Prompt Factory.

This document defines how to combine **core templates** (`docs/templates/`), **project presets** (`docs/project-presets/`), and **rubrics** (`docs/rubrics/`) to generate small, bounded, testable prompts for coding models.

---

## 1. Purpose and division of labor

- **Review model** (`{REVIEW_MODEL}`, e.g. Claude Fable / Claude Code): project decomposition, architecture review, scope reduction, risk identification, final QA, and generating the next implementation prompt.
- **Implementation model** (`{IMPLEMENTATION_MODEL}`, e.g. a Codex-style coding model): implementing one ticket, fixing one bug, adding tests, refactoring, polishing documentation.
- All work is split into **tickets**. One prompt = one ticket = one goal.
- No model is ever asked to build the entire product at once.

## 2. Usage principles

1. **One goal per prompt.** If `{GOAL}` needs two sentences, split the ticket.
2. **Name the files.** Never send a prompt with an empty `{FILES_TO_CREATE}` / `{FILES_TO_MODIFY}`, and never write "whatever files you need".
3. **Verifiable acceptance criteria.** "Works correctly" is not a criterion; each item must be checkable.
4. **Always include a test command.** The implementation model runs `{TEST_COMMAND}` itself and pastes real output.
5. **Always include prohibitions.** `{DO_NOT_DO}` combines the preset's standing prohibitions with ticket-specific ones.
6. **State the phase.** `{PHASE}` marks the current scope boundary; work from a later phase never enters the current prompt.
7. **Correct scope expansion immediately.** If the implementation model expands scope, do not accept the result — run `CLAUDE_SCOPE_REDUCTION_PROMPT.md` and send the corrective prompt it produces.
8. **Specify the response format.** `{FINAL_RESPONSE_FORMAT}` defaults to: changed files / summary / test results / known limitations / next recommended ticket.

## 3. Variables

Project-wide variables (values come from the project preset):

| Variable | Meaning |
|---|---|
| `{PROJECT_NAME}` | The project's name |
| `{PROJECT_TYPE}` | e.g. FastAPI backend, Python automation tool, RPA-adjacent tool, private beta service |
| `{TARGET_MODEL}` | The model the generated prompt will be pasted into |
| `{IMPLEMENTATION_MODEL}` | The coding model used for implementation tickets |
| `{REVIEW_MODEL}` | The model used for design review, scope control, and QA |
| `{TECH_STACK}` | Languages, frameworks, key libraries |
| `{ARCHITECTURE_CONTEXT}` | Module/layer structure the implementation must respect |
| `{CONSTRAINTS}` | Standing project constraints (runtime, dependencies, environment) |
| `{KNOWN_RISKS}` | Risks the reviewer should always weigh |
| `{TEST_COMMAND}` | Default verification command |
| `{DO_NOT_DO}` | Standing prohibitions, plus ticket-specific additions |

Ticket-level variables (filled per prompt):

| Variable | Meaning | How to write it |
|---|---|---|
| `{PHASE}` | Current phase / scope boundary | Copy from the preset roadmap, e.g. `Phase 0: Local Prototype` |
| `{TICKET_ID}` | Ticket number | Prefix with the phase, e.g. `T0-01` |
| `{GOAL}` | Single goal of this ticket | One sentence; two goals = two tickets |
| `{BACKGROUND}` | Why this ticket exists | Prior tickets, motivation |
| `{CURRENT_STATE}` | What actually exists right now | Implemented vs stubbed vs planned |
| `{FILES_TO_CREATE}` | Files to create | Exact paths |
| `{FILES_TO_MODIFY}` | Files to modify | Exact paths; nothing outside the list |
| `{TARGET_MODULES}` | Modules under test/refactor | Used by test and refactor templates |
| `{DETAILED_INSTRUCTIONS}` | Implementation detail | Down to function/class level, with input/output shapes |
| `{ACCEPTANCE_CRITERIA}` | Completion criteria | Verifiable checklist |
| `{NON_GOALS}` | Explicitly out of scope for this ticket | Prevents "helpful" additions |
| `{FINAL_RESPONSE_FORMAT}` | Required response structure | Default in §2.8 |

Bugfix-only variables (used by `CODEX_BUGFIX_PROMPT.md`):

| Variable | Meaning |
|---|---|
| `{ERROR_MESSAGE}` | Full error message / traceback, never summarized |
| `{FAILED_COMMAND}` | The command that failed |
| `{EXPECTED_BEHAVIOR}` | What should have happened |
| `{RECENT_CHANGES}` | What changed just before the failure (ticket/files) |
| `{FILES_RELATED_TO_ERROR}` | Files plausibly involved |

## 4. Template selection

| Situation | Template | Target model |
|---|---|---|
| Implement a new feature ticket | `templates/CODEX_IMPLEMENTATION_PROMPT.md` | `{IMPLEMENTATION_MODEL}` |
| Fix a failing test / runtime error | `templates/CODEX_BUGFIX_PROMPT.md` | `{IMPLEMENTATION_MODEL}` |
| Add tests | `templates/CODEX_TEST_PROMPT.md` | `{IMPLEMENTATION_MODEL}` |
| Structural cleanup, zero behavior change | `templates/CODEX_REFACTOR_PROMPT.md` | `{IMPLEMENTATION_MODEL}` |
| Design / architecture review | `templates/CLAUDE_DESIGN_REVIEW_PROMPT.md` | `{REVIEW_MODEL}` |
| Scope has grown beyond the phase | `templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md` | `{REVIEW_MODEL}` |
| README / docs polish | `templates/README_POLISH_PROMPT.md` | `{IMPLEMENTATION_MODEL}` |
| Pre-release final check | `templates/FINAL_QA_PROMPT.md` | `{REVIEW_MODEL}` |

When it's ambiguous:

- "Fix the bug **and** add a feature" → forbidden. BUGFIX first, then a separate implementation ticket.
- "Refactor **and** change behavior" → forbidden. REFACTOR is behavior-invariant; behavior changes are implementation tickets.
- Implementation output includes later-phase features → SCOPE_REDUCTION review, then send its generated corrective prompt as-is.

## 5. Standard workflow

1. **Preset** — create or update the project preset in `docs/project-presets/`.
2. **Design** — define the ticket list with `{REVIEW_MODEL}`.
3. **Implement** — send one ticket via `CODEX_IMPLEMENTATION_PROMPT.md`.
4. **Verify** — check the reported test output; on failure use `CODEX_BUGFIX_PROMPT.md`.
5. **Review** — every few tickets, run `CLAUDE_DESIGN_REVIEW_PROMPT.md` against `docs/rubrics/SCOPE_CONTROL_RUBRIC.md`.
6. **Clean up** — `CODEX_REFACTOR_PROMPT.md` / `CODEX_TEST_PROMPT.md` as needed.
7. **Finish** — `README_POLISH_PROMPT.md` → `FINAL_QA_PROMPT.md`, repeating fix → QA until clean.

## 6. Quality gates

Judge every generated prompt and every model response against the rubrics:

- `rubrics/IMPLEMENTATION_RUBRIC.md` — is an implementation prompt/result well-bounded?
- `rubrics/TESTING_RUBRIC.md` — do tests cover normal / failure / edge cases?
- `rubrics/SCOPE_CONTROL_RUBRIC.md` — has scope crept past the phase?
- `rubrics/FINAL_QA_RUBRIC.md` — is the project ready to show or release?

Fully worked examples live in `docs/examples/`.
