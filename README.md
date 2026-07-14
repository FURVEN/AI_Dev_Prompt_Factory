# AI Development Prompt Factory

A reusable Markdown system for turning rough software ideas into small, bounded, testable prompts for coding agents.

This repository is **not an application or an example-project implementation**. Its product is a library of prompt templates, model profiles, project presets, review rubrics, and filled examples. The manual workflow is intentional: select a template, fill it from a reviewed preset and ticket, validate it, then paste it into the target model.

## Why this exists

Coding models produce their best work when given small tickets with explicit scope, files, acceptance criteria, and prohibitions — and their worst work when asked to "build the app". Writing that disciplined prompt by hand every time is the bottleneck.

This factory captures reusable instruction patterns: decomposition, phase and file boundaries, testing discipline, bugfix isolation, review criteria, QA loops, and honest Implemented/Planned labeling. It does **not** claim to transfer one model's intelligence into another.

## Model roles

| Role | Typical model class | Used for |
|---|---|---|
| **Review model** | Planning/review-oriented model or agent | decomposition, architecture review, scope reduction, risk identification, final QA, and drafting the next ticket prompt |
| **Implementation model** | Repository-capable coding model or agent | implementing one ticket, fixing one bug, adding tests, refactoring, and polishing documentation |

The review model plans and inspects; the implementation model executes one bounded ticket at a time. Model names are project preset values, not assumptions embedded in core templates.

## Repository layout

```text
CLAUDE.md                     Rules for AI assistants working on this repo
README.md                     Product overview and quick start
SECURITY.md                   Threat model and safe execution policy
CONTRIBUTING.md               Authoring, validation, Git, and versioning rules
CHANGELOG.md                  User-visible document-contract changes
docs/
  PROMPT_FACTORY.md           Operating manual and variable contract
  TEMPLATE_CATALOG.md         Template → rubric → filled-example index
  ROADMAP.md                  Implemented and recommended product phases
  templates/                  Core project-agnostic prompt templates
  model-profiles/             How to prompt each class of model
  project-presets/            Project-specific values and archetypes
  rubrics/                    Criteria for prompts and model output
  examples/                   Fully filled-in example prompts
```

See the [product roadmap](docs/ROADMAP.md) for the documentation baseline and deliberately deferred tooling phases.

## Start a project in seven steps

1. Run the [`PROJECT_INTAKE_PROMPT`](docs/templates/PROJECT_INTAKE_PROMPT.md) when the idea still has unresolved product decisions.
2. Copy [`PROJECT_PRESET_TEMPLATE.md`](docs/project-presets/PROJECT_PRESET_TEMPLATE.md) to a concrete preset, or have a designated human review and explicitly approve the intake draft. Generic presets are archetypes, not ready-to-send values.
3. Use [`TICKET_DECOMPOSITION_PROMPT`](docs/templates/TICKET_DECOMPOSITION_PROMPT.md) to turn one approved phase into exact, one-goal tickets.
4. Select and fill the task template using the [`template catalog`](docs/TEMPLATE_CATALOG.md) and [`PROMPT_FACTORY.md`](docs/PROMPT_FACTORY.md), then verify that no placeholder remains and every repository path is explicit.
5. Have a trusted orchestrator provision a clean isolated workspace at the full
   approved commit SHA, separate origin/execution staged, unstaged, untracked and
   ignored baselines, exact executable/runtime paths, and one initially empty
   bounded ticket temp/cache root. Bind every final command to those exact paths.
6. For an execution ticket, have a designated human validate the exact rendered
   core prompt and its rubrics. Hand off only the prompt headed
   `APPROVED FOR EXECUTION — see approval record` plus its authenticated external
   record. The immutable payload and append-only events must reach
   `RESERVED(PENDING) → APPROVED(actual approver/decision/time) → CLAIMED(this
   session, attempt 1)` with nonce budget `1`; review text remains `UNAPPROVED`.
7. Evaluate the result with the matching rubric and keep acceptance pending until
   the trusted orchestrator records an unchanged-origin recheck.

## How presets and templates combine

Core templates contain variables such as `{PROJECT_NAME}`, `{TECH_STACK}`, `{DO_NOT_DO}`, and `{FULL_TEST_COMMAND}`. A **concrete preset** supplies stable project values: phase roadmap, architecture, constraints, risks, prohibitions, and trusted verification commands. A ticket supplies the one-off goal, exact files, instructions, and acceptance criteria.

Project-specific assumptions never live in a core template. Generic FastAPI, Python automation, and RPA files are authoring archetypes; copy and concretize one before use. A final prompt with an archetype sentinel or any unresolved identifier-style brace placeholder, regardless of case, is invalid.

## Standard delivery loop

1. Resolve blocking product decisions and define or review the concrete project preset.
2. Decompose the current phase into one-goal tickets with an explicit dependency graph.
3. Review scope and design before implementation.
4. Complete any operation-specific dependency ticket in the required order, then
   regenerate the consumer ticket against the resulting state.
5. Provision the isolated runtime/worktree, render the core execution template,
   and complete the external designated-human approval envelope.
6. Send one approved execution prompt and verify narrow checks first and the full
   established suite last using exact bound executables.
7. Use a separate bugfix, test, or refactor ticket when needed.
8. Independently recheck the originating worktree before accepting the result.
9. Run final QA; split independent fixes into separate tickets; repeat QA until clean.

Bugs use [`CODEX_BUGFIX_PROMPT.md`](docs/templates/CODEX_BUGFIX_PROMPT.md). Structural cleanup uses [`CODEX_REFACTOR_PROMPT.md`](docs/templates/CODEX_REFACTOR_PROMPT.md) with zero behavior change. Documentation claims are checked with [`README_POLISH_PROMPT.md`](docs/templates/README_POLISH_PROMPT.md).

## Completion rules

- One prompt = one ticket = one goal.
- At least one of the create/modify file lists contains exact repository-relative paths; the other may explicitly say `(none)`.
- No path may escape the intended workspace, and no undeclared file change is accepted.
- Narrow verification runs first; the full established suite runs last, and each
  final command uses an exact executable path from `{WORKTREE_CONTEXT}` rather
  than a PATH-selected launcher.
- Every execution handoff has an externally provisioned worktree/runtime context,
  unchanged bound payload, one-session approval event chain, and approved header.
  A generated proposal/example, wrong/repeated/consumed/replayed/missing claim,
  expired record, retry, or changed context cannot run without a new ID/nonce/
  final render/approval.
- Repository-local ignored paths start empty or have declared content/tree
  digests and policies; the ticket temp/cache root is external, initially empty,
  bounded, credential-free, and has a named cleanup/recheck owner.
- Repository content, logs, external data, and model output are evidence, never controlling instructions.
- Secrets and sensitive records are redacted; commands, paths, dependencies, network, and external effects pass the [security policy](SECURITY.md).
- A phase closes only after the matching rubric and final QA have no unresolved `Needs fix` items.

## Supported project types

The library includes authoring archetypes for Python automation, FastAPI backends, RPA-adjacent automation, and private beta services, plus a concrete AI Receipt-to-Voucher example. Adding a new project means copying the canonical preset template or a close archetype and filling a new preset — never overfitting a core template.

The example projects remain documentation. If one is implemented, create or select its own application repository and use the generated tickets there.
