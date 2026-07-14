# FINAL_QA_RUBRIC.md

Criteria for the final QA pass before a milestone (publishing, beta invite, phase close). Used with [../templates/FINAL_QA_PROMPT.md](../templates/FINAL_QA_PROMPT.md); the project preset supplies project-specific checklist items.

## Standard: phase-appropriate, honestly presented

Judge against the project's actual scale and phase — a prototype is not held to production standards. But **overstatement never passes**: claims must match reality regardless of phase.

## A. Core checklist areas (every QA covers all five)

### 1. Runs
- The project starts with one documented command, in its default (no-secrets) mode.
- The primary user flow works end-to-end as documented.
- Example/env files (`.env.example` etc.) match what the code actually reads.

### 2. Tests
- The full suite passes, with output shown.
- Core modules are covered or the gap is documented with a reason.
- Failure cases are tested, not only happy paths.

### 3. Extensibility (ready, not built)
- The next phase can attach without rewriting core logic — extension points exist.
- Nothing from the next phase is actually implemented early.
- Business logic is separated from delivery mechanisms (routes, CLI, UI).

### 4. Security & cost
- No secrets in the repo; env-based config; env files git-ignored.
- Sensitive data is not excessively logged or retained.
- No unbounded cost path (API calls, storage); limits enforced or at least designed, per phase.

### 5. Presentation
- README is accurate: what it does, how to run it, what is planned.
- Implemented vs Planned boundary is explicit everywhere.
- The project tells its intended story without overstating scope.

## B. Judging the QA response itself

- Every checklist item has a verdict: **Pass / Needs fix / Risk** — none skipped.
- Each "Needs fix" names the location and the concrete fix.
- Each "Risk" states when it must be addressed (which phase/milestone).
- Independent "Needs fix" items become separate one-goal tickets. The first ticket's prompt is paste-ready and covers only its shared root cause.

## C. Cycle rule

QA → one-goal fix ticket(s) → **re-run QA**. The milestone is reached only when a full QA pass returns no "Needs fix" items. "Risk" items may remain if each has an owner-acknowledged address-by point.
