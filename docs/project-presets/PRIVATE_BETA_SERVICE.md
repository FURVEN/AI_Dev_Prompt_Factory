# PRIVATE_BETA_SERVICE.md

Project preset for taking a working prototype to a **small private beta service**: a handful of real invited users, real data, minimal operations burden. NOT an enterprise product, NOT a public launch.

> **Archetype only.** Copy this file into the concrete prototype repository and resolve every identity, data, command, and deployment decision before use.

## Variable values

| Variable | Value |
|---|---|
| `{PROJECT_NAME}` | (your service name) |
| `{PROJECT_TYPE}` | Private beta service (small, invited user group) |
| `{IMPLEMENTATION_MODEL}` | Codex (or equivalent coding model) |
| `{REVIEW_MODEL}` | Claude Fable / Claude Code |
| `{TECH_STACK}` | Whatever the prototype uses, plus the minimum for real users: simple auth, one managed DB, one storage location, basic usage tracking. |
| `{RELATED_TEST_COMMAND}` | The concrete project's smallest user-scope/auth/persistence test command |
| `{FULL_TEST_COMMAND}` | `python -m pytest -v` (replace `python` with the exact approval-time interpreter path, or use the project's exact established runner) |
| `{DOCS_VALIDATION_COMMAND}` | The concrete project's trusted documentation validation command, or explicit manual review |

## Suggested phase roadmap

| Phase | Scope |
|---|---|
| Phase 1a | Auth (simplest workable: invite tokens or a managed auth provider), user-scoped data |
| Phase 1b | Persistent storage (managed DB + object storage), migrations |
| Phase 1c | Usage tracking and hard usage limits per user |
| Phase 1d | Deployment to one small environment; backup story; beta invite flow |

Each sub-phase is its own ticket batch. The prototype's core logic is not rewritten — it is wrapped.

## `{ARCHITECTURE_CONTEXT}`

- The prototype's service layer stays intact; beta concerns (auth, persistence, quotas) attach at the edges.
- Every user-facing operation is user-scoped: no user can see another's data.
- Usage limits are enforced in code, not just documented — beta users can generate real cost.
- One deployment environment, one region, no autoscaling. Scale problems are good problems for later.
- Operational database access follows one documented least-privilege runbook. The default operator path and identity are read-only.

## `{CONSTRAINTS}`

```text
- Invite tokens expire, are single-use, and are stored only as hashes.
- Sessions use secure, HTTP-only, same-site cookies; state-changing browser requests include CSRF protection where applicable.
- Every object lookup enforces user ownership and has a negative cross-user access test.
- Operational database access uses the documented runbook, a named operator, and a least-privilege identity; read-only is the default.
- Every database write requires a reviewed transaction or versioned script, explicit approval for that operation, a current backup or restore point, and a documented rollback procedure.
- Define retention, deletion, backup, and restore responsibilities before inviting the first user.
```

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not add multi-tenant abstractions, orgs/teams, or role hierarchies.
- Do not add Kubernetes, microservices, or message queues.
- Do not add payment/billing features.
- Do not build an admin dashboard or use ad hoc database writes for beta operations; use the documented read-only-first operations runbook.
- Do not execute an operational database write without the reviewed transaction/script, explicit approval, backup/restore-point reference, and rollback procedure required above.
- Do not rewrite prototype core logic while adding beta infrastructure.
```

## `{KNOWN_RISKS}`

- Real user data now exists: retention, deletion on request, and backup must be answered before the first invite.
- Uncontrolled cost: any per-use external API call needs a hard per-user cap from day one.
- Secrets management moves from ".env on a laptop" to the deployment environment.
- Beta feedback pressure will push scope; every user request goes through the ticket process, not straight to implementation.

## Security review context to concretize

- `{DATA_CLASSIFICATION}`: identify account data, user content, credentials/tokens, logs, backups, analytics, and deletion/export artifacts.
- `{TRUST_BOUNDARIES}`: invited user/browser → app/session → user-scoped service → managed DB/object storage/external API → operations/backup.
- `{DEPLOYMENT_CONTEXT}`: one approved environment/region with exact public endpoints, proxy, managed services, and operations access.
- `{APPROVED_CONTROLS}`: expiring one-time invites, secure sessions/CSRF where applicable, ownership checks and negative tests, rate/usage limits, retention/deletion, backup/restore, managed secrets, and a documented read-only-first database operations runbook. Database writes additionally require a reviewed transaction/script, explicit approval, a backup/restore point, and rollback.
- `{KNOWN_EXCEPTIONS}`: none by archetype. Every concrete beta exception requires a designated human approver, actual explicit decision, narrow affected data/user scope, compensating controls, and an address-by date/phase/event.

## `{QA_CHECKLIST}` additions

- A new invited user can sign in and complete the core flow end-to-end.
- One user cannot access another user's data (tested, not assumed).
- Usage limits trigger correctly and are user-visible.
- Data backup exists and a restore has been exercised once.
- Secrets exist only in the deployment environment; repo and logs are clean.
- The operations runbook names the least-privilege identities, approved access path, and owner; its default procedure is read-only.
- Any sampled database write record includes the reviewed transaction/script, explicit approval, backup or restore-point reference, and rollback result.
