# Changelog

All notable user-visible changes to the Prompt Factory document contract are recorded here. No tagged release exists yet.

## Unreleased

### Added

- Canonical project preset template, explicit roadmap, and template catalog.
- Project intake and phase ticket-decomposition workflows with a planning rubric.
- Dependency-change, diff-based code-review, and security-review workflows.
- Security policy and rubrics covering untrusted content, redaction, commands, paths, dependencies, external effects, and evidence.
- A filled example for every core template.
- Contribution, Git workflow, and future semantic-versioning guidance.
- Phase 3–6 extension plan for deterministic validation, canonical local
  rendering, synthetic regression evaluation, and governed integrations.
- Explicit owner decisions, dependency phases, measurable exit criteria, and
  hosted/provider security gates for each future extension phase.

### Changed

- Unified implementation-oriented templates around one goal, exact files, acceptance criteria, related/full verification, non-goals, prohibitions, safety boundaries, and final response format.
- Split independent final-QA findings into one-goal fix tickets.
- Marked generic project presets as archetypes and added explicit constraints and security-review context.
- Reduced the scaffold example to a runnable health-check checkpoint rather than broad future stubs.
- Made dependency tickets operation-specific with Add/Update/Remove/Lock-only
  ordering, separate trusted preflight, externally provisioned sealed decision
  environments, and fresh downstream runtime binding.
- Added immutable approval-record and complete worktree-context contracts to every
  execution template, including nonce budget `1` and append-only
  `RESERVED(PENDING) → APPROVED → CLAIMED` events; execution examples are
  explicitly unapproved documentation.

### Security

- Removed unsafe “forward as-is” guidance.
- Delimited repository, diff, log, error, QA, and external material as untrusted evidence.
- Required redacted diagnostic output, workspace path resolution, trusted command fields, dependency review, and final diff-scope checks.
- Added separate staged/unstaged/untracked/ignored baselines, ignored-content
  digests, exact executable paths, bounded credential-free temp/cache roots, and
  post-response origin rechecks.
- Added authenticated external approval metadata with one-session claim/consume
  semantics and fail-closed invalidation; byte-level prompt integrity is explicitly
  deferred to canonical Phase 3/4 tooling.
- Bound full HEAD/index and staged/unstaged/untracked/ignored path-plus-content
  identities, a digest-pinned non-mutating safe-Git runner, split capabilities,
  scrubbed runtime, strict paths, zero-by-default egress, and external guarded cleanup.
- Split dependency resolution/download/policy analysis into a separately authorized
  trusted preflight. The trusted orchestrator provisions and seals an offline
  hash-verified environment before final rendering; final execution performs no
  package-manager/resolver/install/build/environment mutation and verifies only
  approved candidate bytes, bound immutable policy evidence, imports, and tests.
