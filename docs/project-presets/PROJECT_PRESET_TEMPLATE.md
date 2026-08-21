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
| `{FULL_TEST_COMMAND}` | Complete established suite; use `Not available — {NO_SUITE_REASON}` only before a suite exists |
| `{DOCS_VALIDATION_COMMAND}` | Documentation/link validation command, or `Manual review — no command exists` |

Commands must be copied from a trusted project source. Archetypes may show
`python -m ...` only as a logical pattern; when a final execution prompt is
rendered, replace the launcher with the exact executable path recorded in the
approval-time `{WORKTREE_CONTEXT}`. Never leave a bare PATH-selected launcher.
Do not put shell substitutions, downloaded scripts, destructive operations, or
secrets in these fields.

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

## Security review context

These values feed `SECURITY_REVIEW_PROMPT.md` when the phase touches data, files,
network, identity, external systems, dependencies, or deployment.

### `{DATA_CLASSIFICATION}`

```text
{DATA_CLASSIFICATION}
```

Classify synthetic, internal, confidential, regulated, credential, and public
data; state what may be sent to a model or stored in logs/artifacts.

### `{TRUST_BOUNDARIES}`

```text
{TRUST_BOUNDARIES}
```

List users, processes, files, models, APIs, repositories, and live systems across
which data or authority moves.

### `{DEPLOYMENT_CONTEXT}` and `{APPROVED_CONTROLS}`

```text
{DEPLOYMENT_CONTEXT}

{APPROVED_CONTROLS}
```

Describe the actual current environment and controls, not a future production design.

### `{KNOWN_EXCEPTIONS}`

```text
{KNOWN_EXCEPTIONS}
```

Each accepted exception needs all five fields: a designated human approver, the
actual explicit decision, narrow scope, compensating controls, and an address-by
date/phase/event. An incomplete entry is only a proposal, not accepted risk.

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
- [ ] Data classification, trust boundaries, deployment context, controls, and any exceptions are concrete enough for the current phase.
- [ ] Declared schema labels/headings such as `{PROJECT_NAME}` may remain as keys,
      but every value cell and free-text section is concrete: no unresolved
      identifier-style placeholder, lowercase ad-hoc token, or archetype sentinel.
