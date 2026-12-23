# Phase 1A Engineering Specification v2.5 (Corrected)

> **DRAFT NOT APPROVED — awaiting explicit review and approval by both founders**
>
> No code, migrations, implementation, commit, or push is authorized by this document. Approval, if later given, approves **the Phase 1A scope and specification only** — not the complete architecture, not a complete ERP, not sale, and not country compliance.
>
> **Date:** 2026-12-23 · **Basis:** v2.4 specification package corrected by the v2.4.1 technical correction review. Every v2.4.1 finding is mapped in `V2.5_TRACEABILITY_MATRIX.md`. Decisions requiring founder approval remain open in `V2.5_OPEN_DECISIONS_REGISTER.md`; none is decided here on the founders' behalf.
>
> Companion documents: `PHASE_1A_API_CONTRACTS_v2.5.md`, `PHASE_1A_SECURITY_OPERATIONS_v2.5.md`, `V2.5_TRACEABILITY_MATRIX.md`, `V2.5_OPEN_DECISIONS_REGISTER.md`.

**Reading rule:** every "must" below is a proposed specification that becomes binding only upon founder approval. Every numeric value marked "proposed design value" is neither a contractual promise nor an SLA. No claim of isolation, recovery, or compliance is made before an implemented, passing test.

## 1. Closed Phase 1A scope

Phase 1A builds **the multi-tenant SaaS foundation only**: controlled provisioning, identity/membership/RBAC, tenant/company/branch context, PostgreSQL RLS isolation, audit, idempotency, outbox and jobs, isolated files, settings, enforceable basic entitlements/limits, read-only break-glass support, verifiable tenant export, exercised full-platform backup/restore, monitoring, and CI gates.

**Explicitly not in Phase 1A:** accounting, inventory, sales, purchasing, POS, business master data (partner/product), business reports, subscription billing, payment gateway, open self-registration (Phase 1B/later), Yemen/Saudi compliance, public API and API keys, cache, search, import, document numbering, on-premise, offline POS, dedicated tenant database, tenant-specific PITR. Anything outside the inventory in §1.1–1.3 is out of scope; adding it requires a written scope amendment.

### 1.1 Capabilities

| # | Capability | Purpose | Owner | Depends on | Isolation requirement | Test / acceptance |
|---|---|---|---|---|---|---|
| C01 | Controlled tenant provisioning | Create Tenant + first Company + HQ Branch + template roles + owner by invitation, atomically and idempotently | platform.tenancy | identity, RBAC, audit | No half-created tenant; replay does not duplicate | Replay, mid-failure, concurrency; §9 |
| C02 | Companies and branches | Company = future accounting boundary; Branch = dimension and optional scope | platform.tenancy | limits C11 | TC composite keys | Cross-limit creation, other-company branch fails |
| C03 | Global identity and sessions | Login/logout/recovery/invitations/revocation | platform.identity | mail via outbox | One context per session | §4 |
| C04 | Membership and company/branch scopes | User × Tenant, explicit allowed companies/branches | platform.identity | RBAC | Absent row ≠ all | Context switch, disabled membership |
| C05 | Platform/tenant RBAC | Copied template roles, closed Phase 1A permission catalogue | platform.rbac | audit | No global role inside a tenant | Negative test per write route |
| C06 | Context and RLS | Server-side TenantContext, transaction-local DB context | kernel + platform | PostgreSQL | §5 in full, incl. threat model §5.6 | Isolation matrix §9 |
| C07 | Append-only audit | Who did what, when, in which scope, masked | platform.audit | — | Tenant and platform audit separate | Update/delete as app role fails |
| C08 | Idempotency | Prevent duplicate create/provision/export/grant | platform.idempotency | — | Scoped tenant+company+operation | Same key/payload, different payload |
| C09 | Outbox and jobs | Invitation/recovery mail, export, session cleanup, support notice | platform.jobs | identity/export | Explicit context in payload | Missing/foreign context injection |
| C10 | Isolated files | Generic tenant/company attachment and export file, controlled download | platform.files | object storage | Tenant-prefixed key, check at download | Expired link, revoked membership, hostile type |
| C11 | Basic entitlement/limit | Check interface; operator-set user/company/branch limits | platform.entitlement | tenancy | Server-enforced under lock | Two concurrent creates at limit |
| C12 | Tenant/company settings | Code-registered keys with validated values | platform.settings | RBAC | T and TC settings separate | Unregistered key, wrong-typed value |
| C13 | Break-glass support | Read-only support with approval, time limit, visible trace | platform.support | identity/RBAC/audit | Normal tenant context, no RLS bypass | Expired, unapproved, write fails |
| C14 | Tenant export | Phase 1A data exit with formats, hashes, verification | platform.export | jobs/files | Checked at request and download | §8 |
| C15 | Platform backup/restore | Encrypted off-server backup, full restore exercise | platform.ops | keys/storage | No browsing customer content | §8 acceptance |
| C16 | Administrative tenant status | provisioning/active/suspended/cancelled/retention/deleted | platform.tenancy | audit | Behaviour per status, §4.7 | Write while suspended fails |
| C17 | Monitoring and logs | Health/errors/queue/backup/isolation denials, no business content | platform.ops | — | Pseudonymous tags, masking | Planted secret never appears |
| C18 | Minimal React UI | Login, context selection, users/roles/companies, export, separate platform console | web | API v1 | No permission enforcement in UI | E2E journeys §9 |
| C19 | CI and gates | Build/test/real RLS/inventory/secrets/vulnerabilities/licences | platform.ops | — | Unclassified table fails | Planted defect fails CI |

