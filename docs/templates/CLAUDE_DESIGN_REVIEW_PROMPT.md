# CLAUDE_DESIGN_REVIEW_PROMPT.md

Template for asking a review model (`{REVIEW_MODEL}`, e.g. Claude Fable / Claude Code) to perform a **design / architecture review**.

## When to use

- After a few tickets, to check the design still fits the current phase.
- Before designing the next batch of tickets.
- If the concern is specifically "the implementation grew beyond scope", use the focused [CLAUDE_SCOPE_REDUCTION_PROMPT.md](./CLAUDE_SCOPE_REDUCTION_PROMPT.md) instead.

## Preconditions

- Paste the concrete review target (design doc, ticket list, file tree, or the implementation model's final report). "Look at the repository" is weaker than a pasted artifact.
- The final output section ("Next implementation prompt") must be complete and paste-ready. If it isn't, re-request.

## Variables

`{PROJECT_NAME}` `{PROJECT_TYPE}` `{PHASE}` `{TECH_STACK}` `{ARCHITECTURE_CONTEXT}` `{KNOWN_RISKS}` `{CONSTRAINTS}` `{REVIEW_TARGET}` `{CONCERNS}` `{IMPLEMENTATION_MODEL}` `{FULL_TEST_COMMAND}` `{DO_NOT_DO}`

`{REVIEW_TARGET}`: what to review, pasted in. `{CONCERNS}`: optional human worries.

---

## Template (copy the block, fill every variable, paste into the review model)

```markdown
# Design Review Prompt

You are reviewing the design/implementation of {PROJECT_NAME}, a {PROJECT_TYPE}.

Approved tech stack:
{TECH_STACK}

Phase roadmap and scale expectations:
{ARCHITECTURE_CONTEXT}

Standing constraints:
{CONSTRAINTS}

Known risks to weigh:
{KNOWN_RISKS}

Standing prohibitions:
{DO_NOT_DO}

## Current phase

{PHASE}

## What to review

{REVIEW_TARGET}

## My concerns (optional)

{CONCERNS}

## Review criteria — answer each explicitly

1. Phase boundary: Is anything from a later phase mixed into the current
   phase? Name each violation concretely (file/feature).
2. Right-sizing: Is the design appropriate for this project's actual scale?
   Flag anything over-engineered for that scale (unnecessary abstraction
   layers, message queues, microservices, orchestration, complex config
   systems) as over-engineering.
3. Usability: Could the intended users actually use this? What is the
   minimum missing piece, if any?
4. Security/privacy: Are logging, data storage, and retention handled with
   reasonable care for the data this project touches and its scale?
5. Cost control: Could anything generate uncontrolled cost later (unbounded
   API calls, unbounded storage)? Is a usage limit designed in?
6. Ticketability: Can each remaining piece be implemented by
   {IMPLEMENTATION_MODEL} in small, independent tickets? Flag anything too
   entangled to ticket cleanly.
7. Honesty: Does the project's own description match what is actually
   implemented, without overstating?

## Output format — use exactly these six sections

### 1. Keep
What is correctly scoped and should not be touched.

### 2. Reduce
What exists but is oversized for the current phase — and what the smaller
version looks like.

### 3. Change
Concrete design problems that must change, with the reason.

### 4. Defer
Anything that belongs to a later phase. State which phase it moves to.

### 5. Risk assessment
Remaining risks, each with likelihood, impact, and when it must be addressed.

### 6. Next implementation prompt
Write ONE complete, paste-ready implementation prompt (following the
CODEX_IMPLEMENTATION or CODEX_REFACTOR template structure: Ticket ID, Phase,
Goal, Context, Files to create/modify, Detailed instructions, Acceptance
criteria, related verification, full suite: {FULL_TEST_COMMAND}, Non-goals,
Do not do, Final response format) that executes the highest-priority single
action from sections 2–4. If several actions are independent, choose only the
first and list the rest under Defer. Do not summarize — write the full prompt
with no unfilled variables.
```

---

## Result review checklist

- [ ] All six sections (Keep / Reduce / Change / Defer / Risk / Next prompt) are filled
- [ ] Phase violations are named at file/feature level, not vaguely
- [ ] The "next prompt" is paste-ready with no unfilled variables
- [ ] The review points at this project's actual artifacts, not generic advice
