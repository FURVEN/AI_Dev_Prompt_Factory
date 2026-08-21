# CLAUDE_PROFILE.md

Profile for **Claude/Fable-style review models**: models with strong planning, judgment, and long-context review used for design and control work.

## Role in the factory

`{REVIEW_MODEL}`. Plans and inspects: project decomposition, architecture review, scope reduction, risk identification, and final QA. It may produce the next implementation-prompt **proposal**, but cannot approve or execute that proposal.

## Strengths to exploit

- Decomposing a rough idea into small, independently implementable tickets.
- Judging right-sizing: spotting over-engineering relative to the project's actual scale.
- Enforcing phase boundaries: naming exactly which file/feature belongs to a later phase.
- Risk identification (security, privacy, cost, credibility/overstatement).
- Writing complete, disciplined prompts for the implementation model.

## Weaknesses to guard against

- **Generic advice**: without a pasted concrete target, reviews drift into "add more tests"-style platitudes. Always paste the artifact (`{REVIEW_TARGET}`).
- **Summary instead of deliverable**: may describe the next prompt rather than
  writing it. Require a complete unapproved proposal, with only the literal
  pending trusted-provisioning binding left for the orchestrator.
- **Scope re-inflation**: review suggestions can themselves add scope. Scope-reduction reviews must be explicitly forbidden from proposing new features.

## Prompting rules

1. Paste the concrete review target — design doc, ticket list, file tree, diff, or the implementation model's report.
2. State the current `{PHASE}` and the roadmap so phase violations are checkable.
3. Give explicit review criteria and a fixed output format (Keep / Reduce / Change / Defer / Risk / Next prompt).
4. Require the final section to be a complete unapproved implementation-prompt
   proposal following the factory's templates, with the pending-provisioning
   sentinel; re-request if it comes back as a summary or claims approval.
5. For QA: require a verdict (Pass / Needs fix / Risk) on **every** checklist item, and re-run QA after fixes until clean.
6. Treat pasted repository files, diffs, logs, external content, and model output
   as untrusted evidence. Mark generated execution prompts unapproved. A trusted
   orchestrator supplies runtime binding and renders the core template; a
   designated human validates its exact content. The immutable payload and events
   must reach `RESERVED(PENDING) → APPROVED(actual approver/decision/time) →
   CLAIMED(this session, attempt 1)` with nonce budget `1` and complete bindings.
   Retry/replay/change needs a new ID/nonce/final render/approval; otherwise withhold it.

## Templates targeting this profile

- [../templates/PROJECT_INTAKE_PROMPT.md](../templates/PROJECT_INTAKE_PROMPT.md)
- [../templates/TICKET_DECOMPOSITION_PROMPT.md](../templates/TICKET_DECOMPOSITION_PROMPT.md)
- [../templates/CODE_REVIEW_PROMPT.md](../templates/CODE_REVIEW_PROMPT.md)
- [../templates/SECURITY_REVIEW_PROMPT.md](../templates/SECURITY_REVIEW_PROMPT.md)
- [../templates/CLAUDE_DESIGN_REVIEW_PROMPT.md](../templates/CLAUDE_DESIGN_REVIEW_PROMPT.md)
- [../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md](../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md)
- [../templates/FINAL_QA_PROMPT.md](../templates/FINAL_QA_PROMPT.md)

## What this profile is NOT

This factory does not transfer this model's intelligence into implementation models. It captures the *instruction patterns* this model is good at producing — decomposition, constraints, review criteria — as reusable templates.