**Delivery order (v2.4.1 §4 correction):** the 19 capabilities are not built in one batch. Critical path: C19 → C06 → C03 → C04 → C05 → C01 → C02 → C07 → C09 (mail) → C18 minimal, plus basic C16, minimal C17, and C08 for slice create routes. This is the first vertical slice (§10). C10, C11, C12, C13, C14, C15 follow inside Phase 1A and are mandatory before real data or a pilot, but not before the isolation pattern is proven. Broad generic settings, generic files with no business document, and a full admin UI per capability may be deferred outside Phase 1A only by written scope decision, never silently.

### 1.2 Tables in scope only (closed denominator of the isolation matrix)

38 tables from the database architecture register, of which 4 are new in Phase 1A and need a register line before build. The remaining registered tables are future design, not build authorization.

| Class | Phase 1A tables |
|---|---|
| PG platform-global | `tenants` (root), `permissions`, `platform_audit_logs`, `platform_jobs`, `notification_templates`, `backup_catalog`, `restore_jobs`, `deletion_certificates` |
| ID global identity | `users`, `sessions`, `platform_admins` |
| T tenant | `companies`, `memberships`, `membership_roles`, `roles`, `role_permissions`, `tenant_entitlements`, `tenant_limits`, `tenant_lifecycle_events`, `support_access_grants`, `support_access_events`, `tenant_settings`, `data_deletion_jobs` |
| TC tenant+company | `branches`, `membership_company_scopes`, `membership_branch_scopes`, `company_settings` |
| T* explicit scope | `tenant_audit_logs`, `idempotency_keys`, `outbox_events`, `background_jobs`, `attachments`, `export_requests`, `notification_deliveries` |
| New in 1A, register line required | `invitations` (T), `password_reset_tokens` (ID), `login_attempts` (ID/PG restricted), `mfa_factors` (ID — **mandatory table, not conditional**: MFA is mandatory for Platform Admin before production, §4.6; tenant MFA scope is a founder decision) |

Explicitly deferred from the register: `plans`, `plan_*`, `subscriptions`, `subscription_periods`, `usage_*`, `platform_billing_*`, `number_sequences`, `import_*`, `api_keys`, `refresh_tokens` (no refresh token in the proposed session model, §4.4), and all master-data/accounting/inventory/sales/purchasing/POS/reporting tables.

> **Declared contradiction (open founder decision):** the database architecture makes subscription status the source of truth, but subscriptions arrive in Phase 1B. In Phase 1A tenant status is administrative in `tenants.status` with no subscription; at 1B an expand migration links status to the subscription and makes it derived, with no permanent dual source of truth. This requires founder approval.

### 1.3 API, job, and file surfaces in scope

- API: closed route list in `PHASE_1A_API_CONTRACTS_v2.5.md` (`/api/v1/...` tenant, `/api/v1/platform/...` platform, separate by permission and path).
- Job types only: `email.send` (invitation/recovery/support notice), `export.generate`, `export.expire`, `session.cleanup`, `support_grant.expire`, `backup.verify` (platform), `tenant.deletion_prepare` (final export and preparation only; final deletion execution is a later legal gate).
- Files: generic tenant/company attachment and export file. No business-document attachment yet.
- No cache and no search in Phase 1A: an explicit exclusion removing both from the Phase 1A matrix; introducing either later requires classification and matrix cells before build.

### 1.4 Future dependencies preserved without building

Global UUIDs, explicit context, module contracts, an `EntitlementChecker` interface, and permissions owned by the owning module keep the door open to business modules, dedicated databases, and country compliance — without building or promising any of them.

## 2. Scope approval vs architecture approval

| Approval | Includes | Does not include |
|---|---|---|
| Phase 1A specification approval (this package) | §1 inventory, API contracts, identity model §4, schema §5, marked design values | Any business module, pricing, compliance, pilot, sale |
| Complete architecture approval | The ten architecture documents with decisions merged and consistent | Not required to start Phase 1A if its scope alone is approved |
| Phase 1A implementation approval | Starting code after blocking decisions, capacity/budget, and a minimum founder agreement | Does not follow automatically from specification approval |

Proposed signing wording: "Approval of Phase 1A scope and specification v2.5 only; the complete architecture remains a DRAFT reference."

## 3. Go modular monolith, enforceably bounded

### 3.1 Shape

