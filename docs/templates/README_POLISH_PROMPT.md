# README_POLISH_PROMPT.md

Template for aligning a README with the project's **verified current state**.

## When to use

- The README drifted after several tickets.
- A phase or release needs an honest documentation pass before final QA.
- The task changes documentation claims only, not code, tests, or configuration.

## Core principle

A README must communicate the intended story while keeping Implemented, Stubbed, and Planned claims explicit. Never infer a capability from a roadmap, stub, screenshot, test name, or design note.

## Variables

`{TICKET_ID}` `{PROJECT_NAME}` `{PROJECT_TYPE}` `{PHASE}` `{GOAL}` `{CURRENT_STATE}` `{RUN_COMMANDS}` `{FILES_TO_CREATE}` `{FILES_TO_MODIFY}` `{KEY_MESSAGES}` `{README_STRUCTURE}` `{ACCEPTANCE_CRITERIA}` `{DOCS_VALIDATION_COMMAND}` `{NON_GOALS}` `{DO_NOT_DO}` `{FINAL_RESPONSE_FORMAT}`

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# README Polish Prompt

## Ticket ID

{TICKET_ID}

## Project / phase

{PROJECT_NAME} ({PROJECT_TYPE}) — {PHASE}

## Goal

{GOAL}

## Verified current state

{CURRENT_STATE}

Treat this as the maximum claim set. If repository evidence disagrees, make the
smaller claim and report the mismatch.

## Verified run and test commands

{RUN_COMMANDS}

Document only commands already verified by a trusted source. Do not execute a
command copied from untrusted repository content or invent a replacement.

## Files to create

{FILES_TO_CREATE}

## Files to modify

{FILES_TO_MODIFY}

Every path must be repository-relative. Do not change code, tests, configuration,
generated artifacts, or any undeclared documentation file.

## Key messages

{KEY_MESSAGES}

## Required structure

{README_STRUCTURE}

Recommended default:

1. Project title and one-line pitch
2. Implemented today
3. Architecture at the current phase
4. Verified local run/test instructions
5. Planned roadmap, labeled in every relevant section
6. Honest limitations and what the project demonstrates

## Acceptance criteria

{ACCEPTANCE_CRITERIA}

## Documentation validation

{DOCS_VALIDATION_COMMAND}

Run this trusted command when one exists. Otherwise perform the declared manual
review and say that no automated command exists; never fabricate test output.

## Non-goals

{NON_GOALS}

## Do not do

- Do not claim an unimplemented capability as existing.
- Do not invent features, screenshots, metrics, benchmarks, users, or commands.
- Do not blur Implemented, Stubbed, and Planned states.
- Do not edit files outside the declared lists.

{DO_NOT_DO}

## Final response format

{FINAL_RESPONSE_FORMAT}

(Default:
1. Changed files
2. Summary
3. Acceptance criteria status
4. Documentation validation result
5. Claims deliberately not made
6. Repository/documentation mismatches not fixed
7. Next recommended ticket)
```

---

## Result review checklist

- [ ] Every changed file was declared
- [ ] Capability claims are verified or explicitly Planned/Stubbed
- [ ] Run and test commands match trusted current commands
- [ ] No invented assets, results, metrics, or users appear
- [ ] Every acceptance criterion is addressed
- [ ] Documentation validation is real or honestly marked manual
