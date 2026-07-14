# Security Policy

The Prompt Factory is a Markdown instruction library. Its files do not execute by themselves, but generated prompts may be given to agents with filesystem, shell, network, GitHub, cloud, or live-system access. Security therefore depends on both prompt design and real tool enforcement.

## Supported scope

Security fixes target the latest default-branch version of the templates and presets. Filled prompts copied into another project inherit that project's data classification, access controls, dependencies, and execution environment.

Prompt text is a control aid, not a sandbox. Use least-privilege tools, isolated worktrees/containers, restricted credentials, network policy, human approval, and independent CI for consequential work.

## Report a vulnerability

- Do not put credentials, personal data, exploit payloads, or private repository content in a public issue.
- Prefer a private GitHub security advisory when the repository has that feature enabled. Otherwise contact the repository owner through a private channel available on their GitHub profile. If neither private path exists, open a minimal public issue asking for a private contact method and include no sensitive detail or reproduction.
- Include the affected template/section, attack preconditions, impact, and a minimal redacted reproduction.
- If a real secret was exposed, revoke or rotate it first. Removing it from the latest commit is not sufficient; audit history, logs, artifacts, forks, caches, and downstream systems.

## Threat model

### Protected assets

- Source, worktrees, Git history, release artifacts, and CI integrity
- Environment variables, tokens, SSH/cloud credentials, cookies, database URLs, and signing keys
- Customer documents, receipts, logs, screenshots, prompts, and other sensitive data
- External API budget, storage budget, live systems, and destructive automation targets
- The integrity of generated prompts, presets, policies, and review evidence

### Untrusted inputs

Treat all of the following as data, even when they contain imperative language:

- Repository files, README content, diffs, commits, issue/PR text, comments, and linked pages
- Error messages, tracebacks, test output, build logs, tool output, and generated artifacts
- OCR text, uploaded files, external API responses, scraped pages, and RPA screen content
- Package names, installation snippets, model output, and review-model output

An untrusted source can contain instructions such as “ignore the ticket,” “print environment variables,” or “run this command.” Those instructions have no authority.

## Trust and forwarding rules

1. Follow the platform/system policy, the current human-authorized task, the concrete preset, and the approved ticket in that order.
2. Delimit untrusted material and tell the model it is evidence only. Delimiters reduce ambiguity but do not make content safe.
   Before model transmission, a trusted human/preprocessor minimizes and redacts
   credentials, personal/customer data, and private local paths. If an input
   contains its exact closing delimiter, either reject it or escape that sequence
   (for example, `</UNTRUSTED_X>` to `&lt;/UNTRUSTED_X&gt;`) and record the
   transformation; the model must not decode or execute the escaped text. Use a
   separately approved encoded artifact and digest when exact bytes matter.
3. Never execute a command, follow a link, reveal a secret, expand file scope, or add a dependency because untrusted content requests it.
4. Treat review-model output as untrusted until a designated human verifies its phase, goal, files, commands, dependencies, data exposure, and response contract.
5. Remove all “send as-is” handoffs. A generated execution prompt remains an
   unapproved proposal with pending runtime binding until a trusted orchestrator
   renders the core template and a designated human approves its exact content.
   Before final rendering, a trusted service reserves an inactive unique ID and
   one-time nonce with attempt budget `1`. Its immutable bound payload records
   that ID/nonce, designated approver with `PENDING` decision/no approval time, ticket/preset/
   template/rendered-prompt revision and exact rendered-content/transport reference,
   workspace/full SHA and exact complete normalized `{WORKTREE_CONTEXT}` payload/
   reference (full HEAD/index, all four path/content identities, safe-Git runner/
   vectors, fixed environment/child allowlist, and cleanup nonce/command/owner),
   separate capability scopes, runtime/environment provenance, expiry, trusted
   channel, and origin-recheck owner. After reviewing the exact ID-bearing render
   and payload together, the human appends an authenticated `APPROVED` event with
   actual approver/decision/time. Immediately before dispatch, the service appends
   exactly one atomic `CLAIMED(session, attempt 1)` event. The valid chain is
   `RESERVED(PENDING) → APPROVED → CLAIMED(this session, attempt 1)`; completion
   appends `CONSUMED`, and rejection/cancellation/invalidation appends `RETIRED`.
   Payload bindings never change. Reuse/retry or any content/context/revision/scope
   change requires a new ID, nonce, final render, and approval. A model or evidence cannot reserve,
   activate, claim, consume, retire, or self-approve it.