```text
erp/
  cmd/api/            HTTP serving only
  cmd/worker/         job execution only
  cmd/migrate/        migrations from one central register, separate migration role
  internal/
    kernel/           TenantContext, errors, Clock, UUID, Money (definition only, no financial use in 1A)
    contracts/        cross-module data contracts, no logic
    composition/      single composition root: builds and wires everything
    platform/         the only platform module in 1A
      tenancy/  identity/  rbac/  audit/  idempotency/
      jobs/     files/     export/ support/ entitlement/
      settings/ ops/       httpapi/ (handlers and middleware)
    modules/          empty in 1A; future business modules follow the same pattern
  web/                React/TypeScript
  deploy/             environments, backup, monitoring
```

Inside each platform package: `domain` (pure rules), `app` (use cases and transaction), `infra` (PostgreSQL/storage/mail), `http` where needed. A small package may start flat; the boundaries below are never relaxed.

### 3.2 Responsibilities, ownership, dependencies

| Package | Owns | Must not own | Depends on | Must not be depended on by |
|---|---|---|---|---|
| `kernel` | context, errors, clock, identifiers | any business/platform entity | standard library | — (everything depends on it) |
| `platform.tenancy` | Tenant/Company/Branch/status/provisioning | users, permissions, subscription | kernel, audit, entitlement (interface) | identity must not import its infra |
| `platform.identity` | User/Session/Invitation/Reset/MFA, Platform Admin identity | roles, companies | kernel, jobs (outbox), audit | tenancy, except via membership interface |
| `platform.rbac` | Role, permission catalogue, checks | identity, session | kernel, audit | — |
| `platform.audit` | masked audit write/read | business logic | kernel | business modules must not be imported by it |
| `platform.jobs` | outbox/job/scheduling/retry | business job logic | kernel, audit | handlers register in composition |
| `platform.files` | storage/metadata/download | business meaning of an attachment | kernel, audit, rbac (check) | — |
| `platform.export` | Phase 1A export request/generation/manifest/hashes | future business data (added by contract) | jobs, files, audit | — |
| `platform.support` | break-glass grant/event | customer data | identity, rbac, audit | — |
| `platform.entitlement` | entitlement/limit/checker | plan/price/billing (1B) | kernel, audit | tenancy calls its interface |
| `platform.settings` | key register and values | future module business values | rbac, audit | — |
| `platform.ops` | health/metrics/backup catalogue | customer content | kernel | — |
| `platform.httpapi` | context/auth/permission/rate-limit middleware, handlers | business logic, SQL | each package's `app`, kernel | domain must not know HTTP |
| `composition` | construction and wiring only | logic | everything | nothing imports it except `cmd` |
| `contracts` | DTOs and future contracts | logic, SQL | kernel | — |

### 3.3 Machine-enforceable dependency rules

1. `domain` imports only the standard library and `kernel`. `http` never imports `infra`. No package imports another package's `infra` or reads its tables; communication is via a consumer-defined interface in `app` or a `contracts` contract.
2. No dependency cycles; only `composition` knows all implementations. No mutable globals, no magic injection.
3. Enforced in CI: an architecture test reads `go list -deps` and fails on any breach of a written allow-list; a textual SQL check forbids a table name outside its owning package; a `float` check guards future financial packages. The specific lint tool is an implementation decision before first code.
4. A future business module is `internal/modules/<name>` with the same layers, owned tables and migrations, self-defined permissions, and registration in composition, the table register, and the isolation matrix **before** its first table. No module reads `platform` tables; it calls context/permission/entitlement/audit/file interfaces.
5. No microservices, internal event bus, or generic plugin/workflow engine in Phase 1A. Synchronous commands inside a transaction, plus a durable outbox for external effects.

### 3.4 Transactions, context, errors, logs

- An `app` use case owns begin/commit/rollback of exactly one PostgreSQL transaction; participants work on an opaque transaction handle and never commit or roll back alone. No transaction stays open across the network; mail/external storage happen after commit via outbox, except file upload: write the object under a temporary key, then commit metadata in a transaction; an orphan object is cleaned by a job.
- RLS context is set transaction-locally from the verified `TenantContext` (§5.4) and dies with the transaction.
- Domain errors carry stable codes (`tenant_context_missing`, `permission_denied`, `resource_not_found`, `conflict`, `limit_exceeded`, `tenant_suspended`, `validation_failed`, `idempotency_conflict`, `rate_limited`), translated to HTTP in the API contracts. User messages are Arabic; existence of another tenant's resource is never revealed (404).
- Structured JSON logs: `request_id`, pseudonymous `tenant_id` where needed, `actor_id`, operation, result, duration. Passwords, tokens, secrets, and business content are forbidden. Metrics: requests/errors/latency, queue and dead jobs, isolation denials, backups, DB connections.

### 3.5 Migrations and testing

