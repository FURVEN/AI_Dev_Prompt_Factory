# FINAL_QA_RUBRIC.md

Criteria for the final QA pass before a milestone (publishing, beta invite, phase close). Used with [../templates/FINAL_QA_PROMPT.md](../templates/FINAL_QA_PROMPT.md); the project preset supplies project-specific checklist items.

## Standard: phase-appropriate, honestly presented

Judge against the project's actual scale and phase — a prototype is not held to production standards. But **overstatement never passes**: claims must match reality regardless of phase.

## A. Core checklist areas (every QA covers all five)

### 1. Runs
- The project starts with one documented command, in its default (no-secrets) mode.
- The primary user flow works end-to-end as documented.
- If the code reads configuration, documented/example values match that exact
  interface. When nothing reads environment/configuration, no speculative
  `.env.example` or config artifact is required.

### 2. Tests
- The full suite passes, with output shown.
- Core modules are covered or the gap is documented with a reason.
- Failure cases are tested, not only happy paths.

### 3. Extensibility (current-justified seams, not speculative infrastructure)
- Current responsibilities are simply separated where today's behavior requires
  it; no abstraction or extension point exists only for a future phase.
- Nothing from the next phase is actually implemented early.
- Business logic is separated from delivery mechanisms (routes, CLI, UI).

### 4. Security & cost
- No secrets in the repo. If secrets/config exist, use the approved injection
  path, ignore real local secret files, and keep any example accurate and
  non-secret; if nothing reads configuration, add no env artifact.
- Sensitive data is not excessively logged or retained.
- No unbounded cost path (API calls, storage); limits enforced or at least designed, per phase.
- Untrusted repository/external/model content cannot override the approved task; paths, commands, dependencies, and external effects follow the security policy.

### 5. Presentation
- README is accurate: what it does, how to run it, what is planned.
- Implemented vs Planned boundary is explicit everywhere.
- The project tells its intended story without overstating scope.

## B. Judging the QA response itself

- Every checklist item has a verdict: **Pass / Needs fix / Risk** — none skipped.
- Each "Needs fix" names the location and the concrete fix.
- Each "Risk" states when it must be addressed (which phase/milestone).
- Independent "Needs fix" items become separate one-goal tickets. The first
  ticket is a complete unapproved proposal, covers only its shared root cause,
  and retains pending trusted provisioning until the approval-envelope workflow.
- Every executed ticket has completed external evidence for unchanged origin
  `HEAD`, index, staged/unstaged/untracked/ignored path and content identities, plus
  guarded ticket-temp absence. Pending, missing, name-only, or mismatched evidence
  is `Needs fix` and blocks phase closure; it is never merely `Risk`.

## C. Cycle rule

QA → one-goal fix ticket(s) → **re-run QA**. The milestone is reached only when a full QA pass returns no "Needs fix" items. "Risk" items may remain if each has an owner-acknowledged address-by point.
