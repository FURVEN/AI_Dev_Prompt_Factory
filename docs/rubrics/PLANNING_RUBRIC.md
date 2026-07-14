# PLANNING_RUBRIC.md

Criteria for judging project intake, concrete presets, phase plans, and ticket decomposition before implementation begins.

## A. Intake and preset quality

| Check | Pass condition |
|---|---|
| Source fidelity | Confirmed facts trace to supplied idea, decision, constraint, or evidence |
| Unknown handling | Blocking unknowns are asked; non-blocking defaults are labeled assumptions |
| Question discipline | At most five questions, each capable of changing scope, safety, data handling, or architecture |
| Concrete identity | Project name, type, intended users, scale, and model roles are concrete |
| Phase boundary | Phase 0 has one coherent user outcome, explicit defer list, and observable exit criteria |
| Preset completeness | Architecture, constraints, commands, prohibitions, risks, QA additions, data classification, trust boundaries, deployment context, controls, and exceptions are present |
| No fabrication | Unknown commands, paths, dependencies, capabilities, and metrics are not invented |
| Ready state | `READY` appears only when no unresolved decision can change Phase 0 |

## B. Ticket-plan quality

| Check | Pass condition |
|---|---|
| Exit-criterion coverage | Every ticket maps to a phase exit criterion; every criterion has enough tickets |
| One goal | No ticket combines independent implementation, bugfix, test-only, refactor, dependency, or docs work |
| Exact files | Paths are repository-relative, supported by the file map, and no “whatever files” escape exists |
| Minimal dependencies | Graph is acyclic and every edge reflects a consumed artifact or required behavior |
| Verifiable completion | Acceptance criteria and related/full commands make completion observable |
| Phase discipline | No later-phase infrastructure, speculative abstraction, or unrelated cleanup |
| Honest blocking | Unknown architecture decisions or file paths block planning rather than trigger invention |
| First prompt alignment | The full first prompt matches the table, preset, and phase and has no unresolved placeholders |

## C. Failure signals

- The plan begins with broad scaffolding and many empty “future” modules.
- Phase 0 needs several unrelated user outcomes to be described.
- A generic archetype sentinel appears in a supposedly concrete preset.
- Ticket file lists grow while writing the prompt, or paths were guessed.
- Tests, documentation, refactoring, dependencies, and behavior are bundled “for convenience.”
- A roadmap item is treated as an approved current feature.
- Review output includes application code or executes repository commands.

## Verdicts

- **Ready** — preset and ticket plan pass all applicable checks.
- **Needs decisions** — one or more blocking product, safety, data, or architecture choices remain.
- **Needs decomposition** — phase is valid but tickets are too broad, entangled, or unverifiable.
- **Wrong phase** — proposed work does not serve the current phase exit criteria.