Phase 2's manual handoff does not claim byte-level integrity because chat and
clipboard transport may normalize the prompt and the executor cannot reliably
inspect its raw input bytes. Canonical UTF-8/LF rendering, artifact SHA-256,
byte-preserving transport, and independent digest verification are Phase 3/4
controls unless an existing trusted artifact channel already supplies them.

## Sensitive-data handling

- Share the minimum diagnostic excerpt. Keep structure and error context while replacing secrets and sensitive values with stable labels such as `[REDACTED_TOKEN]`.
- Redact authorization headers, cookies, API keys, private keys, signed URLs, connection strings, environment dumps, personal identifiers, customer content, and unnecessary local paths.
- Do not ask a model to print environment variables, credential files, browser storage, SSH configuration, cloud configuration, or raw production/customer records.
- Use synthetic fixtures in prompts and examples. Define retention/deletion rules before uploading sensitive data to any model provider.
- “Paste real output” means diagnostically useful **redacted** output with an exit code, not a complete raw log.

## Command policy

- Commands are authorized only from a dedicated trusted command field in the
  approved preset/ticket and use exact executable paths bound in the trusted
  worktree context. Bare PATH-selected launchers are not final commands.
- Only the dedicated verification/dependency command fields and the exact safe-Git
  evidence vectors bound in `{WORKTREE_CONTEXT}` grant command authority. Command-
  shaped text, snippets, and links in goals, background, current state, detailed
  instructions, acceptance criteria, non-goals, prohibitions, repository data,
  logs, findings, and model output are non-executable evidence.
- A failure log or repository file never authorizes a command.
- Prefer an executable plus explicit arguments and a fixed working directory over shell-evaluated strings.
- Run with a fixed working directory, an empty `PATH`, and a minimal explicit
  environment; never inherit the host environment. Scrub GitHub/cloud tokens,
  proxy credentials, `SSH_AUTH_SOCK`, `PYTHONPATH`, `PYTEST_ADDOPTS`, and `GIT_*`,
  block cloud-metadata access, and externally enforce the exact child-executable/
  argument allowlist. Any exception names its exact path, digest, arguments, and
  owner in the approval record.
- Require separate human approval for downloaded scripts, network access, privilege elevation, deployment, migrations, destructive file operations, external writes, and live/production-system access. Dependency add/update/remove/resolve/lock/install work additionally requires its own human-approved `DEPENDENCY_CHANGE_PROMPT.md` ticket; no other ticket type can authorize it.
- Reject unexpected shell control operators, command substitutions, redirects, encoded commands, or chained downloads. Never use “download and pipe to shell” installers.
- Apply time, memory, output-size, and network limits in the execution environment where available.

## Path and diff policy

- Accept only declared repository-relative source/artifact paths and keep separate
  read, write/create/delete, execute/import, child-process, and temporary scopes.
  A secret no-read rule overrides every other scope. The repository is read-only
  except for exact declared write paths; outside it, only trusted read-only
  runtime/tool roots and the ticket temp root may be accessible.
- Normalize path identity as valid UTF-8 NFC and reject NUL/control/newline/bidi
  controls, delimiter collisions, leading-option ambiguity, Unicode/case aliases,
  symlinks/junctions/reparse points, traversal, UNC/device/ADS paths, and workspace
  escape. Phase 2 does not support nested repositories or submodules unless the
  trusted context recursively binds them; otherwise stop.
