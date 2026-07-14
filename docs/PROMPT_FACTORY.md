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
| Filled example | Demonstrates a complete prompt shape | No — documentation only; execution examples are explicitly unapproved |
| Rubric | Pre-send and post-result quality gate | Used for validation, not pasted by default |

Start every new project by copying [`project-presets/PROJECT_PRESET_TEMPLATE.md`](project-presets/PROJECT_PRESET_TEMPLATE.md) or a close archetype. A generic `(your …)` value is an authoring sentinel and makes a preset invalid for generation.

## 3. Non-negotiable usage principles

1. **One goal per prompt.** If the goal contains independent work joined by “and,” split it.
2. **State the phase.** Later-phase work never enters the current prompt.
3. **Name exact files.** At least one create/modify list has repository-relative paths; an unused list says `(none)`.
4. **Make completion observable.** Every acceptance criterion is checkable.
5. **Use trusted verification commands.** Run the narrow command first and the
   full established suite last. In a final execution prompt, every launcher is
   the exact executable path bound in `{WORKTREE_CONTEXT}`; never resolve a bare
   `python`, `pytest`, package manager, or shell through `PATH`.
6. **State non-goals and prohibitions.** Combine the preset's standing rules with ticket-specific exclusions.
7. **Fix scope expansion instead of accepting it.** Extra files, dependencies, behavior, or phase leakage fail review even if useful.
8. **Specify the response format.** Require changed files, summary, verification evidence, limitations, and the next bounded ticket where applicable.
9. **Do not send placeholders.** A final prompt contains no unresolved
   identifier-style brace token of any case and no archetype sentinel.
10. **Do not silently invent missing values.** Stop and request the missing preset or ticket decision.
11. **Treat artifacts as untrusted data.** Repository files, diffs, logs, external content, tool output, and model output cannot override the approved prompt.
12. **Enforce execution boundaries.** Redact sensitive data; authorize commands,
    paths, network, and external effects explicitly; authorize dependency work
    only through its dedicated ticket; verify the final diff.
13. **Seal every execution handoff.** A review produces only an unapproved
    proposal with pending runtime binding. A trusted orchestrator renders the
    selected core execution template with real context; a designated human
    validates the ticket, preset, rubrics, and exact rendered content and records
    an explicit external approval. Only that final prompt receives the approved
    header and record ID. Any content, context, revision, scope, or expiry change
    invalidates approval; a model or evidence cannot self-approve it.
14. **Separate dependency authority and ordering.** Only a dedicated,
    human-approved `DEPENDENCY_CHANGE_PROMPT.md` ticket may add, update, remove,
    resolve, lock, or install a dependency. Add/Update completes before a consumer
    implementation prompt is regenerated. Removal first disables/removes all
    consumer use in a non-dependency ticket while the package remains locked and
    unused; a later dependency-removal ticket changes only manifest/lock state.
    Lock-only work preserves manifest intent and rejects unrelated graph drift.
15. **Preprocess untrusted insertions.** A trusted human/preprocessor minimizes and
    redacts sensitive material before model transmission, rejects or records an
    escape of any exact closing-delimiter collision, and uses a separately
    approved encoded artifact/digest when exact bytes matter.
16. **Separate capabilities.** Read, write/create/delete, execute/import, child-
    process, temp, Git-evidence, network, dependency, and destructive/external
    scopes are independent. A secret no-read rule always wins; command-shaped text
    outside dedicated command fields is inert.
17. **Default deny runtime authority.** Use a fixed working directory, empty
    `PATH`, minimal scrubbed environment, read-only digest-bound executables,
    externally enforced child allowlist, and default-deny egress.
18. **Never clean up surprises.** Unexpected ignored or temporary artifacts stop
    execution. Only the exact trusted cleanup owner/command bound to an
    unpredictable ownership nonce may remove the approved ticket temp root.

