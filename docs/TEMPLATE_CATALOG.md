# Template Catalog

Use this catalog to select a template, its primary quality gate, and a filled example. Examples demonstrate prompt shape; copy project facts from your own reviewed preset and ticket.

| Workflow stage | Template | Target role | Primary rubric(s) | Filled example |
|---|---|---|---|---|
| Intake | [`PROJECT_INTAKE_PROMPT.md`](templates/PROJECT_INTAKE_PROMPT.md) | Review | [`PLANNING_RUBRIC.md`](rubrics/PLANNING_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`PROJECT_INTAKE_EXAMPLE.md`](examples/PROJECT_INTAKE_EXAMPLE.md) |
| Phase planning | [`TICKET_DECOMPOSITION_PROMPT.md`](templates/TICKET_DECOMPOSITION_PROMPT.md) | Review | [`PLANNING_RUBRIC.md`](rubrics/PLANNING_RUBRIC.md), [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md) | [`TICKET_DECOMPOSITION_EXAMPLE.md`](examples/TICKET_DECOMPOSITION_EXAMPLE.md) |
| Implementation | [`CODEX_IMPLEMENTATION_PROMPT.md`](templates/CODEX_IMPLEMENTATION_PROMPT.md) | Implementation | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`T0_PROJECT_SCAFFOLD_EXAMPLE.md`](examples/T0_PROJECT_SCAFFOLD_EXAMPLE.md) |
| Dependency | [`DEPENDENCY_CHANGE_PROMPT.md`](templates/DEPENDENCY_CHANGE_PROMPT.md) | Implementation | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`DEPENDENCY_CHANGE_EXAMPLE.md`](examples/DEPENDENCY_CHANGE_EXAMPLE.md) |
| Bugfix | [`CODEX_BUGFIX_PROMPT.md`](templates/CODEX_BUGFIX_PROMPT.md) | Implementation | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`BUGFIX_EXAMPLE.md`](examples/BUGFIX_EXAMPLE.md) |
| Focused tests | [`CODEX_TEST_PROMPT.md`](templates/CODEX_TEST_PROMPT.md) | Implementation | [`TESTING_RUBRIC.md`](rubrics/TESTING_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`CODEX_TEST_EXAMPLE.md`](examples/CODEX_TEST_EXAMPLE.md) |
| Refactor | [`CODEX_REFACTOR_PROMPT.md`](templates/CODEX_REFACTOR_PROMPT.md) | Implementation | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md), [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`CODEX_REFACTOR_EXAMPLE.md`](examples/CODEX_REFACTOR_EXAMPLE.md) |
| Diff review | [`CODE_REVIEW_PROMPT.md`](templates/CODE_REVIEW_PROMPT.md) | Review | [`CODE_REVIEW_RUBRIC.md`](rubrics/CODE_REVIEW_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`CODE_REVIEW_EXAMPLE.md`](examples/CODE_REVIEW_EXAMPLE.md) |
| Security review | [`SECURITY_REVIEW_PROMPT.md`](templates/SECURITY_REVIEW_PROMPT.md) | Review | [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`SECURITY_REVIEW_EXAMPLE.md`](examples/SECURITY_REVIEW_EXAMPLE.md) |
| Design review | [`CLAUDE_DESIGN_REVIEW_PROMPT.md`](templates/CLAUDE_DESIGN_REVIEW_PROMPT.md) | Review | [`PLANNING_RUBRIC.md`](rubrics/PLANNING_RUBRIC.md), [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md) | [`DESIGN_REVIEW_EXAMPLE.md`](examples/DESIGN_REVIEW_EXAMPLE.md) |
| Scope correction | [`CLAUDE_SCOPE_REDUCTION_PROMPT.md`](templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md) | Review | [`SCOPE_CONTROL_RUBRIC.md`](rubrics/SCOPE_CONTROL_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`SCOPE_REDUCTION_EXAMPLE.md`](examples/SCOPE_REDUCTION_EXAMPLE.md) |
| README alignment | [`README_POLISH_PROMPT.md`](templates/README_POLISH_PROMPT.md) | Implementation | [`IMPLEMENTATION_RUBRIC.md`](rubrics/IMPLEMENTATION_RUBRIC.md), [`FINAL_QA_RUBRIC.md`](rubrics/FINAL_QA_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`README_POLISH_EXAMPLE.md`](examples/README_POLISH_EXAMPLE.md) |
| Phase close | [`FINAL_QA_PROMPT.md`](templates/FINAL_QA_PROMPT.md) | Review | [`FINAL_QA_RUBRIC.md`](rubrics/FINAL_QA_RUBRIC.md), [`SECURITY_RUBRIC.md`](rubrics/SECURITY_RUBRIC.md) | [`FINAL_QA_EXAMPLE.md`](examples/FINAL_QA_EXAMPLE.md) |

## Selection rules

- If two rows seem applicable because the work has two independent goals, create two tickets.
- A dependency change is never hidden inside an implementation, bugfix, test, or
  refactor ticket. Add/Update precedes consumer work; consumer removal precedes a
  manifest/lock-only Remove; Lock-only preserves manifest intent.
- Code review checks one delivered ticket diff; design review checks architecture/plan direction; final QA closes an entire phase.
- Security review is added when a trust boundary changes. It does not replace the primary task template.
- Every review-generated execution prompt remains an unapproved proposal with
  pending trusted provisioning. A trusted orchestrator renders the core template
  after provisioning; a designated human approves the exact content and external
  record. Missing/mismatched revisions, workspace/full SHA, scope, or expiry
  withhold the prompt.
