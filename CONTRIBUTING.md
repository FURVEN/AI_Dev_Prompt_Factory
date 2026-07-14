# Contributing

Contributions should strengthen the Prompt Factory as a reusable Markdown prompt library. Do not add or scaffold an example application in this repository.

## Change scope

- Core templates remain project-agnostic.
- Project facts live in a concrete file under `docs/project-presets/`.
- Generic project-type files are marked archetypes and cannot be used as final values.
- One pull request contains one coherent ordered delivery. It may span adjacent
  documentation phases when each phase has its own validated, reviewable commit
  and the PR body records the boundaries and checks.
- Non-Markdown tooling, a CLI, API, or hosted service requires an explicit product decision under the gates in [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Authoring a template

1. Define one workflow situation and one target role.
2. Add a `## Variables` section listing every uppercase placeholder used in the copy block, and no unused variable.
3. Make the final prompt complete after substitution: one goal, phase, exact
   repository-relative files when implementation is possible, observable
   criteria, trusted commands, non-goals, prohibitions, safety boundaries, and
   final response format. An execution template additionally declares
   `{APPROVAL_RECORD_ID}`, begins with the approved-record header, and checks the
   unchanged bound payload plus `RESERVED(PENDING) → APPROVED(actual approver/
   decision/time) → CLAIMED(this session, attempt 1)` before action.
4. Delimit repository, diff, log, external, tool, and model content as untrusted
   evidence. Before transmission, require trusted minimization/redaction and a
   recorded reject-or-escape decision for every exact closing delimiter. Never
   instruct users to forward generated output “as-is.”
5. Add or update the matching rubric and a fully filled example with no unresolved
   placeholder. An execution-template example begins
   `UNAPPROVED EXAMPLE — DO NOT EXECUTE` and never carries real approval metadata.
6. Add the template/rubric/example row to [`docs/TEMPLATE_CATALOG.md`](docs/TEMPLATE_CATALOG.md) and update the operating manual.

## Authoring a preset

1. Copy [`PROJECT_PRESET_TEMPLATE.md`](docs/project-presets/PROJECT_PRESET_TEMPLATE.md) or a close archetype.
2. Use a concrete project name, users, scale, tech stack, commands, and phase exit criteria.
3. Define architecture, constraints, prohibitions, risks, QA additions, data classification, trust boundaries, deployment context, controls, and exceptions.
4. Declared preset-schema brace labels may remain as keys/headings; remove every
   authoring sentinel and unresolved token from value cells and free text before
   declaring the preset concrete.
5. Keep future capabilities in later phases; do not add speculative extension infrastructure.

## Required checks

Before every phase commit and pull-request update:

- Resolve every relative Markdown link.
- Compare each template's declared variables with placeholders used in its copy block.
- Confirm every filled example has no identifier-style brace placeholder of any
  case. In a concrete preset, allow only declared schema labels/headings and
  reject unresolved tokens in values/free text plus every archetype sentinel.
- Review every implementation-oriented template against the implementation and security rubrics.
- Verify every execution template declares and uses `{APPROVAL_RECORD_ID}`, and
  every review-generated proposal keeps the pending-provisioning sentinel until
  a trusted orchestrator renders a fresh core template.
- Run `git diff --check`.
- Scan the worktree and history for secrets with an available dedicated scanner; redact diagnostic output.
- Capture the originating worktree, then default to a clean isolated worktree
  with its own staged, unstaged, untracked, and ignored baseline. The expected
  repository-local ignored set is empty; digest and policy-check every unavoidable
  ignored artifact. Stop on declared/dirty path overlap; a human-approved
  dirty-tree exception preserves pre-patch bytes and hashes. Provision exact
  executable/runtime paths and one initially empty, bounded, credential-free
  external temp/cache root with cleanup ownership. Compare the final four state
  classes and ignored-content digests with the execution baseline, then separately
  verify the originating baseline is unchanged before staging or acceptance.
- For an execution handoff, render the core template only after provisioning,
  reserve an inactive ID/nonce budget `1`, keep the complete context-bound payload
  unchanged, append authenticated APPROVED and one-session CLAIMED events, and
  verify revisions, scopes, runtime, channel, expiry, full HEAD/index/all-four
  content identities, safe-Git vectors, and cleanup binding. Retry/replay or any
  content/context change requires a new ID/nonce/final render/approval.

When Phase 3 repository validation tooling is separately approved, these checks
should become deterministic local gates with CI-ready output. Adding a hosted
workflow, annotation, or required check is a separate Phase 6 owner decision.
Until then, record the manual result in the pull request.

## Git workflow

- Branch from the default branch with a descriptive `agent/…` or feature branch.
- Keep unrelated user changes out of the commit.
- Create one terse commit per completed, validated phase.
- Push the feature branch and use a Draft PR while later phases are in progress.
- Do not push directly to the default branch or mark the PR ready until final link, variable, example, diff, and security checks pass.

## Versioning

If tagged releases are introduced, use semantic versioning for the document contract:

- **PATCH** — corrections that do not change required variables or workflow behavior.
- **MINOR** — backward-compatible templates, rubrics, presets, or optional fields.
- **MAJOR** — removed/renamed required variables, incompatible output contracts, or changed trust/security semantics.

Update [`CHANGELOG.md`](CHANGELOG.md) for user-visible changes. A Git tag or release is a separate explicit action and is not implied by merging a pull request.

## Security

Follow [`SECURITY.md`](SECURITY.md). Never put a real secret, customer record, exploit payload, or private repository content in an example, issue, review comment, prompt, or test transcript.
