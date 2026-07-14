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
| `{FULL_TEST_COMMAND}` | `pytest -v` (or the project's established complete suite) |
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

## `{CONSTRAINTS}`

```text
- Invite tokens expire, are single-use, and are stored only as hashes.
- Sessions use secure, HTTP-only, same-site cookies; state-changing browser requests include CSRF protection where applicable.
- Every object lookup enforces user ownership and has a negative cross-user access test.
- Operational access uses least privilege; direct database work is limited to an approved managed console or reviewed, auditable query.
- Define retention, deletion, backup, and restore responsibilities before inviting the first user.
```

## `{DO_NOT_DO}` — standing prohibitions (adjust per project)

```text
- Do not add multi-tenant abstractions, orgs/teams, or role hierarchies.
- Do not add Kubernetes, microservices, or message queues.
- Do not add payment/billing features.
- Do not build an admin dashboard; use direct DB queries for beta ops.
- Do not rewrite prototype core logic while adding beta infrastructure.
```

## `{KNOWN_RISKS}`

- Real user data now exists: retention, deletion on request, and backup must be answered before the first invite.
- Uncontrolled cost: any per-use external API call needs a hard per-user cap from day one.
- Secrets management moves from ".env on a laptop" to the deployment environment.
- Beta feedback pressure will push scope; every user request goes through the ticket process, not straight to implementation.

## `{QA_CHECKLIST}` additions

- A new invited user can sign in and complete the core flow end-to-end.
- One user cannot access another user's data (tested, not assumed).
- Usage limits trigger correctly and are user-visible.
- Data backup exists and a restore has been exercised once.
- Secrets exist only in the deployment environment; repo and logs are clean.
