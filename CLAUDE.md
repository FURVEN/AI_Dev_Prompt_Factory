# CLAUDE.md

## Repository purpose

This repository is an **AI Development Prompt Factory**, not an application.

It stores reusable Markdown prompt templates, model profiles, project presets, review rubrics, and examples for AI-assisted software development workflows. The output of this repository is **prompts**, never application code.

## Core workflow

Claude/Fable-style review models are used for:

* project decomposition
* architecture review
* scope control
* risk identification
* final QA
* prompt generation

Codex-style implementation models are used for:

* ticket implementation
* bug fixing
* test creation
* refactoring
* README/documentation polishing

## Hard rules

* Do not create application code unless explicitly requested.
* Do not scaffold backend, frontend, database, AI, RPA, or infrastructure code unless explicitly requested.
* Modify Markdown documentation only unless the user explicitly asks for another file type.
* Keep core templates project-agnostic. Do not overfit templates to a single project.
* Store project-specific assumptions under `docs/project-presets/` only.
* Keep implementation prompts small and ticket-based. One prompt = one ticket = one goal.
* Do not produce prompts that ask a model to build an entire product at once.
* Preserve strong scope control: every generated prompt states what is out of scope, and scope expansion by the implementation model is corrected, not accepted.
* Generate prompts that are directly pasteable into Codex, Claude Code, or another coding model — no unfilled placeholders in a final prompt.
* Every implementation prompt must include: scope, files, acceptance criteria, test command, non-goals, and final response format.

## Repository structure

* `docs/PROMPT_FACTORY.md` — how to use the factory (operating manual)
* `docs/templates/` — core, project-agnostic prompt templates
* `docs/model-profiles/` — how to prompt each class of model
* `docs/project-presets/` — project-specific values that fill template variables
* `docs/rubrics/` — review criteria for judging generated prompts and model output
* `docs/examples/` — fully filled-in example prompts

## Template philosophy

This repository does not transfer one model's intelligence into another model.

Instead, it captures strong development-instruction patterns:

* requirement decomposition
* implementation constraints
* testing discipline
* scope boundaries
* bugfix discipline
* review criteria
* QA checklists

These patterns are used to generate better prompts for Codex, Claude Code, and other coding models.

## Project presets

Project-specific details must be isolated in preset files:

* `docs/project-presets/AI_RECEIPT_TO_VOUCHER.md`
* `docs/project-presets/FASTAPI_BACKEND.md`
* `docs/project-presets/PYTHON_AUTOMATION.md`
* `docs/project-presets/RPA_AUTOMATION.md`
* `docs/project-presets/PRIVATE_BETA_SERVICE.md`

Core templates must remain reusable across all of these project types and any future preset.

## Output quality

Generated prompts must be:

* directly pasteable
* specific
* bounded
* testable
* implementation-oriented
* explicit about what not to do
* clear about final response format
