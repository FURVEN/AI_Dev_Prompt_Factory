# PROJECT_PRESET_TEMPLATE.md

Canonical skeleton for a project preset. Copy this file to `docs/project-presets/{PROJECT_NAME}.md`, replace every placeholder, and delete instructional text that does not apply.

> This file is an authoring template, not a ready-to-send preset. Never use a generic archetype or this file directly to generate an implementation prompt.

## Identity and roles

| Variable | Required value |
|---|---|
| `{PROJECT_NAME}` | Concrete project name |
| `{PROJECT_TYPE}` | Concrete product type and intended scale |
| `{IMPLEMENTATION_MODEL}` | Model or agent that executes bounded tickets |
| `{REVIEW_MODEL}` | Model or agent that decomposes, reviews, and performs QA |
| `{TECH_STACK}` | Languages, frameworks, and approved key libraries |

## Verification commands

| Variable | Required value |
|---|---|
| `{RELATED_TEST_COMMAND}` | Smallest deterministic command for one ticket or bug; ticket authors may narrow it further |
| `{FULL_TEST_COMMAND}` | Complete established suite; use `Not available — {reason}` only before a suite exists |
| `{DOCS_VALIDATION_COMMAND}` | Documentation/link validation command, or `Manual review — no command exists` |

Commands must be copied from a trusted project source. Do not put shell substitutions, downloaded scripts, destructive operations, or secrets in these fields.

## Phase roadmap

| Phase | Goal | In scope | Explicitly deferred | Exit criteria |
|---|---|---|---|---|
| Phase 0 | `{PHASE_0_GOAL}` | `{PHASE_0_SCOPE}` | `{PHASE_0_DEFERRED}` | `{PHASE_0_EXIT_CRITERIA}` |
| Phase 1 | `{PHASE_1_GOAL}` | `{PHASE_1_SCOPE}` | `{PHASE_1_DEFERRED}` | `{PHASE_1_EXIT_CRITERIA}` |

Add later phases only when they express a real product decision. Do not build later-phase extension points unless the current phase needs a stable seam today.

## `{ARCHITECTURE_CONTEXT}`

```text
{ARCHITECTURE_CONTEXT}
```

State current module/layer responsibilities and real extension seams. Avoid aspirational infrastructure.

## `{CONSTRAINTS}`

```text
{CONSTRAINTS}
```

Include runtime, platform, offline/no-secrets behavior, dependency policy, compatibility requirements, and operating scale.

## `{DO_NOT_DO}`

```text
{DO_NOT_DO}
```

Include standing prohibitions that belong in every ticket, especially destructive actions, live-system access, out-of-phase infrastructure, and unapproved dependencies.

## `{KNOWN_RISKS}`

```text
{KNOWN_RISKS}
```

For each risk, note the affected phase and the control or decision point.

## `{QA_CHECKLIST}` additions

```text
{QA_CHECKLIST}
```

Add project-specific checks to the shared final-QA rubric. Every item must be observable and phase-appropriate.

## Optional presentation values

Use only when a documentation template needs them:

```text
{KEY_MESSAGES}
```

## Preset readiness checklist

- [ ] The project name and scale are concrete, not an archetype placeholder.
- [ ] Every phase has an explicit defer list and observable exit criteria.
- [ ] Verification commands are trusted, non-destructive, and secret-free.
- [ ] Architecture describes what exists or is approved for the current phase.
- [ ] Constraints and prohibitions cover live systems, destructive actions, data sensitivity, and dependencies where relevant.
- [ ] No `{UPPER_SNAKE_CASE}` placeholders remain in the copied project preset.
