# RPA_AUTOMATION.md

Project preset for an **RPA-adjacent automation tool**: software that automates workflows across existing systems (desktop apps, web UIs, spreadsheets, legacy systems) — typically bridging systems that lack APIs.

> **Archetype only.** Copy and concretize this preset before use. A ticket alone is not authorization to access a live system.

## Variable values

| Variable | Value |
|---|---|
| `{PROJECT_NAME}` | (your automation name) |
| `{PROJECT_TYPE}` | RPA-adjacent workflow automation |
| `{IMPLEMENTATION_MODEL}` | Codex (or equivalent coding model) |
| `{REVIEW_MODEL}` | Claude Fable / Claude Code |
| `{TECH_STACK}` | Python; automation libraries chosen per target (e.g. openpyxl for Excel, playwright/selenium for web, pywinauto for desktop); pytest. |
| `{RELATED_TEST_COMMAND}` | `pytest {exact_test_path} -v` against mocks/fixtures |
| `{FULL_TEST_COMMAND}` | `pytest -v` (must run without the target system present) |
| `{DOCS_VALIDATION_COMMAND}` | Manual review unless the concrete project defines a trusted command |

## Suggested phase roadmap

| Phase | Scope |
|---|---|
| Phase 0 | Workflow logic against mock/recorded system responses; no live system access |
| Phase 1 | Live single-system runs, attended, with checkpoints and rollback notes |
| Phase 2 | Unattended runs, scheduling, alerting |
| Phase 3 | ERP/enterprise system integration, if ever in scope |

## `{ARCHITECTURE_CONTEXT}`

- Strictly separate **workflow logic** (decisions, transformations, validation) from **system drivers** (the code that touches the UI/app). Drivers are swappable with mocks.
- Every step is idempotent or checkpointed: a re-run after failure must not double-process items.
- Human-visible audit trail: what was read, what was written, what was skipped and why.
- Live-system access is opt-in per run; the default mode is simulation against mocks/fixtures.

## `{CONSTRAINTS}`

```text
- A live run requires an approved environment allowlist, a human confirmation for that run, and a least-privilege account.
- Define a kill switch, recovery checkpoint, and maximum item count before enabling writes.
- Store credentials in the platform/OS secret store; never place them in prompts, logs, screenshots, or tracked files.
- Mask sensitive screen and audit-log content, and keep simulation tests independent of the target system.
```

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not touch live/production systems unless the ticket, environment allowlist, and run-time human approval all authorize it.
- Do not implement ERP/SAP integration before its phase.
- Do not store credentials in code or config files; env vars only.
- Do not add unattended/scheduled execution before its phase.
- Keep the mock driver working; all tests run without the target system.
```

## `{KNOWN_RISKS}`

- Writes to systems of record are hard to undo — checkpointing and dry-run are mandatory design features, not nice-to-haves.
- UI automation is brittle: selectors/coordinates break on updates; failures must halt safely, not continue blindly.
- Credential handling for target systems.
- Compliance: automating a system may be restricted by its terms of use — record the assumption in the ticket.

## `{QA_CHECKLIST}` additions

- Full workflow runs in simulation mode without the target system.
- Failure mid-run leaves the system in a recoverable, documented state.
- Audit log records every read/write/skip decision.
- Credentials come from environment only; nothing sensitive in the repo.
