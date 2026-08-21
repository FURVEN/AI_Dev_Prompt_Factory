# Product Roadmap

This roadmap evolves the Prompt Factory as a **Markdown prompt library**. It does not authorize building any of the example applications inside this repository.

## Delivery status

| Phase | Status | Scope | Exit criteria |
|---|---|---|---|
| Phase 0 — Contract baseline | Implemented | Normalize the preset schema, variable registry, file-scope rules, verification commands, and QA handoff contract | Every core template has enough inputs to produce a bounded rendered contract; generic presets are clearly marked as archetypes and execution still requires the separate Phase 2 approval envelope |
| Phase 1 — Planning loop | Implemented | Project intake, phase planning, and ticket decomposition templates with fully filled prompt examples | A rough project idea can become a filled preset and an ordered list of one-goal tickets without inventing requirements |
| Phase 2 — Safe delivery loop | Implemented | Prompt-safety policy plus operation-specific dependency, security-review, code-review, isolated-runtime, approval-envelope, and origin-recheck workflows | Untrusted content stays data; secrets, exact executables, paths, ignored content, dependency sandboxing/order, diffs, and execution handoffs have explicit fail-closed gates |
| Phase 3 — Deterministic repository validation | Recommended | Add an opt-in, offline, read-only validator and canonical prompt-artifact specification | Local cross-platform runs detect documentation-contract drift and emit CI-ready results; no hosted workflow is added, and validation never executes prompt content, mutates the repository, or uses network/secrets |
| Phase 4 — Structured local rendering | Optional decision | Add a schema-versioned local CLI that renders validated prompt artifacts and external approval-record payloads without executing them | A byte-preserving artifact can be reproduced, hashed, reviewed, and independently verified; the CLI has no agent, shell, network, Git-write, or deployment authority |
| Phase 5 — Synthetic regression evaluation | Optional evaluation decision after Phase 3 | Run versioned synthetic presets/tickets/adversarial fixtures through validators and, only under an approved provider policy, selected review models; Phase 4 is required only for renderer-artifact cases | Every fixture has ID/license/expected finding IDs; every run has complete provenance and approved repeat-count/threshold reporting; zero real repository/customer data enters; outputs remain non-authoritative and within egress/budget/retention limits |
| Phase 6 — Governed integrations | Optional separate product decision | Consider CI annotations, editor helpers, or GitHub checks that consume validated artifacts | Phase 3 is complete; renderer/model-aware integrations also require approved Phase 4/5; permission manifest, approval/execution-denial tests, kill switch/revocation, retention deletion, and audit-trail verification all pass |

## Phase boundaries

- Phases 0–2 are documentation work and stay within the repository's current purpose.
- Phase 3 may add local repository-quality tooling, but not target-application
  code or a hosted workflow/check. Hosted GitHub/CI integration belongs to Phase 6.
- Phase 4 changes the product from a document library to a software tool. It
  requires an explicit product decision, threat model, schema/versioning ADR, and
  its own design/security review.
- Phase 5 evaluates only synthetic, licensed, non-sensitive fixtures and records
  model/provider/version provenance; it never makes model scores an approval gate.
  Any remote model call additionally requires an owner-approved provider/model,
  exact egress hosts, credential injection path, call/token/cost budget, timeout,
  retention/deletion policy, and kill switch. Local deterministic fixtures remain
  useful without Phase 4; renderer-artifact evaluation waits for Phase 4.
- Phase 6 is not a hosted-service commitment. Every connector or write-capable
  surface requires a separate ticket, minimal permissions, kill switch, audit
  trail, retention policy, and human approval boundary.
  Validation integrations require Phase 3; renderer-artifact integrations require
  an approved Phase 4; model-evaluation integrations require an approved Phase 5.
- Example projects, including AI Receipt-to-Voucher Automation, belong in separate repositories if they are ever implemented.

## Recommended Phase 3 checks

1. Resolve every relative Markdown link and require exactly one catalog row and
   one filled example per template, with at least one applicable rubric.
