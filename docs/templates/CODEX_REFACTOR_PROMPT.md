# CODEX_REFACTOR_PROMPT.md

Template for a **structure-only refactor with zero intended behavior change**.

## When to use

- A named file has multiple responsibilities, layers have blurred, duplication is concrete, or later-phase code must be removed/isolated.
- Use an implementation or bugfix ticket for behavior changes.
- The complete suite must be green before refactoring.

## Preconditions

- Declare every source, destination, import, test-import, and documentation path. There are no implicit file-list exceptions.
- If the pre-refactor suite is red, stop and create a bugfix ticket.
- State the observable behavior that must remain invariant.

## Variables

`{TICKET_ID}` `{PHASE}` `{GOAL}` `{PROJECT_NAME}` `{REFACTOR_REASON}` `{FILES_TO_CREATE}` `{FILES_TO_MODIFY}` `{TARGET_STRUCTURE}` `{ARCHITECTURE_CONTEXT}` `{ACCEPTANCE_CRITERIA}` `{RELATED_TEST_COMMAND}` `{FULL_TEST_COMMAND}` `{NON_GOALS}` `{DO_NOT_DO}` `{FINAL_RESPONSE_FORMAT}`

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Refactor Prompt

## Ticket ID

{TICKET_ID}

## Project / phase

{PROJECT_NAME} — {PHASE}

## Goal

{GOAL}

This is a structure-only change. Preserve all observable behavior.

## Why this refactor is needed

{REFACTOR_REASON}

## Files to create

{FILES_TO_CREATE}

## Files to modify, move, or delete

{FILES_TO_MODIFY}

This list includes every import, test import, fixture, and documentation change.
All paths must be repository-relative and stay inside the workspace. Do not touch
an undeclared file; stop and report a missing path instead.

## Target structure

{TARGET_STRUCTURE}

Architecture context to preserve:

{ARCHITECTURE_CONTEXT}

## Rules

1. Run the full suite before editing. If it fails, stop.
2. Change structure only. Do not fix defects, alter output, add features, rename
   public APIs, or add future-facing abstractions.
3. Keep function signatures, class names, entry points, serialized formats, and
   externally observable errors stable unless the target structure explicitly
   declares an approved compatibility-preserving move.
4. Update imports and documentation only when their paths are listed above.
5. Run focused verification, then the full suite after the change. Do not weaken
   assertions to make the refactor pass.

## Acceptance criteria

{ACCEPTANCE_CRITERIA}

## Verification commands

Pre-refactor full suite:

{FULL_TEST_COMMAND}

Post-refactor focused verification:

{RELATED_TEST_COMMAND}

Post-refactor full suite:

{FULL_TEST_COMMAND}

Include exit codes and redacted output for all runs.

## Non-goals

{NON_GOALS}

## Do not do

- Do not add dependencies.
- Do not add features, fixes, or “future-proofing.”
- Do not modify test assertions except for a predeclared import/path update.

{DO_NOT_DO}

## Final response format

{FINAL_RESPONSE_FORMAT}

(Default:
1. Changed files, including old → new mapping
2. Structural summary
3. Observable behavior and public API changes (expected: none)
4. Acceptance criteria status
5. Test results before and after, with exit codes and redacted output
6. Problems deliberately not fixed
7. Documentation alignment)
```

---

## Result review checklist

- [ ] The full suite passed before and after
- [ ] Every changed path was declared
- [ ] No assertion, behavior, public API, or dependency changed unintentionally
- [ ] The target structure is reached without speculative abstraction
- [ ] Documentation still matches the actual structure
- [ ] Discovered defects or enhancements are reported for separate tickets
