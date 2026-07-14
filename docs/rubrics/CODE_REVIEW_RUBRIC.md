# CODE_REVIEW_RUBRIC.md

Criteria for judging a diff-based code review and its acceptance decision.

## A. Review scope

- Reconstruct the exact ticket goal, phase, allowed files, acceptance criteria, commands, non-goals, and prohibitions.
- Review changed behavior plus the minimum directly affected context.
- Separate a flawed ticket contract from a flawed implementation.
- Reject undeclared files, dependencies, APIs, behavior, and later-phase work even if useful.
- Do not request style cleanup, speculative redesign, or unrelated pre-existing fixes.

## B. Actionable finding contract

Every finding contains:

1. A concise title and P0–P3 severity.
2. A tight changed-file/diff location.
3. The input, state, or execution path that triggers the problem.
4. Concrete user, correctness, security, data, cost, or compatibility impact.
5. The smallest correction consistent with the ticket.

A concern without a concrete trigger and impact is not an actionable finding. A useful suggestion outside ticket scope belongs in a separate optional ticket, not a blocking review comment.

## C. Required review dimensions

| Dimension | Questions |
|---|---|
| Correctness | Does the implementation satisfy each criterion for normal, failure, and applicable edge paths? |
| Scope | Are all changed files and surfaces declared? Did a later phase or unrelated cleanup enter? |
| Architecture | Does behavior remain in the approved layer without speculative abstraction? |
| Security/privacy | Are trust boundaries, authorization, secrets, commands, paths, input/output injection, and data retention preserved? |
| Dependencies | Is dependency work confined to one operation-specific ticket? Did Add/Update precede consumer work, Remove follow a passing consumer-removal ticket and change only manifest/lock, and Lock-only preserve manifest intent? Did the sandbox, exact egress, binary-only/hash policy, source, license, vulnerabilities, transitives, install behavior, cleanup, and unrelated drift pass? |
| Tests | Would meaningful tests fail for the introduced defect? Are reported commands the trusted ones? |
| Compatibility | Did public APIs, schemas, files, CLI output, or documented commands change unexpectedly? |
| Honesty | Do docs and the final report match the diff and actual evidence? |

## D. Severity and verdict

- **P0** — immediate broad compromise, destructive live action, or unusable release.
- **P1** — likely ticket-blocking correctness or security failure.
- **P2** — real edge-case, test, or maintainability defect worth a follow-up.
- **P3** — low-impact documentation or precision improvement.

Verdicts:

- **ACCEPT** — no actionable P0/P1 and all acceptance/scope gates pass. P2/P3 follow-ups are explicit and non-blocking.
- **REQUEST CHANGES** — one or more actionable P0/P1, failed acceptance criterion, or undeclared change.
- **TICKET CONTRACT INVALID** — the ticket itself is contradictory, crosses a phase, lacks exact paths/criteria, or cannot authorize a safe change.

The first fix prompt addresses one highest-priority shared root cause. Independent findings become separate tickets.
