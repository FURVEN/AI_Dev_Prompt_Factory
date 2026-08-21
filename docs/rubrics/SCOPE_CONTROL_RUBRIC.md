# SCOPE_CONTROL_RUBRIC.md

Criteria for detecting and correcting scope creep — the failure mode this factory exists to prevent.

## A. Scope smells in a ticket or plan

- A ticket's goal needs "and" to describe.
- A ticket references capabilities from a later phase ("so that later we can…" followed by building it now).
- The file list keeps growing during ticket definition.
- Infrastructure appears before a feature needs it (queues, caches, containers, orchestration, multi-tenancy, config frameworks).
- "While we're at it" appears anywhere.

## B. Scope smells in an implementation result

| Signal | Check |
|---|---|
| Extra files | Files changed outside the declared list |
| Dependency authority | Any operation outside a dedicated dependency ticket; Add/Update not completed before consumer work; Remove combined with consumer deletion or attempted before consumers are disabled; Lock-only changes manifest intent or unrelated graph state |
| Extra surface | New endpoints, flags, options, or public APIs the ticket didn't ask for |
| Future-proofing | Abstractions with exactly one implementation, added "for later" |
| Phase leakage | Auth/persistence/integration/scaling concerns in a phase that excludes them |
| Rewrite creep | A bugfix or refactor that restructured beyond its mandate |
| Protected surface | CI, release/signing config, secrets, `.git`, external paths, or live systems changed without explicit authorization; dependency/lock files changed outside the dedicated dependency ticket |

## C. Right-sizing questions (for design reviews)

1. What is the smallest version of this that serves the current phase's users?
2. For each abstraction: what second concrete use exists **today**? None → inline it.
3. For each infrastructure piece: what measured problem does it solve **now**?
4. If this project stopped after the current phase, would the extra work have been wasted?

## D. Correction protocol

1. Do **not** accept out-of-scope work because it looks useful. Accepted creep becomes the new baseline.
2. Run [../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md](../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md) with the concrete artifact pasted in.
3. Treat the corrective prompt as unapproved with pending trusted provisioning.
   A trusted orchestrator renders a fresh core template only after provisioning;
   a designated human validates its exact content and the authenticated external
   record binds revisions, workspace/full SHA, scope, and expiry. Otherwise it is
   withheld from execution-capable agents.
4. Re-check the result against section B.
5. If the same creep recurs, add a standing prohibition to the project preset's `{DO_NOT_DO}` so every future prompt forbids it explicitly.

## Verdicts

- **In scope** — all B signals clear.
- **Creep, correctable** — one or more B signals: run the correction protocol.
- **Ticket was wrong** — the creep traces to a ticket that itself crossed the phase boundary: fix the ticket list first, then correct the code.
