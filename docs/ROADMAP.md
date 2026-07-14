# Product Roadmap

This roadmap evolves the Prompt Factory as a **Markdown prompt library**. It does not authorize building any of the example applications inside this repository.

## Delivery status

| Phase | Status | Scope | Exit criteria |
|---|---|---|---|
| Phase 0 — Contract baseline | Implemented | Normalize the preset schema, variable registry, file-scope rules, verification commands, and QA handoff contract | Every core template has enough inputs to produce a bounded, paste-ready prompt; generic presets are clearly marked as archetypes |
| Phase 1 — Planning loop | Planned | Add project intake, phase planning, and ticket decomposition templates with worked examples | A rough project idea can become a filled preset and an ordered list of one-goal tickets without inventing requirements |
| Phase 2 — Safe delivery loop | Planned | Add prompt-safety, dependency-change, security-review, and code-review guidance | Untrusted repository content is treated as data; secrets, commands, paths, dependencies, and diffs have explicit gates |
| Phase 3 — Repository validation | Recommended | Add an opt-in validator for links, template variables, required sections, and unfilled placeholders in examples | CI can detect broken documentation contracts without turning the repository into an application |
| Phase 4 — Structured generation | Optional decision | Consider a small local CLI that renders prompts from structured preset/ticket data | Proceed only after the manual Markdown workflow is stable and users demonstrate a real need |

## Phase boundaries

- Phases 0–2 are documentation work and stay within the repository's current purpose.
- Phase 3 may add repository-quality tooling, but not target-application code.
- Phase 4 changes the product from a document library to a software tool. It requires an explicit product decision and its own design review.
- Example projects, including AI Receipt-to-Voucher Automation, belong in separate repositories if they are ever implemented.

## Recommended Phase 3 checks

1. Resolve every relative Markdown link.
2. Compare each template's declared variable list with placeholders used in its copy block.
3. Reject unfilled placeholders in files under `docs/examples/`.
4. Verify that implementation-oriented templates contain phase, goal, exact files, acceptance criteria, verification commands, non-goals, prohibitions, and final response format.
5. Run a secret-pattern scan and `git diff --check` before publishing.

Phase 3 is deliberately not implemented yet: the repository rules currently limit changes to Markdown unless software tooling is explicitly requested.