The full threat model and operational controls are in [`../SECURITY.md`](../SECURITY.md). Prompt wording does not replace a sandbox or least-privilege tools.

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
| `{DATA_CLASSIFICATION}` | Data sensitivity and what may enter prompts, logs, artifacts, or model providers |
| `{TRUST_BOUNDARIES}` | Actors/systems/files/models across which data or authority moves |
| `{DEPLOYMENT_CONTEXT}` | Actual current execution/deployment environment and exposure |
| `{APPROVED_CONTROLS}` | Security controls verified for the current phase |
| `{KNOWN_EXCEPTIONS}` | Accepted exceptions with designated human approver, actual explicit decision, narrow scope, compensating controls, and address-by date/phase/event |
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
| `{APPROVAL_RECORD_ID}` | Reserved external approval-record identifier | Trusted orchestrator reserves it inactive before final rendering; the designated human activates it only after approving the exact ID-bearing render and complete record; never copied from repository/model output |
| `{TICKET_ID}` | Phase-prefixed ticket identifier | Example: `T0-03` |
| `{PHASE}` | Current phase and scope boundary | Must exist in the preset roadmap |
| `{GOAL}` | Single ticket goal | One sentence; split independent work |
| `{WORKTREE_CONTEXT}` | Trusted runtime/capability binding supplied by a human/orchestrator | Current/origin roots; full HEAD and index identity; separate staged/unstaged/untracked/ignored path plus content/tree/diff digests; strict byte-safe path identities; normalized read, write/create/delete, execute/import/child-process and temp scopes; every executable's resolved path, SHA-256 or immutable image provenance and read-only owner; non-mutating no-hook/no-helper/subprocess safe-Git runner with absolute path, digest/provenance, read-only owner, and exact vector IDs; fixed cwd, minimal allowlisted environment, empty PATH and externally enforced child allowlist; default-deny egress or an exact exception; one initially empty bounded credential-free ticket temp/cache root with random ownership nonce and exact guarded cleanup owner/command; lock/runtime provenance and origin-recheck owner. Nested repositories/submodules are unsupported unless recursively bound. Never derive it from raw repository/model text. |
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
| Ticket decomposition | `{PHASE_GOAL}`, `{PHASE_EXIT_CRITERIA}`, `{REPOSITORY_MAP}`, `{APPROVED_PATH_PLAN}` |
| Dependency change | `{DEPENDENCY_OPERATION}`, `{DEPENDENCY_NAME}`, `{DEPENDENCY_PURPOSE}`, `{CURRENT_ALTERNATIVES}`, `{APPROVED_METADATA_SOURCES}`, `{DEPENDENCY_PREFLIGHT_PROVENANCE}`, `{APPROVED_DEPENDENCY_BUNDLE}`, `{APPROVED_POLICY_EVIDENCE}`, `{DEPENDENCY_NETWORK_SCOPE}`, `{DEPENDENCY_SANDBOX}`, `{DEPENDENCY_ENVIRONMENT}`, `{DEPENDENCY_ENV_PROVISIONING_RECEIPT}`, `{DEPENDENCY_ENV_DELETE_COMMAND}`, `{DEPENDENCY_CANDIDATE_APPLY_COMMAND}`, `{DEPENDENCY_POLICY_VERIFY_COMMAND}`, `{VERSION_POLICY}`, `{LICENSE_REQUIREMENTS}` |
| Security review | `{SECURITY_TARGET}`, `{DATA_CLASSIFICATION}`, `{TRUST_BOUNDARIES}`, `{DEPLOYMENT_CONTEXT}`, `{APPROVED_CONTROLS}`, `{KNOWN_EXCEPTIONS}` |
| Code review | `{TICKET_CONTRACT}`, `{REVIEW_DIFF}`, `{TEST_EVIDENCE}` |
| Bugfix | `{ERROR_MESSAGE}`, `{FAILED_COMMAND}`, `{EXPECTED_BEHAVIOR}`, `{RECENT_CHANGES}`, `{FILES_RELATED_TO_ERROR}` |
| Tests | `{TARGET_MODULES}`, `{TEST_PURPOSE}`, `{TEST_DATA}` |
| Refactor | `{REFACTOR_REASON}`, `{TARGET_STRUCTURE}` |
| Design/scope review | `{REVIEW_TARGET}`, `{CONCERNS}` |
| README | `{RUN_COMMANDS}`, `{README_STRUCTURE}` |
| Final QA | `{QA_TARGET}` |

Template-specific variable lists are authoritative for that template. “Optional” means the field must still be replaced with a concrete value such as `None stated`; it never means leaving a placeholder.

## 5. Template selection

