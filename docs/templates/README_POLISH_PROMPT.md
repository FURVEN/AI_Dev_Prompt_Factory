# README_POLISH_PROMPT.md

Template for asking an implementation model to **rewrite or polish a README** so it matches reality.

## When to use

- The README has drifted from the actual code after several tickets.
- Final README pass before publishing/sharing (follow with [FINAL_QA_PROMPT.md](./FINAL_QA_PROMPT.md)).

## Core principle

A README must satisfy two things at once:

1. **Message**: the project's story (`{KEY_MESSAGES}`) comes through clearly.
2. **Honesty**: the boundary between Implemented and Planned is explicit in every section. Overstatement destroys credibility.

## Variables

`{PROJECT_NAME}` `{PROJECT_TYPE}` `{PHASE}` `{CURRENT_STATE}` `{RUN_COMMANDS}` `{KEY_MESSAGES}` `{README_STRUCTURE}` `{DO_NOT_DO}`

`{CURRENT_STATE}`: what really exists (implemented vs stub vs planned). `{RUN_COMMANDS}`: install/run/test commands that actually work. `{KEY_MESSAGES}`: the 3–6 points the README must convey. `{README_STRUCTURE}`: required section order.

---

## Template (copy the block, fill every variable, paste into the implementation model)

```markdown
# README Polish Prompt

## Project / phase

{PROJECT_NAME} ({PROJECT_TYPE}) — {PHASE}

## Goal

Rewrite README.md so it accurately presents {PROJECT_NAME} without
overstating what is implemented.

## Current actual state of the project

{CURRENT_STATE}

(The README must not claim more than this.)

## Actual run commands

{RUN_COMMANDS}

(The README's instructions must match these exactly.)

## Files to create or modify

- README.md only. Do not change any code, tests, or config files.

## Key messages the README must convey

{KEY_MESSAGES}

## Required structure

{README_STRUCTURE}

(Default:
1. Project title + one-line pitch
2. What it does today — clearly labeled "Implemented"
3. Architecture overview
4. How to run locally — matching the actual commands above
5. Roadmap — clearly labeled "Planned"
6. What this project demonstrates)

## Do not do

- Do not claim any unimplemented capability as existing. Planned items are
  labeled "Planned" in every section where they appear.
- Do not invent features, screenshots, metrics, benchmarks, or user numbers.
- Do not blur the Implemented / Planned boundary anywhere.
- Do not change any file other than README.md.

{DO_NOT_DO}

## Final response format

1. Changed files
2. Summary of changes
3. Claims you deliberately did NOT make (overstatement guard)
4. Any mismatch between README and actual code that editing README alone
   could not resolve
5. Next recommended ticket
```

---

## Result review checklist

- [ ] Every capability statement is either true of the current code or explicitly marked Planned
- [ ] Run instructions match commands that actually work
- [ ] No sentence reads as if a planned feature already exists
- [ ] The key messages are visible from the title + pitch + first section
- [ ] No file other than README.md changed