- Numbered migrations owned by the package, one ordered central register, run only by `cmd/migrate` under the migration role. Expand/contract: compatible addition, batched backfill, removal only after proven disuse. Every new table ships in the same change with: register classification line, composite keys, RLS + FORCE, indexes, and negative tests. CI rejects an unclassified table.
- Testing: pure domain tests; integration on real PostgreSQL (RLS is never mocked); isolation/RBAC/limit/status negatives per route; architecture dependency tests; UI E2E for C01/C03/C04/C13/C14 journeys. Generated multi-tenant/company/branch test data only, never real data.
- Go/PostgreSQL versions and libraries (HTTP, data access, decimal, password hashing, storage) are pinned in a dependency/licence list with vulnerability scanning before first code; no selection is made here without approval.

## 4. Multi-tenant identity and access

### 4.1 Model

- **User:** one global identity, globally unique email (proposed; phone later by decision), one password. Disabling a membership disables neither the identity nor other memberships.
- **Tenant:** contractual root. **Company:** inside exactly one tenant. **Branch:** inside exactly one company; a dimension and optional permission scope, enforced when set (proposed; founder decision open).
- **Membership:** User × Tenant, status `invited/active/disabled`. Company/branch scopes are explicit rows or a recorded intentional `all_companies`/`all_branches`; an absent row means no access.
- **Role:** tenant-owned; system templates (`tenant_admin`, `member`, `viewer` as a proposed minimum) are copied at provisioning and then owned by the tenant. **Permission:** the closed Phase 1A code catalogue in the API contracts; no permission without an owner.
- **Platform Admin:** a separate operator account type (`platform_admins`), with its own identity lifecycle (§4.5), no customer membership, and no entry into tenant data except through a support grant.
- Minimum separation of duties (proposed; founder decision open): a tenant admin cannot grant themselves support access, cannot approve tenant deletion alone, and cannot modify audit. Financial approval amounts are future scope.

### 4.2 Tenant resolution and active context (proposed; founder decision open)

Recommendation: **membership selection after login on a single application domain** in Phase 1A, not a subdomain per tenant. Reasons: controlled registration and a small pilot; avoiding wildcard certificates and cross-domain cookies/links; context derived from a verified membership rather than a host name. A subdomain may later be added as a display hint only, accepted solely if it matches the session membership, otherwise rejected.

- The client never establishes authorization by submitting `tenant_id`/`company_id`. Any identifier in path or body is compared server-side against the session context and membership; a mismatch returns 404 with no disclosure.
- A session carries exactly one active context or none (after login, before selection). Switching tenant/company is a deliberate audited act that verifies membership, scope, and tenant status, issues a **new session**, revokes the old one, and fully reloads the UI. No token carries two contexts.
- An active branch is optional inside a company context when membership is branch-restricted; its absence under restriction requires choosing an allowed branch before branch-scoped writes.

### 4.3 Session alternatives and recommendation

| Alternative | Advantages | Disadvantages |
|---|---|---|
| **Opaque server-side session + cookie (recommended)** | Instant revocation, one controlled context, no stale permissions in a token, simple for a web UI | Session lookup per request, CSRF must be controlled, a future external API needs another mechanism |
| Short JWT + refresh | Stateless, API-friendly | Revocation, context switching, and tenant suspension are harder; token leakage is wider; rotation complexity |
| Server session now + API token later | Safe web now, integration later in its own scope | Two mechanisms, only when a public API arrives |

**Proposed recommendation:** cookie `HttpOnly; Secure; SameSite=Lax` (Strict if it does not break mail links), a random value of at least 256 bits, only its hash stored in the database. Proposed design values: 12-hour idle lifetime, 7-day absolute maximum, sliding renewal never beyond the maximum. Revocation on logout, password change, membership/identity disablement, tenant suspension (its context sessions), context switch, and support-grant expiry. No refresh token in Phase 1A.

### 4.4 Platform Admin identity, session separation, and support sessions (v2.4.1 P4 correction)

The most privileged surface gets a complete contract before identity code is written:

- **Separate identity:** Platform Admin accounts live in `platform_admins`, created only by an existing Platform Admin through a platform route (or a one-time bootstrap procedure documented before production), never by tenant invitation or self-registration. A Platform Admin has no tenant membership and cannot be a tenant member under the same identity record.
- **Separate session:** platform login issues a platform session with a distinct cookie name, path scope (`/api/v1/platform` and the platform console), and shorter proposed lifetimes (idle 4 hours, absolute 12 hours — proposed design values). A platform session carries **no tenant context** and cannot call tenant routes; a tenant session cannot call platform routes. The two session types are distinguished server-side by record type, not by a client-supplied claim.
- **MFA mandatory:** a Platform Admin cannot reach a usable platform session without enrolled MFA (§4.6) once the system holds real data; enrolment is forced at first login, and MFA reset requires a second Platform Admin or a documented break-glass operator procedure, always audited.
- **Recovery:** platform password recovery uses the same hashed single-use token mechanism as tenant recovery but a separate route, stricter rate limit, uniform response, and mandatory audit plus notification to other Platform Admins.
- **Support session:** entering tenant data is never done with the platform session. When a support grant is approved and active, the operator explicitly starts a **support session**: a new, distinct session record bound to the grant, the tenant (and company scope of the grant), read-only permission set, and the grant expiry, whichever ends first. Every support-session read of a sensitive resource writes a support event and tenant-visible audit. Writes return 403. Grant expiry, revocation, or operator logout revokes the support session immediately. Ending support returns the operator to no tenant context; it never silently restores a previous tenant session.
- **Simultaneous sessions:** whether the same person may hold a platform session and a tenant session at once is an explicit founder decision (open). The safe default proposed here: allowed only as separate browser contexts is not enforceable, so the system instead makes the active session type visually unmistakable in the UI and records both in audit; if the founders prefer prohibition, login of one type revokes the other. No silent assumption either way.

