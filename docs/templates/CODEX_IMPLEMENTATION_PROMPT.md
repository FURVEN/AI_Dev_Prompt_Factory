# CODEX_IMPLEMENTATION_PROMPT.md

Template for asking an implementation model (`{IMPLEMENTATION_MODEL}`) to implement **one new feature ticket**.

## When to use

- A new, bounded feature ticket exists with a single goal.
- Not for bug fixing (`CODEX_BUGFIX_PROMPT.md`), tests only (`CODEX_TEST_PROMPT.md`), or restructuring (`CODEX_REFACTOR_PROMPT.md`).

## Preconditions

- One ticket = one goal. If `{GOAL}` needs more than one sentence, split the ticket.
- `{FILES_TO_CREATE}` / `{FILES_TO_MODIFY}` list exact repository-relative paths. At least one list contains a real path; an unused list says `(none)`.
- `{DO_NOT_DO}` always includes the project preset's standing prohibitions plus ticket-specific ones.
- `{PHASE}` matches the ticket content. A ticket containing later-phase responsibilities is a wrong ticket — fix the ticket, not the prompt.

## Variables

`{TICKET_ID}` `{PHASE}` `{GOAL}` `{PROJECT_NAME}` `{PROJECT_TYPE}` `{TECH_STACK}` `{ARCHITECTURE_CONTEXT}` `{CONSTRAINTS}` `{BACKGROUND}` `{CURRENT_STATE}` `{FILES_TO_CREATE}` `{FILES_TO_MODIFY}` `{DETAILED_INSTRUCTIONS}` `{ACCEPTANCE_CRITERIA}` `{RELATED_TEST_COMMAND}` `{FULL_TEST_COMMAND}` `{NON_GOALS}` `{DO_NOT_DO}` `{FINAL_RESPONSE_FORMAT}`

Definitions: [../PROMPT_FACTORY.md](../PROMPT_FACTORY.md) §3. Project-wide values come from the project preset.

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# Implementation Prompt

## Ticket ID

{TICKET_ID}

## Phase / scope boundary

{PHASE}

Anything belonging to a later phase is out of scope for this ticket.

## Goal

{GOAL}

## Context

Project: {PROJECT_NAME} — {PROJECT_TYPE}.
Tech stack: {TECH_STACK}

Architecture context:
{ARCHITECTURE_CONTEXT}

Standing constraints:
{CONSTRAINTS}

Background:
{BACKGROUND}

Current state:
{CURRENT_STATE}

## Files to create

{FILES_TO_CREATE}

## Files to modify

{FILES_TO_MODIFY}

Every path above must be repository-relative and remain inside the workspace.
Do not create or modify any file outside these two lists. If you believe another
file must change, stop and report it under "Known limitations" instead of
changing it.

## Detailed instructions

{DETAILED_INSTRUCTIONS}

## Acceptance criteria

{ACCEPTANCE_CRITERIA}

## Verification commands

Run the smallest relevant check first:

{RELATED_TEST_COMMAND}

Run the complete established suite last:

{FULL_TEST_COMMAND}

Run both commands yourself and include their exit codes and redacted output in
your final response. If either command is unavailable or unsafe, stop and report
why instead of substituting a different command.

## Non-goals

The following are explicitly NOT part of this ticket:

{NON_GOALS}

## Do not do

{DO_NOT_DO}

Do not expand scope beyond this ticket. One ticket, one goal. If you finish
early, stop — do not add "obvious next steps" on your own.

## Final response format

{FINAL_RESPONSE_FORMAT}

(Default:
1. Changed files
2. Summary of changes
3. Test results — paste real output
4. Known limitations
5. Next recommended ticket)
```

---

## Result review checklist (human, after the model responds)

- [ ] Changed files are all within `{FILES_TO_CREATE}` / `{FILES_TO_MODIFY}`
- [ ] Test results are real pasted output, not a summary — re-request if summarized
- [ ] No later-phase features slipped in
- [ ] Every acceptance criterion is met or explicitly reported as unmet
- [ ] If scope expanded → use [CLAUDE_SCOPE_REDUCTION_PROMPT.md](./CLAUDE_SCOPE_REDUCTION_PROMPT.md)
