# PYTHON_AUTOMATION.md

Project preset for a **Python automation tool**: a script or small CLI that automates a repeatable task (file processing, data transformation, report generation, API-to-API glue).

> **Archetype only.** Copy and concretize this preset before use; `(your tool name)` and command sentinels are not paste-ready values.

## Variable values

| Variable | Value |
|---|---|
| `{PROJECT_NAME}` | (your tool name) |
| `{PROJECT_TYPE}` | Python automation tool / CLI |
| `{IMPLEMENTATION_MODEL}` | Codex (or equivalent coding model) |
| `{REVIEW_MODEL}` | Claude Fable / Claude Code |
| `{TECH_STACK}` | Python, stdlib-first; pytest. Add third-party packages only with justification (e.g. openpyxl for Excel, requests/httpx for APIs). |
| `{RELATED_TEST_COMMAND}` | `pytest {exact_test_path} -v` |
| `{FULL_TEST_COMMAND}` | `pytest -v` |
| `{DOCS_VALIDATION_COMMAND}` | Manual review unless the concrete project defines a trusted command |

## Suggested phase roadmap

| Phase | Scope |
|---|---|
| Phase 0 | Core transformation logic, runnable on sample/local files, dry-run mode |
| Phase 1 | Real data sources, error handling/retries, logging, scheduling hooks |
| Phase 2 | Packaging, distribution, or service-ification if actually needed |

## `{ARCHITECTURE_CONTEXT}`

- Separate pure transformation logic from I/O (files, network, environment) so logic is testable without side effects.
- A single, clear entry point (`main()` / CLI command) with arguments over hardcoded paths.
- Destructive operations (moving/deleting/overwriting files, writing to external systems) require an explicit flag; default is dry-run or read-only.
- Deterministic behavior: same input, same output — no hidden state.

## `{CONSTRAINTS}`

```text
- Resolve every input/output path under an explicitly approved root; reject traversal and symlink escape.
- Use atomic writes and refuse overwrite unless the run explicitly opts in.
- Keep the default mode read-only or dry-run when external state can change.
- Prefer the standard library; approve and review every added package separately.
```

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not add a web framework or GUI.
- Do not add a database; use files unless the roadmap says otherwise.
- Do not add scheduling/daemon behavior before its phase.
- Do not perform destructive file operations without an explicit flag.
- Do not add new dependencies without listing them in your response.
```

## `{KNOWN_RISKS}`

- Destructive operations on user data — dry-run must be the default.
- Silent failures in unattended runs — failures must be loud and logged.
- Hardcoded paths/credentials that break on another machine.
- Scope creep from "script" to "platform" without a decision.

## `{QA_CHECKLIST}` additions

- Runs end-to-end on sample data with a single documented command.
- Dry-run mode exists and is the default for destructive operations.
- Failure cases (missing input, malformed data, permission errors) are tested and produce clear messages.
- README documents inputs, outputs, flags, and limitations honestly.
