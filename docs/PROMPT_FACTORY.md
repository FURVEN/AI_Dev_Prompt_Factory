# Prompt Factory Operating Manual

This manual defines how to combine core templates, concrete project presets, model profiles, and rubrics into small, bounded, testable prompts for coding agents.

## 1. Product boundary and roles

- The factory's output is a **prompt**, not target-application code.
- A **review model** (`{REVIEW_MODEL}`) handles decomposition, architecture review, scope reduction, risk identification, QA, and drafting the next ticket.
- An **implementation model** (`{IMPLEMENTATION_MODEL}`) executes one bounded implementation, bugfix, test, refactor, or documentation ticket.
- All implementation work is split into tickets. One prompt = one ticket = one goal.
- Example project presets and filled prompts demonstrate the workflow; they do not authorize implementing those applications in this repository.

## 2. Artifact types

| Artifact | Purpose | Ready-to-send? |
|---|---|---|
| Core template | Reusable prompt structure with placeholders | No — fill every required variable |
| Preset archetype | Suggested values and phase shape for a project type | No — copy and concretize it |
| Concrete preset | Reviewed, project-specific values and phase boundaries | Supplies project-wide values |
| Ticket definition | One goal, exact files, instructions, and acceptance criteria | Supplies task-specific values |
| Filled example | Demonstrates a complete prompt | Yes as an example; not necessarily for your repository |
| Rubric | Pre-send and post-result quality gate | Used for validation, not pasted by default |

Start every new project by copying [`project-presets/PROJECT_PRESET_TEMPLATE.md`](project-presets/PROJECT_PRESET_TEMPLATE.md) or a close archetype. A generic `(your …)` value is an authoring sentinel and makes a preset invalid for generation.

## 3. Non-negotiable usage principles

1. **One goal per prompt.** If the goal contains independent work joined by “and,” split it.
2. **State the phase.** Later-phase work never enters the current prompt.
3. **Name exact files.** At least one create/modify list has repository-relative paths; an unused list says `(none)`.
4. **Make completion observable.** Every acceptance criterion is checkable.
5. **Use trusted verification commands.** Run the narrow command first and the full established suite last.
6. **State non-goals and prohibitions.** Combine the preset's standing rules with ticket-specific exclusions.
7. **Fix scope expansion instead of accepting it.** Extra files, dependencies, behavior, or phase leakage fail review even if useful.
8. **Specify the response format.** Require changed files, summary, verification evidence, limitations, and the next bounded ticket where applicable.
9. **Do not send placeholders.** A final prompt contains no unresolved `{UPPER_SNAKE_CASE}` token.
10. **Do not silently invent missing values.** Stop and request the missing preset or ticket decision.

## 4. Variable registry

### Project-wide variables

These come from a concrete project preset.

| Variable | Meaning |
|---|---|
| `{PROJECT_NAME}` | Concrete project name |
| `{PROJECT_TYPE}` | Product type and intended scale |
| `{IMPLEMENTATION_MODEL}` | Agent that executes bounded tickets |
| `{REVIEW_MODEL}` | Agent that plans and reviews |
| `{TECH_STACK}` | Approved languages, frameworks, and key libraries |
| `{ARCHITECTURE_CONTEXT}` | Current module/layer responsibilities and real extension seams |
| `{CONSTRAINTS}` | Runtime, platform, dependency, compatibility, scale, and environment constraints |
| `{KNOWN_RISKS}` | Standing risks and the phase/control that addresses each |
| `{RELATED_TEST_COMMAND}` | Smallest deterministic verification command; a ticket may narrow it |
| `{FULL_TEST_COMMAND}` | Complete established suite |
| `{DOCS_VALIDATION_COMMAND}` | Documentation validation command or an explicit manual-review statement |
| `{DO_NOT_DO}` | Standing prohibitions plus ticket-specific additions |
| `{QA_CHECKLIST}` | Project-specific additions to the shared final-QA rubric |
| `{KEY_MESSAGES}` | Optional presentation claims used by documentation tickets |

`{TARGET_MODEL}` is not a separate required variable. The selected template already targets either the review or implementation role.

### Common ticket variables

| Variable | Meaning | Rule |
|---|---|---|
| `{TICKET_ID}` | Phase-prefixed ticket identifier | Example: `T0-03` |
| `{PHASE}` | Current phase and scope boundary | Must exist in the preset roadmap |
| `{GOAL}` | Single ticket goal | One sentence; split independent work |
| `{BACKGROUND}` | Why the ticket exists | Include relevant prior ticket/result only |
| `{CURRENT_STATE}` | What actually exists now | Distinguish implemented, stubbed, and planned |
| `{FILES_TO_CREATE}` | Exact new repository-relative paths | Use `(none)` only if no files are created |
| `{FILES_TO_MODIFY}` | Exact existing paths to modify or delete | Use `(none)` only if no existing files change |
| `{DETAILED_INSTRUCTIONS}` | Function/section-level behavior and I/O details | No vague “implement it” language |
| `{ACCEPTANCE_CRITERIA}` | Observable completion checklist | Avoid “works correctly” |
| `{NON_GOALS}` | Explicitly excluded work | Include adjacent and later-phase work |
| `{FINAL_RESPONSE_FORMAT}` | Required response sections | Use the template default only when copied explicitly |

At least one of `{FILES_TO_CREATE}` and `{FILES_TO_MODIFY}` must contain a real path. Refactors that split/move files declare both source and destination paths up front. Documentation and import updates are not implicit exceptions.