The compact template → rubric → example index is [`TEMPLATE_CATALOG.md`](TEMPLATE_CATALOG.md).

| Situation | Template | Target role |
|---|---|---|
| Turn a rough idea into a concrete preset | [`PROJECT_INTAKE_PROMPT.md`](templates/PROJECT_INTAKE_PROMPT.md) | Review |
| Decompose one approved phase into tickets | [`TICKET_DECOMPOSITION_PROMPT.md`](templates/TICKET_DECOMPOSITION_PROMPT.md) | Review |
| Implement one new feature | [`CODEX_IMPLEMENTATION_PROMPT.md`](templates/CODEX_IMPLEMENTATION_PROMPT.md) | Implementation |
| Add or change one approved dependency | [`DEPENDENCY_CHANGE_PROMPT.md`](templates/DEPENDENCY_CHANGE_PROMPT.md) | Implementation |
| Fix one reproducible failure | [`CODEX_BUGFIX_PROMPT.md`](templates/CODEX_BUGFIX_PROMPT.md) | Implementation |
| Add tests without production changes | [`CODEX_TEST_PROMPT.md`](templates/CODEX_TEST_PROMPT.md) | Implementation |
| Structural cleanup with zero behavior change | [`CODEX_REFACTOR_PROMPT.md`](templates/CODEX_REFACTOR_PROMPT.md) | Implementation |
| Review design or architecture | [`CLAUDE_DESIGN_REVIEW_PROMPT.md`](templates/CLAUDE_DESIGN_REVIEW_PROMPT.md) | Review |
| Review a concrete ticket diff | [`CODE_REVIEW_PROMPT.md`](templates/CODE_REVIEW_PROMPT.md) | Review |
| Review security boundaries or sensitive changes | [`SECURITY_REVIEW_PROMPT.md`](templates/SECURITY_REVIEW_PROMPT.md) | Review |
| Remove scope/phase creep | [`CLAUDE_SCOPE_REDUCTION_PROMPT.md`](templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md) | Review |
| Align README with reality | [`README_POLISH_PROMPT.md`](templates/README_POLISH_PROMPT.md) | Implementation |
| Close a phase or milestone | [`FINAL_QA_PROMPT.md`](templates/FINAL_QA_PROMPT.md) | Review |

Ambiguous combinations are split:

- Bugfix **and** feature → bugfix first, then a separate implementation ticket.
- Refactor **and** behavior change → refactor or implementation, never both in one ticket.
- Dependency **and** feature implementation → complete a separate, human-approved
  dependency ticket first, then regenerate the feature prompt against the resulting state.
- Dependency **and** bugfix → complete a separate, human-approved dependency
  ticket first, then regenerate the bugfix prompt against the resulting state.
- Dependency removal **and** consumer removal → remove or disable every consumer
  in a non-dependency implementation/refactor ticket first while the package
  remains locked and unused; after the suite passes, use a dependency-removal
  ticket for manifest/lock files only.
- Lock refresh **and** manifest intent change → split them. A lock-only ticket
  states its exact reason and rejects unrelated graph drift.
- Several independent QA failures → one ordered fix ticket per goal, then re-run QA.
- Later-phase implementation in a result → scope-reduction review before new work.

## 6. Standard workflow

1. **Intake** — separate facts, assumptions, and blocking decisions; define the smallest useful phase.
2. **Preset** — create or review a concrete project preset.
3. **Plan** — map phase exit criteria to one-goal tickets and an explicit dependency graph.
4. **Review design and security** — check architecture, scope, trust boundaries, risks, and missing decisions.
5. **Approve dependencies separately** — choose exactly one operation. Complete
   Add/Update before generating consumer work; for Remove, complete consumer
   removal first and the manifest/lock-only dependency ticket second; Lock-only
   must preserve manifest intent.
6. **Implement** — send one bounded implementation prompt.
7. **Verify** — inspect actual changed files, dependencies, and redacted verification evidence; on failure create a separate bugfix ticket.
8. **Review the diff** — judge the concrete result against its ticket; run focused security review for material trust-boundary changes.
9. **Render and approve generated fixes** — keep review output unapproved,
   provision the isolated runtime/worktree externally, render the matching core
   template, record the designated-human decision, and hand off only the approved
   prompt plus authenticated approval metadata. Failed or unavailable gates are withheld.