### 4.5 Invitations, recovery, suspension, login limits

- Provisioning/invitation: single-use hashed token, proposed expiry 72 hours for invitations and 60 minutes for recovery, sent by mail via outbox, never in logs. Accepting an invitation links an existing identity or creates one with a password, and activates exactly one membership.
- Recovery: uniform response revealing nothing about email existence, hashed single-use token; success revokes all identity sessions and is audited.
- Passwords: Argon2id with parameters fixed by measurement on the target server (memory/time/parallelism), proposed minimum length 12 characters, breached-password list check if available without sending the password to a third party, no composition rules.
- Proposed login rate limiting: progressively delayed failures by account + IP, temporary lockout after a threshold, audit alerting; numeric values are fixed before the pilot and tested against both abuse and legitimate lockout.
- Identity/membership/tenant suspension: §4.7. Every sensitive act is audited: login success/aggregated failure, invitation, recovery, context switch, role/scope change, support grant, suspension.

### 4.6 MFA (v2.4.1 P3 correction)

- `mfa_factors` is a **mandatory Phase 1A table**, because Platform Admin MFA is mandatory before production. The v2.4 contradiction — conditional table, unconditional routes — is removed.
- Proposed policy: **TOTP mandatory for Platform Admin before any production use; optional for tenant admins in Phase 1A with a mandatory-enrolment gate before a live pilot if the founders so decide.** Tenant MFA scope and obligation remain a founder decision (open); the routes and table exist either way so the decision changes policy, not schema.
- Self-service MFA routes require an authenticated session plus password re-confirmation, are rate-limited, and are audited. Enrolment is two-step (enroll → confirm with a valid code) before the factor becomes active; disabling requires password + current code, and is forbidden for Platform Admin while the account is active.
- TOTP secrets are encrypted with a separate key; recovery codes are hashed and single-use. If tenant MFA is deferred, the written compensation is: strong passwords, rate limiting, new-login notification, and shorter admin sessions.
- Login with MFA enrolled returns a challenge state, not a full session: the session is issued only after the second factor succeeds; challenge attempts are rate-limited and audited, and a challenge cannot call any other route.

### 4.7 Tenant statuses and behaviour in Phase 1A

| Status | Login/read | Write | Export | Jobs | Support |
|---|---|---|---|---|---|
| provisioning | owner by invitation only | provisioning only | no | provisioning/mail | no |
| active | per RBAC | per RBAC/limits | yes | yes | with grant |
| suspended | admin read only (proposed) | no, except export/cancellation request | yes | stopped except export/grant expiry | with grant |
| cancelled | read/export within an announced window | no | yes | export/deletion preparation | with grant |
| retention | no business login | no | by documented platform request | deletion preparation | no, except legal verification |
| deleted | no | no | no | no | no |

Retention/deletion durations are open legal/commercial decisions. Phase 1A builds the status mechanism, export, and deletion preparation; it does not execute final deletion of real data before a policy, legal review, and dual approval. Deletion preparation and final deletion require the dedicated permissions and dual-approval mechanism defined in the API contracts (v2.4.1 P2 correction), never the suspension permission.

## 5. PostgreSQL and tenant isolation

### 5.1 Schemas, keys, constraints

- One `public` schema in Phase 1A (proposed; no schema per tenant or module); ownership is by package and table register, not by schema. The PostgreSQL version is pinned before code.
- Server-generated UUID primary keys for every entity; no exposed global sequence identifier. Standard columns: `id, created_at, updated_at, created_by, updated_by, version` (optimistic locking where concurrent edit is possible), status/archive per entity. No hard deletion of tenant data in normal application paths; archive/disable instead.
- Every T table carries `tenant_id NOT NULL` and a unique key `(tenant_id, id)`. Every TC table carries `tenant_id, company_id NOT NULL`, a key `(tenant_id, company_id, id)`, and composite foreign keys to `(tenant_id, company_id, id)` in the target, making cross-tenant/company linkage physically impossible. T* tables carry `scope_type` with the constraint that `company_id` is present if and only if `scope_type='company'`.
- Uniqueness examples: `users(email_normalized)`, `companies(tenant_id, code)`, `branches(tenant_id, company_id, code)`, `memberships(tenant_id, user_id)`, `roles(tenant_id, code)`, `idempotency_keys(tenant_id, scope_type, company_id, operation, key)` with documented handling of empty company via constraint/partial index, `sessions(token_hash)`, `invitations(token_hash)`.
- Indexes start with scope: `(tenant_id, company_id, status, created_at)` or `(tenant_id, status, created_at)`; an index without a real query is forbidden. Partial indexes for live statuses when measured.
- Check constraints for statuses, positive values, limits, and ranges; sensitive status transitions are guarded in the application plus constraint/trigger where the table register says so. Audit: insert-only grant for the application role plus a trigger rejecting update/delete.

