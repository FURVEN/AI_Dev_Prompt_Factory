# CODEX_TEST_PROMPT.md

Template for asking an implementation model to **add tests** without touching production code.

## When to use

- A module or feature lacks coverage, or a fixed bug needs a regression test.
- One ticket covers at most 1–2 target modules. Never send "add tests for everything".
- Production code is **not** changed in a test ticket. Bugs found during testing are reported, then fixed via [CODEX_BUGFIX_PROMPT.md](./CODEX_BUGFIX_PROMPT.md).

## Variables

`{TICKET_ID}` `{PHASE}` `{PROJECT_NAME}` `{TARGET_MODULES}` `{TEST_PURPOSE}` `{TEST_DATA}` `{TEST_COMMAND}` `{DO_NOT_DO}`

`{TEST_PURPOSE}`: what the tests must guarantee, as behavior statements. `{TEST_DATA}`: fixture description with fixed (not random) realistic values.

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Test Prompt

## Ticket ID

{TICKET_ID}

## Project / phase

{PROJECT_NAME} — {PHASE}

## Goal

Add tests for {TARGET_MODULES}. Do not change any production code.

## Test purpose

{TEST_PURPOSE}

(State what behavior the tests must guarantee, e.g. "the validator rejects
inputs whose parts do not sum to the declared total, and accepts exact
matches.")

## Test data

{TEST_DATA}

(Describe fixtures with fixed, realistic values — no random data. Put shared
fixtures in the project's standard fixture location if reused.)

## Required cases

Write at least one test in each category:

1. Normal cases — typical valid input produces the expected output.
2. Failure cases — invalid input raises the expected error or returns the
   expected failure result. Assert on the error type/message, not just
   "it fails".
3. Edge cases — empty/None inputs, zero and negative values, boundary sizes,
   duplicates, rounding boundaries — whichever apply to the target module.

## Test command

{TEST_COMMAND}

Run the new tests first, then the full suite. Paste both outputs in your
final response.

## Do not do

- Do not modify any production code. If a test reveals a bug, mark the test
  as expected-failure with a reason and report the bug — do not fix it here.
- Do not modify or delete existing tests.
- Do not add new dependencies beyond the project's established test tooling.
- Do not call real external APIs; all tests must run offline.

{DO_NOT_DO}

## Final response format

1. New test files and test names
2. What each test guarantees (one line per test)
3. Test results (new tests, then full suite)
4. Bugs discovered but NOT fixed (for a separate bugfix ticket)
5. Coverage gaps that remain
```

---

## Result review checklist

- [ ] No production code changed (check the diff outside the test directory)
- [ ] Normal / failure / edge categories all present
- [ ] Failure cases assert error type/message, not just failure
- [ ] Tests pass offline without API keys or network
- [ ] Discovered bugs → separate bugfix ticket created
