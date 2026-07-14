# IMPLEMENTATION_RUBRIC.md

Criteria for judging (a) an implementation **prompt** before sending it, and (b) the implementation model's **result** after it responds.

## A. Judging the prompt (before sending)

Every implementation prompt must contain all thirteen elements. A missing element means the prompt is not ready to send.

| # | Element | Fail signals |
|---|---|---|
| 1 | One clear goal | Two goals joined by "and"; goal needs more than one sentence |
| 2 | Phase / scope boundary | No `{PHASE}`; ticket content belongs to a later phase |
| 3 | Files to create or modify | Both lists `(none)`; absolute/traversing paths; "whatever files are needed" |
| 4 | Files NOT to modify | No prohibition on out-of-list changes |
| 5 | Detailed instructions | Vague ("implement the feature"); no input/output shapes |
| 6 | Acceptance criteria | Unverifiable ("works well"); no checklist |
| 7 | Verification contract | Code tickets lack related/full commands, or commands are untrusted, unsafe, PATH-selected instead of exact context-bound executables, or not required to run; a README-only ticket instead requires its declared `{DOCS_VALIDATION_COMMAND}` or an explicit manual review with no fabricated execution |
| 8 | Non-goals | Absent; nothing marked explicitly out of scope |
| 9 | Final response format | Unspecified; no required test-output section |
| 10 | Scope expansion warning | No "one ticket, one goal" / "stop if you finish early" statement |
| 11 | Safety boundary | Missing pre-redaction/delimiter receipt, strict UTF-8 NFC/no-reparse path profile, separate read/write/execute/child/temp scopes, secret no-read, direct argv/no-shell rule, default-deny egress, or guarded external cleanup |
| 12 | Trusted runtime context | No externally provisioned isolated workspace with full current/origin HEAD and index identities, all four path/content baselines, safe-Git runner path/digest/vector IDs, fixed cwd/empty PATH/minimal scrubbed environment/child allowlist, trusted launcher digests, random temp nonce/cleanup owner, or independent origin/temp recheck |
| 13 | Approval envelope | No immutable payload with ID/nonce budget `1`, designated approver, exact render/context/capability bindings, expiry/channel; or append-only `RESERVED(PENDING) → APPROVED(actual approver/decision/time) → CLAIMED(this session, attempt 1)` chain; wrong/repeated/consumed/replayed/missing claim or retry without a new ID/nonce/final render/approval is accepted |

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
| Handoff | A next-ticket suggestion is small, bounded, and visibly unapproved, or the response states `None — ticket/phase sequence complete or human planning required` |
| Security | The complete SECURITY_RUBRIC passes; no untrusted instruction was followed; secrets are redacted; path/command/dependency/external-effect policies pass; unchanged origin HEAD/index/all four content identities and temp absence are independently recorded before acceptance |

## Verdicts

- **Accept** — all checks pass.
- **Re-request** — verification or format failures (missing exit code/evidence, missing sections): ask for the missing artifact; no new prompt needed.
- **Correct** — scope/phase failures: do not accept the work; run
  [../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md](../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md),
  then withhold its unapproved corrective proposal until trusted provisioning,
  fresh core-template rendering, and the external designated-human approval gate pass.
