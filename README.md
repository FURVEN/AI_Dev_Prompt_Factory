# AI Development Prompt Factory

A reusable prompt-generation system for AI-assisted software development.

This repository is **not an application**. It is a library of Markdown prompt templates, model profiles, project presets, and review rubrics that turn rough project ideas into small, bounded, testable implementation prompts for coding models such as Codex and Claude Code.

## Why this exists

Coding models produce their best work when given small tickets with explicit scope, files, acceptance criteria, and prohibitions — and their worst work when asked to "build the app". Writing that kind of disciplined prompt by hand, every time, is the bottleneck.

This factory removes the bottleneck by capturing strong development-instruction patterns once — decomposition rules, scope-control rules, testing expectations, bugfix discipline, review criteria, QA checklists — and reusing them across every project.

It does **not** claim to transfer one model's intelligence into another. It captures *instruction patterns* that make any capable coding model perform better.

## How the two model roles work

| Role | Typical models | Used for |
|---|---|---|
| **Review model** | Claude Fable / Claude Code | decomposition, architecture review, scope reduction, risk identification, final QA, generating the next implementation prompt |
| **Implementation model** | Codex-style coding models | implementing one ticket, fixing one bug, adding tests, refactoring, polishing docs |

The review model plans and inspects; the implementation model executes one bounded ticket at a time. Every review prompt ends by producing the next paste-ready implementation prompt, so the loop never stalls.

## Repository layout

```
CLAUDE.md                     Rules for AI assistants working on this repo
README.md                     This file
docs/
  PROMPT_FACTORY.md           Operating manual: variables, workflow, template selection
  templates/                  Core project-agnostic prompt templates
  model-profiles/             How to prompt each class of model
  project-presets/            Project-specific values (the ONLY place for them)
  rubrics/                    Criteria for judging prompts and model output
  examples/                   Fully filled-in example prompts
```

## How project presets work

Core templates contain variables like `{PROJECT_NAME}`, `{TECH_STACK}`, `{DO_NOT_DO}`, `{TEST_COMMAND}`. A **preset** in `docs/project-presets/` supplies the values for one project: its phase roadmap, standing prohibitions, architecture context, and default test command.

To generate a prompt: pick a template, fill the project-wide variables from the preset, fill the ticket-specific variables by hand (or ask the review model to fill them), and paste the result into the implementation model. Project-specific assumptions never live in templates — only in presets.

## How to use the templates

1. Open the template that matches the task (see the selection table in `docs/PROMPT_FACTORY.md`).
2. Copy the fenced template block.
3. Replace every `{VARIABLE}` — project-wide values come from the preset, ticket values from your ticket definition. A prompt with unfilled variables is not sent.
4. Paste into the target model.
5. Check the result against the matching rubric in `docs/rubrics/`.

## Example workflow

1. **Define a project preset** — create `docs/project-presets/{PROJECT_NAME}.md` with the roadmap, tech stack, standing prohibitions, and test command.
2. **Generate a ticket** — with the review model, break the next goal into one-goal tickets.
3. **Ask the review model to review scope** — `CLAUDE_DESIGN_REVIEW_PROMPT.md` or `CLAUDE_SCOPE_REDUCTION_PROMPT.md`.
4. **Ask the implementation model to implement** — `CODEX_IMPLEMENTATION_PROMPT.md`, one ticket at a time.
5. **Ask the implementation model to test** — `CODEX_TEST_PROMPT.md` (production code untouched).
6. **Ask the review model to perform QA** — `FINAL_QA_PROMPT.md`, repeating fix → QA until clean.

Bugs found along the way go through `CODEX_BUGFIX_PROMPT.md` (root cause first, minimal fix, no features). Structural cleanup goes through `CODEX_REFACTOR_PROMPT.md` (zero behavior change).

## Supported project types

The templates are deliberately project-agnostic and are exercised by presets for: Python automation tools, FastAPI backends, AI API wrappers, RPA-adjacent automation, portfolio MVPs, private beta services, and internal tools. Adding a new project type means adding one preset file — never editing a core template.
