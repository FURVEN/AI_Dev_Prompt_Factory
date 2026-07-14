# CODEX_BUGFIX_PROMPT.md

Template for asking an implementation model to fix **one bug** — a failing test or a runtime error.

## When to use

- A concrete failure exists: a command that fails with a reproducible error.
- Never mix bug fixing with feature work. Fix first; new features go in a separate implementation ticket.
- If the fix looks like it needs more than ~3 files or public API changes, review the design first with [CLAUDE_DESIGN_REVIEW_PROMPT.md](./CLAUDE_DESIGN_REVIEW_PROMPT.md).

## Preconditions

- `{ERROR_MESSAGE}` is the **full** error message/traceback. Never summarize it.
- `{RECENT_CHANGES}` names the last ticket and what it changed — the single most useful clue for root-causing.

## Variables

`{PHASE}` `{PROJECT_NAME}` `{ERROR_MESSAGE}` `{FAILED_COMMAND}` `{EXPECTED_BEHAVIOR}` `{RECENT_CHANGES}` `{FILES_RELATED_TO_ERROR}` `{TEST_COMMAND}` `{DO_NOT_DO}`

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Bugfix Prompt

## Project / phase

{PROJECT_NAME} — {PHASE}

## Failed command

{FAILED_COMMAND}

## Error message (full)

{ERROR_MESSAGE}

## Expected behavior

{EXPECTED_BEHAVIOR}

## Recent changes

{RECENT_CHANGES}

## Files related to the error

{FILES_RELATED_TO_ERROR}

## Instructions — follow this order strictly

1. Analyze the ROOT CAUSE first. State it in one or two sentences before
   changing any code. If you cannot determine the root cause, say so and list
   what you would need to check — do not guess-fix.
2. Make the MINIMAL fix. Change as few lines and files as possible. Do not
   restructure, rename, or "clean up" surrounding code.
3. Run only the test(s) related to this bug first:
   {TEST_COMMAND}
4. Run the FULL test suite last.
5. Do not add any new feature while fixing.
6. Do not change existing public APIs, function signatures, or data models
   unless the root cause requires it. If you must, explain why.
7. Do not modify a failing test just to make it pass, unless the test itself
   is provably wrong. If you change a test, justify it explicitly.

## Do not do

{DO_NOT_DO}

## Final response format

1. Root cause (1–2 sentences)
2. Changed files
3. Diff summary (what changed and why it fixes the root cause)
4. Test results: related test output first, then full suite output
5. Any remaining risk or follow-up needed
```

---

## Result review checklist

- [ ] Root cause analysis came before any code change
- [ ] The change is minimal — no unrelated refactoring mixed in
- [ ] Related tests ran first, full suite ran last
- [ ] If a test was modified, the justification holds
- [ ] Same bug recurred twice → add a regression test via [CODEX_TEST_PROMPT.md](./CODEX_TEST_PROMPT.md)