### 5.2 Phase 1A tables: isolation, policy, negatives

Policy codes follow the database architecture register: `P-PG / P-ID / P-T / P-T* / P-TC`; RLS is enabled and `FORCE`d on T/TC/T*.

| Group | tenant/company | Policy | Mandatory negatives |
|---|---|---|---|
| tenants/permissions/platform_audit/platform_jobs/templates/backup/restore/deletion_certificates | no/no (PG) | platform/service role only; tenant user reads nothing except public permission definitions | tenant member reading/writing PG fails |
| users/sessions/platform_admins/reset/mfa/login_attempts | identity (ID) | own row / identity service; a session context opens nothing else | session A reads identity B, another session token |
| companies/memberships/roles/role_permissions/membership_roles/entitlements/limits/lifecycle/support/tenant settings/invitations/deletion_jobs | tenant yes, company no | `tenant_id` = context | read/write/link another tenant, missing context |
| branches/scopes/company_settings | tenant+company yes | both = context, composite FK | sibling company, another company's branch, forged scope |
| tenant audit/idempotency/outbox/jobs/attachments/export/notifications | tenant yes, company by explicit scope | T* | company scope without company, another company, foreign download/execution |

Every future table joins this denominator, the table register, and the matrix before build; a table with no matrix cell is an incomplete gate.

### 5.3 Minimum-privilege database roles

| Role | Used by | Privileges | Forbidden |
|---|---|---|---|
| `erp_owner` | migration only | schema/table owner | no app/worker connection, no interactive production login |
| `erp_app` | API | table- and policy-scoped SELECT/INSERT/UPDATE/DELETE, audit insert-only | not owner, no BYPASSRLS/SUPERUSER/CREATEROLE/CREATEDB/REPLICATION, no DDL |
| `erp_worker` | jobs | as app, scoped to job/export/mail tables | same prohibitions, no unscoped full scan |
| `erp_migrate` | cmd/migrate | DDL and classified backfill | no running service, short-lived audited credential |
| `erp_backup` | backup/restore | backup read / restore into target environment | no interactive business read, no application use |
| `erp_maintenance` | emergency only | read first; write only with plan, approval, expiry | no permanent developer grant, no unrecorded use |

No `SECURITY DEFINER` in Phase 1A by default; any exception is inventoried, owned by a non-application role, pins `search_path`, checks context, and revokes EXECUTE from PUBLIC. No views in Phase 1A; if later needed, `security_invoker` plus classification.

### 5.4 Complete context lifecycle and fail-closed behaviour

```text
HTTP → TLS/rate limit → session cookie (hash) → identity, membership, tenant status
→ one active context from session → RBAC + entitlement/limit → use case
→ transaction: SET LOCAL tenant/company/actor/membership → RLS/composite FK
→ audit + outbox in the same transaction → commit → response revealing nothing foreign
```

- Missing/contradictory context, disabled membership, or write to a suspended tenant: rejected before business SQL. A query with no context on a T/TC/T* table returns zero rows or fails by policy; it never opens everything.
- Connection pool: context is transaction-local only, verified on connection checkout and return; tested by forcing one connection through A, then B, then no context, then after rollback/timeout.
- Jobs: payload carries `tenant_id`, scope, company, system/membership actor, and idempotency key; the worker verifies, sets context, and re-checks status/entitlement before effect. A job with no context, or a company not belonging to the tenant, is dead-lettered with an alert, never executed.
- Files/export: membership, permission, and status checked at request and at download; a short-lived single-purpose signed link is never inherited.
- Reports/search/cache: outside Phase 1A; no hidden surface. Logs carry no business content. Backups are a platform catalogue, not browsable content. Support uses a normal read-only tenant context.

### 5.5 Transactions and concurrency

- Default PostgreSQL isolation with explicit row locks: limit/counter rows on company/branch/membership creation, provisioning/invitation row on acceptance, support grant on use/expiry, export request on generation. A fixed documented lock order per multi-row path.
- Serialization/deadlock conflicts: bounded retry at the use-case boundary under the same idempotency key; short announced lock/transaction timeouts as design values.
- Idempotency: scope `(tenant, scope/company, operation, key)` plus payload hash, state, result reference, and proposed 30-day retention for non-financial Phase 1A operations; same key and payload replays the result, different payload returns 409. In-flight and post-retention behaviour is specified in the API contracts.

### 5.6 RLS threat model — protection boundary and residual risk (v2.4.1 §1 correction)

This section states the limit plainly. Any wider wording in any document must be corrected before approval.

