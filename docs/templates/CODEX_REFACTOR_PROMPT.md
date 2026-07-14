# CODEX_REFACTOR_PROMPT.md

Template for asking an implementation model to perform a **structure-only refactor** with zero behavior change.

## When to use

Only when one of these holds:

- A file has grown to hold multiple responsibilities.
- Module/layer responsibilities have blurred (logic living in the wrong module).
- Later-phase responsibilities leaked into current-phase code and must be removed or isolated.
- Duplication has accumulated.

To change behavior, use [CODEX_IMPLEMENTATION_PROMPT.md](./CODEX_IMPLEMENTATION_PROMPT.md) instead.

## Preconditions

- The full test suite passes **before** refactoring. If it's red, BUGFIX first.
- The refactor scope is a named file list. Never "clean up the whole codebase".

## Variables

`{TICKET_ID}` `{PHASE}` `{PROJECT_NAME}` `{REFACTOR_REASON}` `{FILES_TO_MODIFY}` `{TARGET_STRUCTURE}` `{ARCHITECTURE_CONTEXT}` `{TEST_COMMAND}` `{DO_NOT_DO}`

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Refactor Prompt

## Ticket ID

{TICKET_ID}

## Project / phase

{PROJECT_NAME} — {PHASE}

## Goal

Refactor structure only. Improve the organization described below with ZERO
behavior change. Every test that passes now must pass after, unchanged.

## Why this refactor is needed

{REFACTOR_REASON}

## Files in scope

{FILES_TO_MODIFY}

Do not touch files outside this list except to update imports.

## Target structure

{TARGET_STRUCTURE}

(Describe the desired end state: which class/function lives in which file,
what each module is responsible for after the refactor.)

Architecture context to preserve:
{ARCHITECTURE_CONTEXT}

## Rules

1. No behavior change. Do not fix bugs, add features, or "improve" logic —
   even if you spot problems. Report them in your final response instead.
2. Run the full test suite BEFORE refactoring and confirm it passes. If it
   does not, stop and report — never refactor on a red suite.
3. Run the full test suite AFTER refactoring: {TEST_COMMAND}
   All tests must pass without modifying test assertions. Updating test
   imports/paths to follow moved code is allowed.
4. Minimize public API changes. Keep function signatures, class names, and
   entry points stable where possible. List every public API change you
   could not avoid.
5. If the refactor makes existing documentation inaccurate (structure, paths,
   run commands), update that documentation in the same change.

## Do not do

- Do not add new dependencies.
- Do not add features "while restructuring for the future".

{DO_NOT_DO}

## Final response format

1. Changed files (moved / split / deleted, with old → new mapping)
2. Summary of the structural change
3. Public API changes (ideally: "none")
4. Test results before and after (paste output)
5. Problems noticed but deliberately NOT fixed (for separate tickets)
6. Documentation updated? (yes/no + what changed)
```

---

## Result review checklist

- [ ] Tests pass before and after, with no assertion changes
- [ ] No behavior change or bugfix smuggled in
- [ ] Public API changes, if any, are listed
- [ ] Docs still match the actual structure
- [ ] If the goal was isolating later-phase code, it is actually removed/isolated
