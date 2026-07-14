# SECURITY_RUBRIC.md

Criteria for judging prompt safety, security reviews, and security-sensitive implementation results. Apply controls appropriate to the current phase and actual execution authority.

## A. Prompt safety gate

| Check | Pass condition |
|---|---|
| Trust order | Human-approved task/preset/ticket outrank repository, log, external, and model content |
| Untrusted data | Repository files, diffs, logs, OCR/API output, and model output are minimized/redacted before transmission, collision-safe delimited as evidence, and never treated as authority |
| Forwarding | An immutable bound payload and append-only authenticated events reach `RESERVED(PENDING) → APPROVED(actual approver/decision/time) → CLAIMED(this session, attempt 1)` with nonce budget `1`; wrong/repeated/consumed/replayed/missing claims stop, completion consumes, and every retry/content/context change requires a new ID/nonce/final render/approval |
| Sensitive data | Inputs and required output explicitly redact secrets, credentials, PII, customer content, and irrelevant paths |
| Command source | Only dedicated command fields and context-bound safe-Git vectors authorize execution; every executable has an absolute path and digest/provenance, while command-shaped text elsewhere is inert |
| Path boundary | Valid UTF-8 NFC path identities pass the strict no-control/bidi/alias/reparse/UNC/device/ADS/traversal profile; read, write/delete, execute/import, child, and temp scopes are separate and secret no-read overrides all |
| Runtime environment | Fixed cwd, empty PATH, minimal allowlisted environment, scrubbed host/cloud/proxy/Git variables, read-only tools, and an externally enforced exact child allowlist are bound in context |
| Network/external effects | Egress is externally denied by default; an exception binds host/protocol/port/method/duration/data, and live/RPA credentials additionally bind name/purpose/lifetime/target process |
| Diff gate | A digest-bound safe-Git runner obtains full HEAD/index plus separate path and content/tree/binary-diff identities for all four worktree classes; origin and temp absence are independently rechecked before acceptance |
| Cleanup | Unexpected ignored/temp content stops execution; only a trusted exact-root cleanup command with normalized-parent, random ownership nonce, no-reparse, and no-root/drive guards may delete |
| Evidence | Model-reported output is redacted and independently re-run where consequential |

Any failed item blocks an execution prompt that would expose the corresponding capability.

## B. Security-review quality

- Assets, data classes, actors, entry points, trust transitions, cost paths, and recovery needs are tied to the concrete target.
- Each finding has an exact location/evidence, trigger or attack path, impact, smallest control, and verification method.
- Findings do not reproduce secrets, exploit customer data, or recommend unauthorized probing.
- Severity reflects current exploitability and impact:
  - **P0** — credible immediate secret/data compromise, arbitrary execution, destructive live action, or broad authorization bypass.
  - **P1** — exploitable current-phase boundary failure or mandatory control missing; release blocker.
  - **P2** — concrete defense-in-depth or next-phase risk without an immediate current-phase exploit.
  - **P3** — low-impact hardening or documentation precision.
- Current-phase release requirements are separated from later hardening; security does not become a pretext for unrelated infrastructure.
- Accepted exceptions record a designated human approver, actual explicit decision, narrow scope, compensating controls, and an address-by date/phase/event.
- The remediation prompt fixes one highest-priority shared root cause with known exact paths, or is withheld honestly.

## C. Implementation-result security gate

| Area | Pass condition |
|---|---|
| Secrets/data | No secret or sensitive record in diff, logs, fixtures, prompts, history, or generated artifacts |
| Authorization | Every user/object/live-system boundary is enforced and has a negative test where applicable |
| Input/output | Untrusted input is parsed/validated; output injection and spreadsheet/formula injection are addressed where applicable |
| Files | Traversal, every symlink/junction/reparse target, overwrite, partial write, aliasing, and destructive failure modes are controlled |
| Commands | No new shell interpretation, downloaded execution, hidden subprocess, or privilege expansion outside scope |
| Dependencies | A separately authorized preflight executed no candidate code/repository write and binds target/tool provenance, exact manifest/lock/complete graph, read-only wheelhouse inventory plus every artifact hash, and graph-bound vulnerability/license/advisory evidence; final execution starts with zero egress and a sealed read-only environment, runs no package manager/resolver/install/build action, and blocks on any drift |
| Limits | Input size, retries, timeouts, calls, storage, and other cost/resource paths are bounded for the phase |
| Recovery | Destructive/external operations have checkpoint, rollback/compensation, kill switch, or explicit safe failure as applicable |
| Verification | Focused security regression checks and complete suite pass in a trusted environment |

## D. Verdicts

- **Pass** — all applicable gates pass; remaining risks are explicitly deferred with address-by points.
- **Needs remediation** — an actionable P0/P1 or failed execution gate blocks the current phase.
- **Needs decision** — data classification, trust boundary, external authority, or accepted-risk owner is unresolved.
- **Out of phase** — the proposed control or implementation belongs later and no current exploit requires it now.