2. Compare each template's declared variable list with placeholders used in its
   copy block; reject undeclared/unused variables and unresolved identifier-style
   tokens in examples/generated prompts. Concrete presets may retain declared
   schema labels/headings only; values/free text must contain no unresolved token
   or authoring sentinel.
3. Validate required sections and trust controls by template class. Execution
   templates must declare/use `{APPROVAL_RECORD_ID}` and `{WORKTREE_CONTEXT}`;
   review generators must emit unapproved proposals with pending trusted binding.
4. Reject bare PATH-selected launchers in final execution fixtures, unsafe shell
   constructs, missing content-level dirty-origin baselines, or runtime/temp roots
   without bounds, random ownership markers, and fail-closed cleanup ownership.
   Require a digest-bound non-mutating, no-hook/no-helper/subprocess safe-Git
   evidence runner with hooks,
   fsmonitor, filters, textconv, external diff, pagers, credential helpers,
   optional locks, subprocesses, config discovery, and repository writes disabled.
5. Validate dependency-operation semantics and ordering: Add/Update before
   consumers, consumer removal before dependency Remove, and manifest-intent
   stability/no unrelated drift for Lock-only. Reject dependency execution
   artifacts unless preflight target/tool provenance, candidate manifest/lock and
   wheel-inventory/per-artifact hashes, graph-bound vulnerability/license/advisory
   evidence, sealed-environment provisioning receipt, and final network scope
   `None` are present. Require the trusted provisioning receipt to attest offline
   binary-only and hash-enforced controls (for Python: `--no-index`, exact
   read-only `--find-links`, `--only-binary=:all:`, and `--require-hashes`; for
   another ecosystem: its approved equivalents);
   reject any final-execution package-manager/resolver/install/build/environment
   mutation. Include failures for missing/extra wheels, hash or receipt drift,
   stale reports, mutable-cache/online-audit fallback, final resolver/installer
   use, and candidate-code execution during preflight.
6. Parse Markdown fences and untrusted-data delimiters without executing their
   contents. Use explicit allowlists for legitimate delimiter tags instead of a
   broad angle-bracket placeholder rule. Include delimiter-collision fixtures and
   require recorded reject/escape handling plus pre-transmission minimization and
   redaction for every untrusted insertion.
7. Scan the worktree and reachable history for high-confidence secret patterns,
   invoke the exact safe-Git runner's context-bound whitespace/diff-check vector
   under its fixed cwd, empty `PATH`, and minimal environment, and produce redacted
   machine-readable plus human output.
8. Run deterministic fixtures on Windows and Linux with no network and no write
   outside a declared temporary test directory. Fail closed on unknown schema or
   ambiguous encoding/newline state.
9. Walk files without following symlinks, junctions, or reparse points; reject
   UNC/device/ADS paths, control/newline/NUL/bidi characters, leading-option
   ambiguity, Unicode normalization/case collisions, nested repositories, and
   submodules unless a recursive contract explicitly supports them. Enforce file,
   byte, depth, diagnostic-output, and wall-time limits.
10. Resolve Markdown links locally only. Validate remote-link syntax or an explicit
    host allowlist without fetching URLs, following redirects, or exposing secrets.

### Phase 3 delivery slices

- **3A — Contract specification:** define schema versions, rule IDs, severity,
  exclusions, canonical UTF-8/LF artifact bytes, and stable diagnostics.
- **3B — Read-only linter:** validate links, variables, sections, catalog coverage,
  approval/dependency/worktree contracts, and secret patterns without rendering.
- **3C — Fixture suite and CI-ready output:** include valid/invalid/adversarial
  Markdown fixtures (including delimiter/path/Git-runner attacks), cross-platform
  local tests, resource ceilings, and stable machine-readable results without
  adding a hosted workflow. A later Phase 6 workflow must pin actions, minimize
  permissions, and execute no untrusted prompt content.
- **3D — Canonical artifact verifier:** verify byte-preserving prompt artifacts
  and SHA-256 produced by trusted tooling; keep manual chat/clipboard handoffs
  explicitly outside the byte-integrity claim.