**How the mechanism works.** Policies compare `tenant_id` to a custom setting (e.g. `current_setting('app.tenant_id')`) that the application sets transaction-locally from the verified session context. `SET LOCAL` bounds the value's lifetime to the transaction and, with pool verification and testing, prevents context leaking between pooled connections.

**What it protects against.** A developer forgetting `WHERE tenant_id = ...` in an otherwise correct application query (its primary purpose, together with composite FKs); a client submitting another `tenant_id` in body or path, provided context is never built from it (§4.2); and, partially, pooled-connection context leakage.

**What it does not protect against.** The custom setting is a value **controlled by whoever executes the query**. It is not a signed identity, not a secret, and not proof of membership. Any database session that can execute SQL and holds table privileges can run `set_config('app.tenant_id', '<any tenant>', true)` and then query that tenant. Therefore:

- **SQL injection** reaching arbitrary SQL execution under `erp_app`, compromise of the application server, or leakage of the database credential yields not one tenant but every tenant: the attacker sets context tenant by tenant and reads or modifies every table granted to the role, inserts forged audit rows if insert is granted, and steals session/token hashes if readable. RLS does not stop this attacker; it stops only queries that set no context or set it wrongly by accident.
- A leaked owner/BYPASSRLS/maintenance role likewise bypasses the mechanism entirely — hence role separation, inventory, and short-lived audited credentials (§5.3).
- Any `SECURITY DEFINER` function, view without `security_invoker`, or transitive role membership can widen the surface unless inventoried and tested.

**The only correct formulation:** "RLS is a defence layer against application errors, forgotten predicates, and context leakage, within a threat model that assumes application code and the database credential are intact. It is not, by itself, protection against SQL injection or a compromised application role, and it does not by itself prevent arbitrary cross-tenant access." No absolute security claim ("zero leakage") is made anywhere in this package; acceptance is the measurable matrix in §9 with no open Critical/High finding.

**Defensible mitigation strategy.**

1. **Prevent SQL injection in the first place:** parameterised queries only; dynamic SQL and string-built queries forbidden in review and by automated check; allow-lists for sorting/filtering; no user input in table/column names; injection tests on every input surface.
2. **Shrink the application role's blast radius:** per-table, per-operation grants, never blanket grants; PG platform tables not granted to `erp_app` at all; audit insert-only; token hashes readable only through narrow identity paths; `erp_app`, `erp_worker`, and platform/migration/maintenance roles separated; PUBLIC privileges revoked; the database network accepts connections only from the application tier.
3. **Context the client cannot forge:** derived server-side from session and membership (§4.2), transaction-local, verified on pool checkout/return, fail-closed with no context.
4. **Detection, not only prevention:** alerting on out-of-pattern context setting, anomalous bulk reads, and aggregated isolation denials; database logs for sensitive operations without business content.
5. **Optional future hardening, by explicit decision only:** database-verified signed context with a key the application does not hold, a connection broker issuing short-lived per-tenant credentials, or per-tenant database roles. Each is real operational complexity; none is built in Phase 1A without a founder decision and a threat model justifying it — but the residual risk of not building them must be accepted in writing, not hidden.

**Mandatory negative tests for this threat model** (in addition to §9): simulated injection in a test environment documenting that `set_config` under `erp_app` technically succeeds — recorded as accepted residual risk or remediated, never presented as an RLS success; automated catalogue check (no owner/BYPASSRLS/SUPERUSER/transitive membership, no PUBLIC grants, every table grant matches the approved inventory, no uninventoried `SECURITY DEFINER`); forced single connection A → B → no context → after rollback, timeout, and query cancellation; worker job with forged tenant payload; file/export link of another tenant; expired support session; planted database credential in log/error/export must never appear.

**Residual risk statement.** After the mitigations above, the accepted residual risk is: *a successful SQL injection or application-role compromise exposes all tenants' Phase 1A data reachable by that role's grants.* Accepting this residual risk, or funding stronger isolation, is a founder decision recorded in the open-decisions register. It is not decided by this document.

## 6. API and UI

Full contracts are in `PHASE_1A_API_CONTRACTS_v2.5.md`: closed routes, a unified permission catalogue with every route reconciled to it, schemas, errors, pagination, idempotency, audit, rate limits, and examples. The React UI displays what the server allows and explains refusals; hiding a button is not enforcement. Arabic RTL first; context switching issues a new session and a full reload. Platform console and tenant UI are visually and session-wise separate (§4.4).

## 7. Security, operations, environments

Details are in `PHASE_1A_SECURITY_OPERATIONS_v2.5.md`: secrets, passwords, sessions, TLS/encryption, files and upload, audit and monitoring (including audit corrections, §7.1), rate limiting, CORS/CSRF, dependencies, development/testing/staging/production environments and their data separation, and fail-closed behaviour on missing context, permission denial, database outage, job retry, unavailable key, corrupted backup, and export failure.

### 7.1 Audit corrections (v2.4.1 audit findings)