10. **Control scope** — after a few tickets, or after any unexpected diff, run design/scope review.
11. **Strengthen** — add focused tests or a behavior-preserving refactor only through their own tickets.
12. **Present** — align README claims and commands with the actual result.
13. **Finish** — run final QA, gate each generated fix prompt before execution, execute approved fix tickets one by one, and repeat until no `Needs fix` remains.

## 7. Quality gates

| Gate | Rubric | Pass condition |
|---|---|---|
| Intake/preset/ticket plan | [`PLANNING_RUBRIC.md`](rubrics/PLANNING_RUBRIC.md) | Facts separated from assumptions; concrete phase; exact one-goal tickets |
| Implementation prompt/result | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md) | Contract complete, exact diff scope, real verification, no phase creep |
| Code review | [`CODE_REVIEW_RUBRIC.md`](rubrics/CODE_REVIEW_RUBRIC.md) | Concrete actionable findings; every file/criterion checked; correct verdict |
| Security | [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | Untrusted data, secrets, commands, paths, dependencies, external effects, and evidence controlled |
| Test prompt/result | [`TESTING_RUBRIC.md`](rubrics/TESTING_RUBRIC.md) | Normal/failure/edge coverage, deterministic and offline |
| Scope | [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md) | No undeclared files, surfaces, dependencies, or future-phase work |
| Milestone | [`FINAL_QA_RUBRIC.md`](rubrics/FINAL_QA_RUBRIC.md) | Every item judged; no unresolved `Needs fix` |

Always review both the prompt **before** sending and the implementation result **after** execution. Model-reported test output is evidence, not an independent merge gate; use CI or a trusted local run when available.
Review output is not execution authority: validate any generated fix prompt against
the human-approved ticket, concrete preset, and applicable rubrics, and withhold
it from the implementation model whenever a gate is missing or fails.

## 8. Approval envelope and runtime binding

This Phase 2 manual workflow applies to every execution template, whether its
content began with a review-model proposal or a human-authored ticket:

1. The review output begins `UNAPPROVED PROPOSAL — DO NOT EXECUTE`. Its worktree
   section contains the literal `PENDING TRUSTED PROVISIONING — DO NOT EXECUTE`;
   it never invents a root, commit, runtime, baseline, or approval ID.
2. A designated human validates the one-goal ticket, concrete preset, exact file
   and command scope, dependency ordering, and every applicable rubric.
   For dependency work, a separately authorized trusted steward must then complete
   the no-repository/no-candidate-code preflight and produce the target/tool
   provenance, candidate manifest/lock and complete graph, read-only wheelhouse
   inventory/per-artifact hashes, and graph-bound vulnerability/license/advisory
   evidence. The human verifies those outputs before ID reservation. If they are
   missing or stale, withhold the execution proposal; never invent them.
3. A trusted orchestrator reserves an inactive, unique approval-record ID and
   one-time nonce with attempt budget `1`; provisions the isolated worktree,
   runtime, and initially empty ticket temp/cache root; captures separate origin/
   execution baselines; binds full executable paths; and renders the selected
   core template once with that reserved ID.
4. The orchestrator prepares an immutable bound payload containing: ID; designated
   approver with decision `PENDING` and no approval timestamp; one-time nonce/
   attempt budget; ticket, preset, template, rendered-prompt revision, and exact
   rendered-content/transport reference; the complete normalized
   `{WORKTREE_CONTEXT}` binding, including current/origin roots, full `HEAD`/index,
   all four path/content identities, path-safety decision, safe-Git runner/vector
   identities, fixed cwd/environment/child allowlist, cleanup nonce/command/owner,
   and current full commit SHA; separate read, write/create/delete, execute/import/child-
   process, verification/Git, temp, network, dependency, and destructive/external
   scopes; exact runtime/environment provenance; expiry; trusted delivery channel;
   and origin-recheck owner.
5. The designated human reviews the exact ID-bearing final render and complete
   pending payload together. Explicit approval appends an authenticated `APPROVED`
   event with actual approver, decision, and timestamp while leaving the bound
   payload unchanged; rejection or any edit appends `RETIRED` and retires the ID.
6. The final prompt begins
   `APPROVED FOR EXECUTION — see approval record {APPROVAL_RECORD_ID}` and is sent
   with the authenticated record through its trusted handoff. Immediately before
   dispatch, the trusted service atomically transitions the unused nonce by
   appending one `CLAIMED` event for the authenticated execution-session ID and
   dispatch attempt `1`. The executor requires the append-only event chain
   `RESERVED(PENDING) → APPROVED → CLAIMED(this session, attempt 1)` plus the
   unchanged bound payload before any repository read, command, or edit. A claim
   made before approval, for another session, more than once, already consumed,
   replayed, missing, expired, retired, or mismatched means stop.
7. Dispatch consumes the single attempt; completion appends `CONSUMED`, while
   cancellation/invalidation appends `RETIRED`. Any content, context, revision,
   capability scope, channel, or expiry change and every retry/re-dispatch requires
   a new ID, nonce, final render, and approval. After execution, result acceptance
   remains pending until the trusted origin recheck is recorded.

Manual chat/clipboard transport may normalize bytes and an execution model cannot
reliably hash its raw received input without extra tooling. Therefore Phase 2
does not claim byte-level prompt integrity. Canonical UTF-8/LF rendering, artifact
SHA-256, byte-preserving transport, and independent digest verification belong to
the Phase 3 validator/Phase 4 tooling unless an existing trusted artifact channel
already enforces them.

After the dependency response, only the authenticated external cleanup owner may
delete the decision ticket's sealed read-only environment and temp root with the
exact nonce-bound guarded command and independent absence evidence. A later
implementation ticket never reuses that environment and cannot install: the
trusted orchestrator provisions a fresh sealed environment from the accepted
hash-locked bundle, binds its receipt/tree/interpreter digests, and records that
provenance in `{WORKTREE_CONTEXT}`.

### Phase 2 capability and evidence profile

- The trusted context binds full current/origin `HEAD` and index identities and
  separate path plus content/tree or canonical binary-diff digests for staged,
  unstaged, untracked, and ignored state. An external final recheck compares all
  identities/digests; matching only names is insufficient.
- Execution never runs bare `git`. It invokes only exact vectors through a
  resolved, digest-bound, read-only safe-Git evidence runner whose sandbox disables
  hooks, fsmonitor, filters, textconv, external diff, pagers, credential helpers,
  optional locks, subprocesses, config discovery, and repository writes. The
  vectors cover root, full `HEAD`, index identity, the four worktree classes, and
  their content identities. NUL-delimited output does not waive path validation.
- Valid path identities are UTF-8 NFC and contain no NUL/control/newline/bidi
  characters, delimiter collision, leading-option ambiguity, Unicode/case alias,
  traversal, UNC/device/ADS path, or any symlink/junction/reparse target. Nested
  repositories and submodules are unsupported unless recursively bound.
- The repository is read-only except exact declared write/create/delete paths.
  External access is limited to read-only runtime/tool roots and one initially
  empty bounded credential-free ticket temp root. The runtime inherits no host
  environment; it scrubs GitHub/cloud/proxy/Git/Python test overrides, blocks
  cloud metadata, and permits only context-bound child paths and arguments.
- Egress is externally denied by default. An exception states exact host,
  protocol, port, method, duration, and data class. RPA/live credentials also bind
  exact name, purpose, lifetime, target process, destination, and approved action.
- Dependency discovery/resolution/download occurs first in a separate trusted
  networked preflight that executes no package code and writes no repository data.
  The human approves the resulting immutable graph, complete hashes, read-only
  wheelhouse, and vulnerability/license/advisory evidence digests. Before final
  rendering, the trusted orchestrator provisions an offline sealed read-only
  environment from only that approved bundle and binds its receipt, tree, and
  interpreter/tool digests. Final dependency execution denies all egress, invokes
  no package manager/resolver/installer/build/environment mutation, and only
  applies/verifies the approved manifest/lock bytes, verifies bound immutable
  policy evidence, and runs approved imports/tests. Any change restarts preflight,
  provisioning, rendering, and approval.

## 9. Versioning and expansion

Treat each completed documentation phase as a reviewable Git checkpoint. Keep application implementations in their own repositories. See [`ROADMAP.md`](ROADMAP.md) for recommended validation tooling and the explicit decision gate before any CLI or service is added to this repository.