Phase 3 is deliberately not implemented yet: the repository rules currently limit changes to Markdown unless software tooling is explicitly requested.

## Recommended Phase 4 slices

1. Approve an ADR for local-only scope, data model, schema migration, trust
   boundaries, and supported platforms.
2. Render to a new output directory only; never overwrite presets/tickets, run
   commands, create worktrees, install packages, call models, or contact GitHub.
   Resolve the parent first, reject reparse/symlink targets, create exclusively
   with restrictive permissions, write to a sibling temporary artifact, and
   atomically finalize without following links or replacing an existing output.
3. Emit canonical UTF-8/LF prompt artifacts plus a separate approval-record
   payload containing revision, workspace/full SHA, scope, and expiry fields. Both
   outputs begin as explicitly unapproved; the renderer cannot approve, activate,
   sign, claim, or synthesize a human decision.
4. Require a designated human to approve outside the renderer. Rendering, hashing,
   validation, or a passing model review never creates approval.
5. Verify artifact digest and authenticated record before a separate execution
   surface may consume it; keep that execution surface out of Phase 4.
6. Provide schema migration errors and rollback by retaining inputs and writing
   versioned outputs; no in-place conversion.

## Recommended Phase 5/6 safeguards

- Use only synthetic fixtures with stable expected findings and explicit licenses.
- Before any remote evaluation, approve the exact provider/model and egress hosts,
  inject a scoped credential only through the trusted runner, cap calls/tokens/
  cost/time, define retention/deletion, and test the kill switch. Default to no
  remote call when any field is unresolved. Disable provider-side tools, shell,
  browsing, repository access, and code execution; permit only the exact provider
  protocol/host/port/method and synthetic payload class.
- Record evaluator prompt, model/provider/version, parameters, timestamp, and
  rubric revision; separate deterministic contract checks from probabilistic scores.
- Set quality thresholds from repeated baselines and human review, not one run.
- Treat model outputs as untrusted artifacts and redact them before retention.
- For any future integration, default to read-only annotations. A write permission,
  external network destination, retention period, or telemetry field requires a
  separately approved threat model and user-visible opt-in.
- Give every synthetic fixture a stable ID, explicit license, and expected rule/
  finding IDs. Approve repeat count and thresholds before evaluation; require
  complete provenance on every run and prove no real repository/customer data.
- For each integration, test the permission manifest, inability to approve or
  execute prompts, kill switch and credential revocation, retention deletion,
  and complete audit trail before enabling it.
- Treat fork, issue, PR, review, commit, branch, and check text as untrusted. Do not
  check out or execute PR code in a privileged context; avoid `pull_request_target`,
  pin every third-party Action to a reviewed full commit SHA, use read-only tokens
  and explicit minimal permissions, and separate annotation from merge authority.

## Owner decisions before future phases

- **Phase 3:** approve adding non-Markdown local tooling, its runtime/dependency
  policy, supported platforms, and whether hosted CI is separately permitted in
  a later Phase 6 integration. Phase 3 itself adds no hosted workflow.
- **Phase 4:** approve the local-only renderer ADR, schema/versioning policy,
  canonical byte contract, output location, and explicit non-execution boundary.
- **Phase 5:** approve evaluation purpose, provider/model or local runner, exact
  egress, credential source, budget/time limits, retention/telemetry, fixture
  licenses, repeat count, thresholds, and the rule that scores cannot approve.
- **Phase 6:** approve each integration independently with its dependency phase,
  permissions, data destinations, owner, kill switch, audit/retention tests, and
  rollback/revocation plan.

## Owner decisions before a public or tagged release

- Select and add an explicit license; the factory does not assume one on the owner's behalf.
- Decide repository visibility and a GitHub plan/settings combination that supports the desired default-branch rules, secret push protection, dependency alerts, and private vulnerability reporting.
- Define required review/check names only after deterministic Phase 3 validation exists.
- Approve the release version and changelog; merging a documentation PR does not create a release or tag automatically.
