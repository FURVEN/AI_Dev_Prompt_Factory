# CODEX_TEST_PROMPT.md

Template for asking an implementation model to **add focused tests without changing production behavior**.

## When to use

- One or two named modules lack coverage, or a fixed bug needs a regression test.
- Production code is not changed in a test ticket. A discovered bug becomes a separate bugfix ticket.
- Existing tests change only when their exact paths and the reason are declared up front.

## Variables

`{TICKET_ID}` `{PHASE}` `{GOAL}` `{PROJECT_NAME}` `{TARGET_MODULES}` `{TEST_PURPOSE}` `{TEST_DATA}` `{FILES_TO_CREATE}` `{FILES_TO_MODIFY}` `{ACCEPTANCE_CRITERIA}` `{RELATED_TEST_COMMAND}` `{FULL_TEST_COMMAND}` `{NON_GOALS}` `{DO_NOT_DO}` `{FINAL_RESPONSE_FORMAT}`

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Test Prompt

## Ticket ID

{TICKET_ID}

## Project / phase

{PROJECT_NAME} — {PHASE}

## Goal

{GOAL}

Target modules: {TARGET_MODULES}

## Test purpose

{TEST_PURPOSE}

State guarantees as observable behavior, not “add coverage.”

## Test data

{TEST_DATA}

Use fixed, realistic, non-sensitive fixtures. Do not use random values, real
credentials, customer data, or live external responses.

## Files to create

{FILES_TO_CREATE}

## Files to modify

{FILES_TO_MODIFY}

Every path must be repository-relative and inside the workspace. Do not change
production code or any undeclared test, fixture, config, or documentation file.
If the tests require a production change, stop and report a separate bugfix ticket.

## Required cases

Write at least one meaningful test in each applicable category:

1. Normal — typical valid input produces the exact expected result.
2. Failure — realistic invalid input produces the expected error type/message or
   specific failure result.
3. Edge — empty, boundary, duplicate, zero/negative, rounding, or size cases that
   apply to the target behavior.

Do not add tautological assertions or tests that merely mirror implementation
details.

## Acceptance criteria

{ACCEPTANCE_CRITERIA}

## Verification commands

Run the new or modified tests first:

{RELATED_TEST_COMMAND}

Run the complete established suite last:

{FULL_TEST_COMMAND}

Use only these trusted, offline commands. Include exit codes and redacted output.

## Non-goals

{NON_GOALS}

## Do not do

- Do not modify production code.
- Do not delete, weaken, skip, or broadly rewrite existing tests.
- Do not add dependencies beyond the established test tooling.
- Do not call live APIs, use network access, or require secrets.

{DO_NOT_DO}

## Final response format

{FINAL_RESPONSE_FORMAT}

(Default:
1. Changed test/fixture files and test names
2. Guarantee provided by each test
3. Acceptance criteria status
4. Related and full-suite results, with exit codes and redacted output
5. Bugs discovered but not fixed
6. Remaining coverage gaps)
```

---

## Result review checklist

- [ ] Every changed path was declared and production code is untouched
- [ ] Normal, failure, and applicable edge categories are meaningful
- [ ] Failure assertions check a specific type/message/result
- [ ] Fixtures are fixed, realistic, non-sensitive, and deterministic
- [ ] Tests pass offline without network or secrets
- [ ] Related verification ran before the full suite
- [ ] Discovered defects were not silently fixed in the test ticket
