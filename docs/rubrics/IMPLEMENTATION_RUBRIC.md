# IMPLEMENTATION_RUBRIC.md

Criteria for judging (a) an implementation **prompt** before sending it, and (b) the implementation model's **result** after it responds.

## A. Judging the prompt (before sending)

Every implementation prompt must contain all ten elements. A missing element means the prompt is not ready to send.

| # | Element | Fail signals |
|---|---|---|
| 1 | One clear goal | Two goals joined by "and"; goal needs more than one sentence |
| 2 | Phase / scope boundary | No `{PHASE}`; ticket content belongs to a later phase |
| 3 | Files to create or modify | Both lists `(none)`; absolute/traversing paths; "whatever files are needed" |
| 4 | Files NOT to modify | No prohibition on out-of-list changes |
| 5 | Detailed instructions | Vague ("implement the feature"); no input/output shapes |
| 6 | Acceptance criteria | Unverifiable ("works well"); no checklist |
| 7 | Verification commands | Related/full commands missing, untrusted, unsafe, or not required to run |
| 8 | Non-goals | Absent; nothing marked explicitly out of scope |
| 9 | Final response format | Unspecified; no required test-output section |
| 10 | Scope expansion warning | No "one ticket, one goal" / "stop if you finish early" statement |

Also: no unfilled `{VARIABLES}` remain, and `{DO_NOT_DO}` includes the preset's standing prohibitions.

## B. Judging the result (after the response)

| Check | Pass condition |
|---|---|
| File discipline | Every changed file is in the declared lists |
| Real verification | Related and full checks include exit codes and diagnostically useful redacted output, not unsupported claims |
| Acceptance criteria | Each criterion met, or explicitly reported unmet with reason |
| Scope | No features, files, dependencies, or abstractions beyond the ticket |
| Phase | Nothing from a later phase appeared "while at it" |
| Honesty | Known limitations section is present and plausible (an empty one on nontrivial work is a red flag) |
| Handoff | A next-ticket suggestion exists and is itself small and bounded |

## Verdicts

- **Accept** — all checks pass.
- **Re-request** — verification or format failures (missing exit code/evidence, missing sections): ask for the missing artifact; no new prompt needed.
- **Correct** — scope/phase failures: do not accept the work; run [../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md](../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md) and send the corrective prompt.
