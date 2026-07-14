# CLAUDE_SCOPE_REDUCTION_PROMPT.md

Template for asking a review model to run a **scope reduction review**: the implementation (or the plan) appears to have grown beyond the current phase, and the goal is to find what to cut and produce the corrective prompt.

## When to use

- The implementation model's output includes features from a later phase.
- A ticket list or design has quietly accumulated later-phase responsibilities.
- You feel the project is getting bigger than the phase allows but can't name why.

This is the enforcement arm of scope control: its output ends with a proposed corrective prompt. Validate that prompt against the implementation and safety rubrics before sending it.

## Variables

`{PROJECT_NAME}` `{PROJECT_TYPE}` `{PHASE}` `{TECH_STACK}` `{ARCHITECTURE_CONTEXT}` `{CONSTRAINTS}` `{REVIEW_TARGET}` `{CONCERNS}` `{IMPLEMENTATION_MODEL}` `{RELATED_TEST_COMMAND}` `{FULL_TEST_COMMAND}` `{DO_NOT_DO}`

---

## Template (copy the block, fill every variable, paste into the review model)

```markdown
# Scope Reduction Review Prompt

You are performing a SCOPE REDUCTION review of {PROJECT_NAME}, a
{PROJECT_TYPE}. The working assumption is that the current implementation
or plan has grown beyond its phase. Your job is to find what to cut or
defer, and to produce the corrective prompt.

Phase roadmap:
{ARCHITECTURE_CONTEXT}

Approved tech stack and constraints:
{TECH_STACK}

{CONSTRAINTS}

Standing prohibitions:
{DO_NOT_DO}

## Current phase (the ONLY allowed scope)

{PHASE}

## What to review

{REVIEW_TARGET}

(Ticket list, file tree, diff summary, or the implementation model's final
report.)

## My concerns (optional)

{CONCERNS}

## Instructions

1. List every element that exceeds the current phase. For each: the file or
   feature, which phase it actually belongs to, and whether to DELETE it or
   ISOLATE it (and how).
2. List every element that is in-phase but oversized — where a simpler
   version would serve the current phase. Describe the smaller version.
3. Identify the minimal set that must remain for the current phase's goal.
4. Do NOT propose new features or improvements. This review only shrinks.

## Output format — use exactly these five sections

### 1. Keep (minimal in-phase core)
### 2. Cut or defer (with target phase and delete-vs-isolate decision)
### 3. Shrink (oversized in-phase items and their smaller versions)
### 4. Risk of cutting (anything whose removal has side effects, and how to
     handle them)
### 5. Corrective prompt
Write ONE complete, paste-ready prompt for {IMPLEMENTATION_MODEL} (following
the CODEX_REFACTOR or CODEX_IMPLEMENTATION template structure, including
exact Files to create/modify, Acceptance criteria, related verification:
{RELATED_TEST_COMMAND}, full suite: {FULL_TEST_COMMAND}, Non-goals, Do not do,
Final response format) that removes/isolates everything in
section 2 and shrinks section 3 — and does nothing else. No unfilled
variables.
```

---

## Result review checklist

- [ ] Every out-of-phase element is named with a delete-vs-isolate decision
- [ ] No new features or "improvements" were proposed
- [ ] The corrective prompt only removes/shrinks; it adds nothing
- [ ] The corrective prompt is paste-ready with no unfilled variables
- [ ] After the corrective prompt runs, re-check with [SCOPE_CONTROL_RUBRIC](../rubrics/SCOPE_CONTROL_RUBRIC.md)