- Audit is append-only for every application and worker role: insert-only grant plus a trigger rejecting update/delete; no role in normal operation can rewrite history, including tenant admin and Platform Admin.
- Corrections are **compensating events**, never edits: a mistaken or incomplete audit event is corrected by a new event referencing the original (`corrects_event_id`), stating reason and actor; readers see both. There is no audit "edit" or "delete" route or permission.
- Platform audit and tenant audit are separate stores with separate read permissions (`platform.audit.read`, `audit.read`); tenant audit never contains platform-internal detail, and platform audit reads of tenant-scoped events are themselves audited and tenant-visible where they concern that tenant.
- Audit events are written in the same transaction as the change they describe (or, for denied attempts, in a short separate transaction that cannot roll back the denial). An audited operation that cannot write its audit event fails closed.
- Masking: before/after values are masked by field classification; passwords, tokens, secrets, TOTP secrets, and file content never enter audit. Planted-secret tests cover audit, logs, errors, and export.
- Support-session reads, break-glass grant lifecycle, MFA enrolment/disable/reset, platform login/recovery, deletion preparation/approval, and export request/download are mandatory audit events with actor type distinguishing tenant member, Platform Admin, support session, and system job.

## 8. Backup/restore, tenant export, tenant PITR — three separate capabilities

1. **Full-platform restore:** encrypted off-server backup of database, files, and configuration; keys recovered through a separate path; exercise in an isolated version-compatible environment; integrity, isolation, audit, and job verification; measured time and data loss. Acceptance covers database, files, required configuration, encryption-key recovery, application/data/schema version compatibility, and post-restore integrity verification. Proposed design values before the hosting/RPO/RTO decision: daily full backup plus WAL/incremental where the provider allows, 30-day retention, an exercise before the pilot and periodically after; no contractual RPO/RTO before measurement and approval. Restored sessions and old links are revoked.
2. **Verifiable tenant export:** a ZIP containing `manifest.json` (scope, schema version, timestamp, row counts, SHA-256 hashes), JSON/CSV tables for Phase 1A entities, attached files, tenant audit, settings, and memberships/roles — without passwords, session tokens, or secrets. Generated by a context-bound job with a declared consistent snapshot; checked at request and download; proposed 24-hour expiring link, file deleted after an announced period; failure is announced and never yields a downloadable partial file. Export remains available to suspended/cancelled tenants per §4.7.
3. **Tenant-specific PITR:** not built and not promised in Phase 1A. Declared alternatives only: full-platform restore, export-and-import into a new environment/tenant later, or freeze-and-reconcile if designed and proven. Tenant PITR is not promised until a successful repeated exercise and a founder decision.

## 9. Measurable Phase 1A acceptance

The exit gate succeeds on evidence against a specific release candidate, not on wording:

1. Complete isolation matrix over the §1.2 denominator, API routes, jobs, files, export, and support: every cell is actor / foreign resource / action / expected result / evidence; the report states cell count, pass/fail/blocked, environment, and date. No open Critical/High finding under the severity governance (definitions, assignment, review, residual-risk approval, and closure evidence; developers may not unilaterally downgrade findings affecting tenant isolation, financial integrity, or customer data).
2. The six PostgreSQL threat cases (table owners, BYPASSRLS, SECURITY DEFINER, connection pool, session-less workers, migration/maintenance roles) plus the §5.6 injection/grant tests, executed under the real connection roles.
3. Atomic idempotent provisioning; invitation, recovery, and context switch revoking the old session; disabled membership and suspended tenant failing writes; limits enforced under concurrency.
4. Platform Admin separation proven: platform session cannot call tenant routes, tenant session cannot call platform routes, support session is read-only and dies with its grant, MFA challenge cannot call other routes.
5. Audit cannot be updated/deleted by application or worker roles; corrections are compensating events; planted secrets appear in no log, error, audit, or export.
6. Tenant export verifies by hashes and row counts with secret-free content re-checked; download after membership revocation fails.
7. Full-platform restore exercise per §8 with measured time/loss; corrupted backup or missing key fails without overwriting production.
8. CI green on a named head: build, unit, real-PostgreSQL integration, negatives, architecture, table/role inventory, secrets/vulnerabilities/licences. Injecting an unclassified table or a forbidden dependency fails the gate test.
9. Independent security/isolation review by someone other than the implementer, with a severity report; Medium/Low only with plan, owner, gate, and a written risk decision.
10. An approved reference size before any performance measurement; without an approved number there is no performance claim and no SLA. Phase 1A load testing measures login/context-switch/membership-create/export only at the approved size.

## 10. First engineering deliverable after approval

After scope approval, blocking decisions, and capacity/budget: one small vertical slice proving the pattern before expansion — controlled tenant provisioning + owner invitation + login + context selection + company/branch + role and permission + audit + isolation negatives on real PostgreSQL + CI inventory/architecture gates. No business module before this slice succeeds and is reviewed.

> **DRAFT NOT APPROVED** — end of the main specification. The companion documents are part of it and carry the same status.