### Specialized variables

| Template area | Variables |
|---|---|
| Project intake | `{PROJECT_IDEA}`, `{INTENDED_USERS}`, `{DECISIONS_ALREADY_MADE}`, `{NON_NEGOTIABLE_CONSTRAINTS}`, `{AVAILABLE_EVIDENCE}`, `{PRESET_ARCHETYPE}` |
| Ticket decomposition | `{PHASE_GOAL}`, `{PHASE_EXIT_CRITERIA}`, `{REPOSITORY_MAP}` |
| Bugfix | `{ERROR_MESSAGE}`, `{FAILED_COMMAND}`, `{EXPECTED_BEHAVIOR}`, `{RECENT_CHANGES}`, `{FILES_RELATED_TO_ERROR}` |
| Tests | `{TARGET_MODULES}`, `{TEST_PURPOSE}`, `{TEST_DATA}` |
| Refactor | `{REFACTOR_REASON}`, `{TARGET_STRUCTURE}` |
| Design/scope review | `{REVIEW_TARGET}`, `{CONCERNS}` |
| README | `{RUN_COMMANDS}`, `{README_STRUCTURE}` |
| Final QA | `{QA_TARGET}` |

Template-specific variable lists are authoritative for that template. “Optional” means the field must still be replaced with a concrete value such as `None stated`; it never means leaving a placeholder.

## 5. Template selection

| Situation | Template | Target role |
|---|---|---|
| Turn a rough idea into a concrete preset | [`PROJECT_INTAKE_PROMPT.md`](templates/PROJECT_INTAKE_PROMPT.md) | Review |
| Decompose one approved phase into tickets | [`TICKET_DECOMPOSITION_PROMPT.md`](templates/TICKET_DECOMPOSITION_PROMPT.md) | Review |
| Implement one new feature | [`CODEX_IMPLEMENTATION_PROMPT.md`](templates/CODEX_IMPLEMENTATION_PROMPT.md) | Implementation |
| Fix one reproducible failure | [`CODEX_BUGFIX_PROMPT.md`](templates/CODEX_BUGFIX_PROMPT.md) | Implementation |
| Add tests without production changes | [`CODEX_TEST_PROMPT.md`](templates/CODEX_TEST_PROMPT.md) | Implementation |
| Structural cleanup with zero behavior change | [`CODEX_REFACTOR_PROMPT.md`](templates/CODEX_REFACTOR_PROMPT.md) | Implementation |
| Review design or architecture | [`CLAUDE_DESIGN_REVIEW_PROMPT.md`](templates/CLAUDE_DESIGN_REVIEW_PROMPT.md) | Review |
| Remove scope/phase creep | [`CLAUDE_SCOPE_REDUCTION_PROMPT.md`](templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md) | Review |
| Align README with reality | [`README_POLISH_PROMPT.md`](templates/README_POLISH_PROMPT.md) | Implementation |
| Close a phase or milestone | [`FINAL_QA_PROMPT.md`](templates/FINAL_QA_PROMPT.md) | Review |

Ambiguous combinations are split:

- Bugfix **and** feature → bugfix first, then a separate implementation ticket.
- Refactor **and** behavior change → refactor or implementation, never both in one ticket.
- Several independent QA failures → one ordered fix ticket per goal, then re-run QA.
- Later-phase implementation in a result → scope-reduction review before new work.

## 6. Standard workflow

1. **Intake** — separate facts, assumptions, and blocking decisions; define the smallest useful phase.
2. **Preset** — create or review a concrete project preset.
3. **Plan** — map phase exit criteria to one-goal tickets and an explicit dependency graph.
4. **Review** — check architecture, scope, risks, and missing decisions.
5. **Implement** — send one bounded implementation prompt.
6. **Verify** — inspect actual changed files and verification evidence; on failure create a separate bugfix ticket.
7. **Control scope** — after a few tickets, or after any unexpected diff, run design/scope review.
8. **Strengthen** — add focused tests or a behavior-preserving refactor only through their own tickets.
9. **Present** — align README claims and commands with the actual result.
10. **Finish** — run final QA, execute its ordered fix tickets one by one, and repeat until no `Needs fix` remains.

## 7. Quality gates

| Gate | Rubric | Pass condition |
|---|---|---|
| Intake/preset/ticket plan | [`PLANNING_RUBRIC.md`](rubrics/PLANNING_RUBRIC.md) | Facts separated from assumptions; concrete phase; exact one-goal tickets |
| Implementation prompt/result | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md) | Contract complete, exact diff scope, real verification, no phase creep |
| Test prompt/result | [`TESTING_RUBRIC.md`](rubrics/TESTING_RUBRIC.md) | Normal/failure/edge coverage, deterministic and offline |
| Scope | [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md) | No undeclared files, surfaces, dependencies, or future-phase work |
| Milestone | [`FINAL_QA_RUBRIC.md`](rubrics/FINAL_QA_RUBRIC.md) | Every item judged; no unresolved `Needs fix` |

Always review both the prompt **before** sending and the implementation result **after** execution. Model-reported test output is evidence, not an independent merge gate; use CI or a trusted local run when available.

## 8. Versioning and expansion

Treat each completed documentation phase as a reviewable Git checkpoint. Keep application implementations in their own repositories. See [`ROADMAP.md`](ROADMAP.md) for recommended validation tooling and the explicit decision gate before any CLI or service is added to this repository.
