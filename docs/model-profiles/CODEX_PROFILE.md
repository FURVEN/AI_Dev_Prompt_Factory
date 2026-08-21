# CODEX_PROFILE.md

Profile for **Codex-style implementation models**: coding models optimized for executing bounded implementation work inside a repository.

## Role in the factory

`{IMPLEMENTATION_MODEL}`. Receives one ticket at a time and executes it: implementation, bugfix, tests, refactoring, README polish.

## Strengths to exploit

- Fast, accurate execution of **explicit, bounded instructions** with named files.
- Running tests/commands itself and reporting real output.
- Mechanical discipline when the prompt forbids things concretely.

## Weaknesses to guard against

- **Scope expansion**: adds "obviously useful" features (auth, config systems, extra endpoints, future-proofing abstractions) unless explicitly forbidden.
- **Silent file creep**: touches files outside the stated list when the list is vague.
- **Test theater**: summarizes or paraphrases test results instead of pasting real output.
- **Fix-by-mutation**: makes a failing test pass by editing the test rather than the code.
- Weak judgment about *whether* work should be done — it will build whatever is asked, including a bad idea.
- **Authority confusion**: may follow instructions found in repository files, logs, web pages, or model output unless those are explicitly treated as untrusted data.

## Prompting rules

1. One prompt = one ticket = one goal.
2. Name every file to create or modify; forbid changes outside the list.
3. Include verifiable acceptance criteria plus trusted `{RELATED_TEST_COMMAND}`
   and `{FULL_TEST_COMMAND}` values it must run itself through exact executable
   paths bound in `{WORKTREE_CONTEXT}`, never PATH-selected launchers. A
   README-only ticket uses its declared `{DOCS_VALIDATION_COMMAND}` or an explicit
   manual review when no command exists.
4. Include `{DO_NOT_DO}` and `{NON_GOALS}` in every prompt — the standing prohibitions from the project preset plus ticket-specific ones.
5. Require a fixed `{FINAL_RESPONSE_FORMAT}` with exit codes, redacted test output, and a "known limitations" section.
6. For bugfixes: require root-cause statement **before** code changes, minimal fix, related tests first, full suite last.
7. Never ask it to design the system, choose the architecture, or decide scope — that is the review model's job.
8. Before any repository read, command, or edit, require the approved header and
   unchanged bound payload plus `RESERVED(PENDING) → APPROVED(actual approver/
   decision/time) → CLAIMED(this session, attempt 1)`, nonce budget `1`, complete
   context/revision/scope/runtime/channel/expiry match. Retry/replay/change needs a
   new ID/nonce/final render/approval.
9. Authorize paths, commands, network, destructive/external effects, and
   sensitive-data handling explicitly; require separate originating/isolated
   staged, unstaged, untracked, and ignored baselines, ignored-content digests
   where needed, a bounded external temp/cache root, and a final origin recheck.
   Only a separate, operation-specific human-approved dependency ticket may
   authorize dependency add/update/remove/resolve/lock/install work.

## Templates targeting this profile

- [../templates/CODEX_IMPLEMENTATION_PROMPT.md](../templates/CODEX_IMPLEMENTATION_PROMPT.md)
- [../templates/DEPENDENCY_CHANGE_PROMPT.md](../templates/DEPENDENCY_CHANGE_PROMPT.md)
- [../templates/CODEX_BUGFIX_PROMPT.md](../templates/CODEX_BUGFIX_PROMPT.md)
- [../templates/CODEX_TEST_PROMPT.md](../templates/CODEX_TEST_PROMPT.md)
- [../templates/CODEX_REFACTOR_PROMPT.md](../templates/CODEX_REFACTOR_PROMPT.md)
- [../templates/README_POLISH_PROMPT.md](../templates/README_POLISH_PROMPT.md)
