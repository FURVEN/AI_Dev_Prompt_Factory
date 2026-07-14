# FINAL_QA_PROMPT.md

Template for asking a review model to perform the **final QA review** before a milestone: publishing a portfolio project, opening a beta, or closing a phase.

## When to use

- All tickets for the phase are closed and the test suite passes. If it's red, BUGFIX first.
- The QA output's "final fix prompt" must be complete; after fixes are applied, **re-run this QA**. QA → fix → QA is one cycle; repeat until clean.

## Variables

`{PROJECT_NAME}` `{PROJECT_TYPE}` `{PHASE}` `{QA_TARGET}` `{QA_CHECKLIST}` `{CONSTRAINTS}` `{IMPLEMENTATION_MODEL}` `{TEST_COMMAND}`

`{QA_TARGET}`: file tree, README, test output, run logs — or repository access. `{QA_CHECKLIST}`: the phase-appropriate checklist, built from the project preset plus [../rubrics/FINAL_QA_RUBRIC.md](../rubrics/FINAL_QA_RUBRIC.md).

---

## Template (copy the block, fill every variable, paste into the review model)

```markdown
# Final QA Prompt

You are performing the final QA review of {PROJECT_NAME}, a {PROJECT_TYPE}.
Judge it against standards appropriate to its actual scale and phase — not
enterprise-production standards — but do not let overstatement pass.

Standing constraints:
{CONSTRAINTS}

## Phase under review

{PHASE}

## Materials

{QA_TARGET}

(If you have repository access, inspect the actual files instead of trusting
summaries.)

## Checklist — evaluate EVERY item and mark it Pass / Needs fix / Risk

{QA_CHECKLIST}

(The checklist must cover at least these areas; the preset supplies the
project-specific items:

1. Runs — the project starts and its primary flow works as documented.
2. Tests — the suite passes; core modules are covered; failure cases exist,
   not only happy paths.
3. Extensibility — the next phase can be added without rewriting core logic,
   but is NOT implemented now.
4. Security & cost — no secrets hardcoded; sensitive data not over-logged or
   over-retained; no unbounded cost path.
5. Presentation — README is accurate; nothing overstates implemented scope.)

## Output format — use exactly these four sections

### Pass
Items that pass, one line each.

### Needs fix
Items that fail but are fixable now. For each: what is wrong, where
(file/section), and the concrete fix.

### Risk
Items acceptable for now but carrying risk for the next phase or for
credibility. State the risk and when it must be addressed.

### Final fix prompt
Write ONE complete, paste-ready prompt for {IMPLEMENTATION_MODEL} (following
the project's implementation/bugfix template structure, including Files to
modify, Acceptance criteria, Test command: {TEST_COMMAND}, Do not do, Final
response format) that fixes ALL items under "Needs fix" and nothing else.
If nothing needs fixing, state "QA clean — no fix prompt needed."
```

---

## Result review checklist

- [ ] Every checklist item received a Pass / Needs fix / Risk verdict — none skipped
- [ ] Each "Needs fix" item has a location and a concrete fix
- [ ] The final fix prompt covers only "Needs fix" items and adds no features
- [ ] After fixes, this QA was re-run — repeat until the verdict is clean
