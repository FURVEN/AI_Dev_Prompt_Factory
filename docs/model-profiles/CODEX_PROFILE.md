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

## Prompting rules

1. One prompt = one ticket = one goal.
2. Name every file to create or modify; forbid changes outside the list.
3. Include verifiable acceptance criteria plus trusted `{RELATED_TEST_COMMAND}` and `{FULL_TEST_COMMAND}` values it must run itself.
4. Include `{DO_NOT_DO}` and `{NON_GOALS}` in every prompt — the standing prohibitions from the project preset plus ticket-specific ones.
5. Require a fixed `{FINAL_RESPONSE_FORMAT}` with exit codes, redacted test output, and a "known limitations" section.
6. For bugfixes: require root-cause statement **before** code changes, minimal fix, related tests first, full suite last.
7. Never ask it to design the system, choose the architecture, or decide scope — that is the review model's job.

## Templates targeting this profile

- [../templates/CODEX_IMPLEMENTATION_PROMPT.md](../templates/CODEX_IMPLEMENTATION_PROMPT.md)
- [../templates/CODEX_BUGFIX_PROMPT.md](../templates/CODEX_BUGFIX_PROMPT.md)
- [../templates/CODEX_TEST_PROMPT.md](../templates/CODEX_TEST_PROMPT.md)
- [../templates/CODEX_REFACTOR_PROMPT.md](../templates/CODEX_REFACTOR_PROMPT.md)
- [../templates/README_POLISH_PROMPT.md](../templates/README_POLISH_PROMPT.md)