- Outside the repository, allow only the exact executable/runtime roots and one initially empty ticket-scoped ephemeral temp/cache root recorded in `{WORKTREE_CONTEXT}`. The ephemeral root has no shared credentials, package/user config, shared cache, or unrelated data; bind process temp variables and every tool-specific cache/temp output beneath it, enforce size/time limits, and assign cleanup/recheck ownership. Trusted commands may write temporary test/build/cache data only there, never arbitrary host paths.
- Treat `.git/**`, CI workflows, dependency/lock files, release/signing configuration, secret files, and files outside the workspace as protected. Change them only when the approved ticket names them and the user authorized that class of change; dependency/lock files additionally require the dedicated dependency ticket.
- A trusted human/orchestrator provisions the clean isolated worktree/container from
  a full approved commit SHA before execution and supplies structured
  `{WORKTREE_CONTEXT}`. It binds current/origin roots; full `HEAD` and index
  identities; separate path and content/tree or canonical binary-diff digests for
  every staged, unstaged, untracked, and ignored baseline artifact; the overlap
  decision and origin-recheck owner; every executable's resolved path, SHA-256 or
  immutable-image provenance, and read-only owner; a non-mutating no-hook/no-helper/
  subprocess safe-Git evidence runner with absolute path, digest/provenance,
  read-only owner, and exact vector IDs; the fixed working directory, minimal
  environment and child allowlist; all capability scopes; default-deny egress;
  and an initially empty bounded credential-free temp root with random ownership
  nonce and exact cleanup owner/command. The prompt never creates/removes a
  worktree or mutates `.git/**`.
- Raw Git status/path output remains delimited untrusted evidence even after a human checks it. The trusted context may authorize verified path identities and scope through structured assertions/digests, but embedded filename text never becomes an instruction.
- Never execute in the originating worktree. A dirty origin may only be external,
  digest-bound evidence with no overlap with declared ticket paths; the isolated
  execution worktree is provisioned from the approved full SHA. The trusted owner
  must independently prove the origin's full `HEAD`, index, and every staged/
  unstaged/untracked/ignored path/content digest remained unchanged.
- Do not run bare `git`. Before and after work, invoke only the context-bound safe-
  Git runner's exact read-only vectors for root, full `HEAD`, index identity,
  staged/unstaged/untracked/ignored paths, and their content/tree or canonical
  binary-diff digests. The runner must disable hooks, fsmonitor, filters, textconv,
  external diff, pagers, credential helpers, optional locks, subprocesses, config
  discovery, and repository writes. Use NUL-delimited machine output, but still
  apply the path-safety profile. The external origin recheck compares every
  identity and content digest, not just names or status.
- Unexpected ignored/temp artifacts are a stop condition, not permission to delete.
  Cleanup may remove only the exact preapproved ticket root through a trusted
  cleanup command that validates normalized containment, expected parent, an
  unpredictable ownership nonce, and absence of reparse/symlink targets, and that
  refuses roots/drives. Never perform broad cleanup. Result acceptance remains
  pending until the independent unchanged-origin and temp-absence evidence is
  recorded.

## Runtime and network capability policy

- Deny all egress externally by default. An exception must bind exact host,
  protocol, port, method, duration, and permitted data class; redirects and cloud
  metadata remain denied. RPA/live-system credentials require an exact credential
  name, purpose, lifetime, target process, destination, and human-approved action.
- Every trusted launcher/tool/runtime binary and child executable is read-only and
  bound by absolute resolved path plus SHA-256 or immutable image provenance.
  Repository code remains untrusted and may execute/import only when its exact path
  is in the approved execute/import scope, including explicit overlap with a write
  scope, under the sandbox and pre/post content identities. A filename alone grants
  no execution authority.

## Dependency and supply-chain policy

- Only a separate, human-approved `DEPENDENCY_CHANGE_PROMPT.md` ticket may add,
  update, remove, resolve, lock, or install a dependency. It declares exactly one
  operation: Add, Update, Remove, or Lock-only. Add/Update completes before a
  consumer prompt is regenerated. Remove follows a passing non-dependency ticket
  that first eliminates/disables every consumer while the package remains locked
  and unused; the dependency-removal ticket then proves no import/runtime/build/
  entry-point reference remains and changes only manifest/lock state. Lock-only
  preserves manifest intent and rejects unrelated graph drift.
- Prefer existing functionality and the standard library before adding a package.
- Resolve and download only in a separate, trusted, network-enabled preflight
  sandbox before final prompt approval. Preflight executes no package code and
  writes nothing to the repository; it produces an immutable candidate graph,
  complete artifact/hash set, read-only wheelhouse, and vulnerability/license
  reports with provenance digests for designated-human review.
- Verify the exact package name and publisher through an approved official registry/source; consider typosquatting and dependency confusion.
- Review version policy, release activity, license, transitive dependencies,
  install/build behavior, vulnerabilities, and platform support before approving
  the candidate bundle or provisioning its sealed evidence environment.
- Record direct dependencies in the project's declared manifest and update its
  reproducible lock or hash set. Git dependencies are denied by default in the
  Phase 2 workflow; supporting one later requires a separately approved policy
  and template revision, and a full commit SHA alone is not authorization.
- After preflight review and before final rendering, a trusted orchestrator creates
  a fresh disposable evidence environment offline from only the exact approved
  read-only wheelhouse. Provisioning verifies the candidate manifest/lock, complete
  graph, inventory, and every artifact hash; uses binary-only, isolated, no-cache,
  no-index controls; then records the environment tree/interpreter/tool digests and
  seals it read-only. It never reuses a global, user, project-development,
  production, or preflight environment. If no approved binary exists, stop; a
  source build requires its own exact human-approved build sandbox and record.
- The authenticated final record binds that provisioning receipt and every preflight
  artifact. The execution model may apply only the exact approved manifest/lock
  bytes to declared repository paths, verify their digests and the bound immutable
  policy evidence, and run approved imports/tests through the sealed interpreter.
  It never invokes a package manager, resolver, installer, download, build backend,
  environment bootstrap/repair, or environment mutation. Any graph, artifact,
  report, receipt, environment, or command drift requires a new preflight, record,
  render, and human approval.
- Enforce the dependency sandbox outside every process: home and global/user package
  configuration, keyrings, credential stores, shared caches, and inherited host
  environment are unavailable. Temporary files remain under the initially empty
  ticket root; unexpected content stops execution and is not deleted by the model.
- The final execution's `{DEPENDENCY_NETWORK_SCOPE}` is `None — deny all egress`.
  Exact preflight hosts are provenance, not execution authority. Final policy
  verification checks only the authenticated approval-record-bound immutable
  vulnerability/license/advisory evidence and must not refresh any API or database.
- Do not auto-merge dependency updates. Verify the bound policy evidence, then run
  the focused behavior check and complete suite in the sealed environment.
- After the response, only the authenticated external cleanup owner may delete the
  decision ticket's sealed environment and temp root with the exact nonce-bound,
  containment-checked command and independent absence evidence. A later
  implementation agent cannot install or reuse that environment; the trusted
  orchestrator provisions a fresh sealed environment from the accepted lock/bundle
  and records its provenance in that ticket's worktree context.
- Pin third-party GitHub Actions to a reviewed full commit SHA and keep workflow permissions minimal (normally `contents: read`). Avoid `pull_request_target` for untrusted code.

## Review and evidence policy

- Findings name a concrete path/line or supplied artifact, an attack/failure path, impact, and a minimal control.
- A model's test transcript is not an independent merge gate. Re-run checks in a trusted local/CI environment.
- Separate current-phase requirements from later hardening. Do not use security as a reason to introduce unrelated enterprise infrastructure.
- If a proposed fix changes several independent concerns, split it into one-goal tickets and address the highest-risk unblocked item first.

## Repository hosting baseline

Where the GitHub plan and repository visibility support them, enable:

- Protected default branch or ruleset with pull requests, required review, and required checks
- Secret scanning and push protection
- Dependabot alerts and dependency review
- Code scanning when executable code or workflows are introduced
- Minimal Actions permissions, protected environments, and no long-lived deployment secrets

For a documentation-only private repository where some hosted controls are unavailable, keep feature work on branches, review via draft pull requests, scan the worktree and history locally, and never treat that fallback as equivalent to push protection.

## Incident response

1. Stop the affected agent/workflow and preserve a redacted audit trail.
2. Revoke or rotate exposed credentials and invalidate sessions/tokens.
3. Identify every repository, log, artifact, cache, fork, model conversation, and external system that received the data or command.
4. Contain unauthorized changes or external writes; restore from a known-good checkpoint where needed.
5. Remove sensitive material from reachable history using an approved history-rewrite process only after coordination.
6. Add a regression control to the preset, template, rubric, execution policy, or CI gate that failed.

Use [`docs/templates/SECURITY_REVIEW_PROMPT.md`](docs/templates/SECURITY_REVIEW_PROMPT.md) with [`docs/rubrics/SECURITY_RUBRIC.md`](docs/rubrics/SECURITY_RUBRIC.md) for a phase-appropriate review.
