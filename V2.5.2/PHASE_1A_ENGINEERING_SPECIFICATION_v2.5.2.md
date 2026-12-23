# Phase 1A Engineering Specification v2.5.2

> **Harmonized proposed model (2026-12-23) — DRAFT NOT APPROVED.** Where any
> earlier alternative in this package conflicts with this box, this box and the
> aligned sections govern the *proposal*; founder approval remains **OPEN** and
> implementation remains **NO**. (1) **Enrolment:** a distinct enrolment-only
> **E** session (own record/cookie, no context, no permissions) reaches only
> enrol/confirm/logout/minimal enrolment status; confirmation revokes E and
> issues **no** P session — a fresh password+MFA login is required. E never
> rotates/upgrades into P. (2) **Deletion:** Phase 1A covers preparation,
> independent approvals, expiring execution-*authorization*, and cancellation
> only. There is **no buildable deletion-execute route, job, permission, or
> operator procedure in Phase 1A**; execution is a future phase behind legal
> approval, and a Phase 1A authorization cannot be banked for later use.
> (3) **Download:** backend-mediated only. A short-lived, single-redemption
> download token is bound to actor/session/scope/resource/purpose and the
> backend re-checks live authorization on **every** download request. The
> proposed 24-hour export value is only the window in which a token may be
> *issued* after the export is ready — it is not a bearer/signed link, and no
> direct signed-URL download exists in Phase 1A. (4) **Support:** two-sided
> consent with a **named operator** shown to the tenant approver before tenant
> approval; only that operator may start S. Request/accept/approve/reject/
> revoke/start/continue/end are control-plane acts permitted while
> `suspended`, and while `cancelled` within its window; none is permitted in
> `provisioning`, `retention`, or `deleted`. S is read-only and cannot
> download in Phase 1A.


> **DRAFT NOT APPROVED — awaiting explicit review and approval by both founders**
>
> No code, migrations, implementation, commit, or push is authorized by this document. Approval, if later given, approves **the Phase 1A scope and specification only** — not the complete architecture, not a complete ERP, not sale, and not country compliance.
>
> **Date:** 2026-12-23 · **Basis:** v2.5-en engineering specification and security/operations companion, corrected as listed in §0.1. Decisions requiring founder approval remain **OPEN** in §11; none is decided here on the founders' behalf. Residual risks that remain even if this specification is implemented correctly are stated in §12 and are not hidden by approval wording.
>
> Companion documents: `PHASE_1A_API_CONTRACTS_v2.5.2.md` and `PHASE_1A_SECURITY_OPERATIONS_v2.5.2.md`, harmonized to the model above and to §0.1 as a proposal (approval OPEN), plus `V2.5.2_INDEPENDENT_QUALITY_AUDIT.md`, `V2.5.2_OPEN_DECISIONS_REGISTER.md`, `V2.5.2_FOUNDER_APPROVAL_CHECKLIST.md`, and `V2.5.2_TRACEABILITY_MATRIX.md`.

**Reading rule:** every "must" below is a proposed specification that becomes binding only upon founder approval. Every numeric value marked "proposed design value" is neither a contractual promise nor an SLA. No claim of isolation, revocation, recovery, or compliance is made before an implemented, passing test on a named release candidate.

## 0. What v2.5.2 fixes, and what it does not decide

### 0.1 Corrections made in this revision

1. **Platform Admin MFA bootstrap circular dependency (§4.4).** v2.5 required a platform session to enrol MFA, while also requiring MFA before a usable platform session exists — so the first Platform Admin could never enrol. v2.5.2 defines a separate, restricted **enrolment-only session** and a secure first-admin bootstrap, invited-admin enrolment, confirmation, and recovery path, each audited. An enrolment-only **E** session is a distinct session type, not a platform session or sub-state of P; it reaches no platform or tenant data, confirmation revokes it and issues no P session, and a fresh password+MFA login is required.
2. **Support session read-only enforcement in the backend (§4.8).** v2.5 stated read-only support mainly as a route/method rule. v2.5.2 makes it a backend property: a server-side operation allow-list, a read-only permission intersection, per-request grant revalidation, and a read-only database transaction for tenant-data reads, so a write fails even if a handler or route is misdeclared.
3. **Download links, expiry, and revocation honesty (§8.2).** v2.5 simultaneously promised short-lived signed links and live membership/status checks at download. A direct object-storage signed URL cannot re-check membership, permission, suspension, or revocation when it is redeemed. v2.5.2 therefore specifies **backend-mediated download** with a short-lived, single-redemption download token re-checked on every request; the proposed 24-hour export value is only the token-issue window, not a bearer/signed link; and no direct signed-URL download exists in Phase 1A.
4. **Support grants across the whole tenant lifecycle (§4.8).** Two-sided consent with a named operator (platform acceptance naming the operator before tenant approval; only that operator may start), and request/accept/approve/reject/revoke/start/continue/end as control-plane acts while `suspended` and while `cancelled` within its window, are now defined for each tenant status: `provisioning`, `active`, `suspended`, `cancelled`, `retention`, and `deleted`. S cannot download in Phase 1A.
5. **Tenant deletion preparation and approvals (§4.9).** Preparation, independent approvals, execution authorization, expiry, and cancellation are separate states with no self-approval and no duplicate approval counting. Final deletion execution itself remains outside Phase 1A behind a later legal gate: **no execute route, permission, job, or operator procedure is buildable in Phase 1A**, and an authorization recorded in Phase 1A cannot be banked and used later.
6. **Consistency pass.** PostgreSQL roles/grants, RLS and SQL-injection boundary (§5), tenant lifecycle (§4.7), audit integrity (§7.1), idempotency and concurrency (§5.5), and backup/restore (§8.1) are stated once and applied uniformly to the corrected flows above, including three proposed new tables (§1.2) that require register lines before any build.

### 0.2 What remains OPEN

Everything in §11 remains OPEN, including tenant resolution, session model confirmation, tenant MFA obligation, simultaneous platform/tenant sessions, branch-scope enforcement, separation-of-duties detail, RLS residual-risk acceptance or stronger isolation, retention/deletion durations and legal framework, hosting/RPO/RTO/reference size, encryption-key ownership and recovery, founder capacity/budget/agreement, versions/libraries/hosting/mail/storage, and the identity of the bootstrap/break-glass custodians in §4.4. Proposed recommendations below do not close them.

## 1. Closed Phase 1A scope

Phase 1A builds **the multi-tenant SaaS foundation only**: controlled provisioning, identity/membership/RBAC, tenant/company/branch context, PostgreSQL RLS isolation, audit, idempotency, outbox and jobs, isolated files, settings, enforceable basic entitlements/limits, read-only break-glass support, verifiable tenant export, exercised full-platform backup/restore, monitoring, and CI gates.

**Explicitly not in Phase 1A:** accounting, inventory, sales, purchasing, POS, business master data (partner/product), business reports, subscription billing, payment gateway, open self-registration (Phase 1B/later), Yemen/Saudi compliance, public API and API keys, cache, search, import, document numbering, on-premise, offline POS, dedicated tenant database, tenant-specific PITR, and final tenant-deletion execution (§4.9). Anything outside the inventory in §1.1–1.3 is out of scope; adding it requires a written scope amendment.

### 1.1 Capabilities

| # | Capability | Purpose | Owner | Depends on | Isolation requirement | Test / acceptance |
|---|---|---|---|---|---|---|
| C01 | Controlled tenant provisioning | Create Tenant + first Company + HQ Branch + template roles + owner by invitation, atomically and idempotently | platform.tenancy | identity, RBAC, audit | No half-created tenant; replay does not duplicate | Replay, mid-failure, concurrency; §9 |
| C02 | Companies and branches | Company = future accounting boundary; Branch = dimension and optional scope | platform.tenancy | limits C11 | TC composite keys | Cross-limit creation, other-company branch fails |
| C03 | Global identity and sessions | Login/logout/recovery/invitations/revocation, incl. enrolment-only sessions §4.4 | platform.identity | mail via outbox | One context per session; session types never interchangeable | §4, §9 |
| C04 | Membership and company/branch scopes | User × Tenant, explicit allowed companies/branches | platform.identity | RBAC | Absent row ≠ all | Context switch, disabled membership |
| C05 | Platform/tenant RBAC | Copied template roles, closed Phase 1A permission catalogue | platform.rbac | audit | No global role inside a tenant | Negative test per write route |
| C06 | Context and RLS | Server-side TenantContext, transaction-local DB context | kernel + platform | PostgreSQL | §5 in full, incl. threat model §5.6 | Isolation matrix §9 |
| C07 | Append-only audit | Who did what, when, in which scope, masked | platform.audit | — | Tenant and platform audit separate | Update/delete as app role fails |
| C08 | Idempotency | Prevent duplicate create/provision/export/grant/approval | platform.idempotency | — | Scoped tenant+company+operation, or platform+operation | Same key/payload, different payload |
| C09 | Outbox and jobs | Invitation/recovery mail, export, session/grant/token cleanup, support notice | platform.jobs | identity/export | Explicit context in payload | Missing/foreign context injection |
| C10 | Isolated files | Generic tenant/company attachment and export file, backend-mediated download §8.2 | platform.files | object storage | Tenant-prefixed key, live check on every download request | Expired/revoked token, revoked membership, suspension, hostile type |
| C11 | Basic entitlement/limit | Check interface; operator-set user/company/branch limits | platform.entitlement | tenancy | Server-enforced under lock | Two concurrent creates at limit |
| C12 | Tenant/company settings | Code-registered keys with validated values | platform.settings | RBAC | T and TC settings separate | Unregistered key, wrong-typed value |
| C13 | Break-glass support | Backend-enforced read-only support with two-sided approval, time limit, visible trace §4.8 | platform.support | identity/RBAC/audit | Normal tenant context, no RLS bypass, read-only transaction | Expired, unapproved, write attempt, status transitions |
| C14 | Tenant export | Phase 1A data exit with formats, hashes, verification | platform.export | jobs/files | Checked at request and at every download request | §8 |
| C15 | Platform backup/restore | Encrypted off-server backup, full restore exercise | platform.ops | keys/storage | No browsing customer content | §8 acceptance |
| C16 | Administrative tenant status | provisioning/active/suspended/cancelled/retention/deleted | platform.tenancy | audit | Behaviour per status, §4.7–§4.9 | Write while suspended fails; support/deletion matrix |
| C17 | Monitoring and logs | Health/errors/queue/backup/isolation denials, no business content | platform.ops | — | Pseudonymous tags, masking | Planted secret never appears |
| C18 | Minimal React UI | Login, context selection, users/roles/companies, export, separate platform console, MFA enrolment screens | web | API v1 | No permission enforcement in UI; session type unmistakable | E2E journeys §9 |
| C19 | CI and gates | Build/test/real RLS/inventory/secrets/vulnerabilities/licences | platform.ops | — | Unclassified table or grant fails | Planted defect fails CI |

**Delivery order (carried from v2.5):** the 19 capabilities are not built in one batch. Critical path: C19 → C06 → C03 → C04 → C05 → C01 → C02 → C07 → C09 (mail) → C18 minimal, plus basic C16, minimal C17, and C08 for slice create routes. This is the first vertical slice (§10). C10, C11, C12, C13, C14, C15 follow inside Phase 1A and are mandatory before real data or a pilot, but not before the isolation pattern is proven. The §4.4 enrolment-only session is part of C03 and must be in the first slice if a Platform Admin is needed to provision the slice tenant; it may not be deferred past first production use. Broad generic settings, generic files with no business document, and a full admin UI per capability may be deferred outside Phase 1A only by written scope decision, never silently.

### 1.2 Tables in scope only (closed denominator of the isolation matrix)

41 tables are proposed: the 38 carried from v2.5 plus 3 new in v2.5.1, each of which needs a register line, classification, grant-inventory entry, and isolation-matrix cells **before build**. Until the register is updated and approved, "41" is a proposed denominator, not an approved one. The remaining registered tables are future design, not build authorization.

| Class | Phase 1A tables |
|---|---|
| PG platform-global | `tenants` (root), `permissions`, `platform_audit_logs`, `platform_jobs`, `notification_templates`, `backup_catalog`, `restore_jobs`, `deletion_certificates` *(reserved for future execution only — not created/populated/read by any Phase 1A route; retention/read policy OPEN)*, `deletion_approvals` *(new in v2.5.1 — platform-only; carries `tenant_id` for reference but is never readable by a tenant session)* |
| ID global identity | `users`, `sessions`, `platform_admins` |
| T tenant | `companies`, `memberships`, `membership_roles`, `roles`, `role_permissions`, `tenant_entitlements`, `tenant_limits`, `tenant_lifecycle_events`, `support_access_grants`, `support_access_events`, `tenant_settings`, `data_deletion_jobs` |
| TC tenant+company | `branches`, `membership_company_scopes`, `membership_branch_scopes`, `company_settings` |
| T* explicit scope | `tenant_audit_logs`, `idempotency_keys`, `outbox_events`, `background_jobs`, `attachments`, `export_requests`, `notification_deliveries`, `download_tokens` *(new in v2.5.1 — §8.2)* |
| New in 1A, register line required | `invitations` (T), `password_reset_tokens` (ID), `login_attempts` (ID/PG restricted), `mfa_factors` (ID — **mandatory table, not conditional**: MFA is mandatory for Platform Admin before production, §4.4/§4.6; tenant MFA scope is a founder decision), `platform_bootstrap_tokens` *(new in v2.5.1, ID/PG restricted — §4.4; hashed, single-use, never readable by tenant or ordinary platform routes)* |

Explicitly deferred from the register: `plans`, `plan_*`, `subscriptions`, `subscription_periods`, `usage_*`, `platform_billing_*`, `number_sequences`, `import_*`, `api_keys`, `refresh_tokens` (no refresh token in the proposed session model, §4.3), and all master-data/accounting/inventory/sales/purchasing/POS/reporting tables.

> **Declared contradiction (OPEN founder decision):** the database architecture makes subscription status the source of truth, but subscriptions arrive in Phase 1B. In Phase 1A tenant status is administrative in `tenants.status` with no subscription; at 1B an expand migration links status to the subscription and makes it derived, with no permanent dual source of truth. This requires founder approval.

### 1.3 API, job, and file surfaces in scope

- API: the closed route list in the API contracts companion (`/api/v1/...` tenant, `/api/v1/platform/...` platform, separate by permission, session type, and path). That companion is harmonized to §0.1 in this draft as a proposal: its identity/platform-authentication, support-grant, file/export-download, and tenant-deletion sections express the distinct E session with fresh login after confirm, two-sided named-operator backend read-only support, backend-mediated download tokens, and deletion preparation/approval/authorization/cancellation without any execution path. Founder approval remains OPEN.

- Job types only: `email.send` (invitation/recovery/support/deletion notice), `export.generate`, `export.expire`, `session.cleanup`, `support_grant.expire`, `download_token.cleanup`, `backup.verify` (platform), `tenant.deletion_prepare` (final export and preparation only; final deletion execution is a later legal gate, §4.9). Expiry jobs are housekeeping only: every expiry in this specification is also checked on the request path, so a delayed or failed job never extends access.
- Files: generic tenant/company attachment and export file, downloaded only as in §8.2. No business-document attachment yet.
- No cache and no search in Phase 1A: an explicit exclusion removing both from the Phase 1A matrix; introducing either later requires classification and matrix cells before build.

### 1.4 Future dependencies preserved without building

Global UUIDs, explicit context, module contracts, an `EntitlementChecker` interface, and permissions owned by the owning module keep the door open to business modules, dedicated databases, and country compliance — without building or promising any of them.

## 2. Scope approval vs architecture approval

| Approval | Includes | Does not include |
|---|---|---|
| Phase 1A specification approval (this package) | §1 inventory, API contracts as aligned to §0.1, identity model §4, schema §5, marked design values | Any business module, pricing, compliance, pilot, sale |
| Complete architecture approval | The ten architecture documents with decisions merged and consistent | Not required to start Phase 1A if its scope alone is approved |
| Phase 1A implementation approval | Starting code after blocking decisions, capacity/budget, and a minimum founder agreement | Does not follow automatically from specification approval |

Proposed signing wording: "Approval of Phase 1A scope and specification v2.5.2 only; the complete architecture remains a DRAFT reference."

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

Inside each platform package: `domain` (pure rules), `app` (use cases and transaction), `infra` (PostgreSQL/storage/mail), `http` where needed. A small package may start flat; the boundaries below are never relaxed. The bootstrap procedure in §4.4 is an operator entry point wired in `composition` (for example a `cmd/` operator command or a deployment-time step); it is not a public HTTP route and adds no package.

### 3.2 Responsibilities, ownership, dependencies

| Package | Owns | Must not own | Depends on | Must not be depended on by |
|---|---|---|---|---|
| `kernel` | context, errors, clock, identifiers | any business/platform entity | standard library | — (everything depends on it) |
| `platform.tenancy` | Tenant/Company/Branch/status/provisioning, deletion preparation state §4.9 | users, permissions, subscription | kernel, audit, entitlement (interface) | identity must not import its infra |
| `platform.identity` | User/Session/Invitation/Reset/MFA, Platform Admin identity, bootstrap/enrolment §4.4 | roles, companies | kernel, jobs (outbox), audit | tenancy, except via membership interface |
| `platform.rbac` | Role, permission catalogue, checks | identity, session | kernel, audit | — |
| `platform.audit` | masked audit write/read | business logic | kernel | business modules must not be imported by it |
| `platform.jobs` | outbox/job/scheduling/retry | business job logic | kernel, audit | handlers register in composition |
| `platform.files` | storage/metadata/download tokens §8.2 | business meaning of an attachment | kernel, audit, rbac (check) | — |
| `platform.export` | Phase 1A export request/generation/manifest/hashes | future business data (added by contract) | jobs, files, audit | — |
| `platform.support` | break-glass grant/event, read-only enforcement §4.8 | customer data | identity, rbac, audit | — |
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

- An `app` use case owns begin/commit/rollback of exactly one PostgreSQL transaction; participants work on an opaque transaction handle and never commit or roll back alone. No transaction stays open across the network; mail/external storage happen after commit via outbox, except file upload: write the object under a temporary key, then commit metadata in a transaction; an orphan object is cleaned by a job. The two deliberate exceptions are specified where they occur: support-session audit append separate from the read-only data read (§4.8), and download-token redemption checked before streaming begins (§8.2).
- RLS context is set transaction-locally from the verified `TenantContext` (§5.4) and dies with the transaction.
- Domain errors carry stable codes (`tenant_context_missing`, `permission_denied`, `resource_not_found`, `conflict`, `limit_exceeded`, `tenant_suspended`, `validation_failed`, `idempotency_conflict`, `rate_limited`), translated to HTTP in the API contracts. User messages are Arabic; existence of another tenant's resource is never revealed (404).
- Structured JSON logs: `request_id`, pseudonymous `tenant_id` where needed, `actor_id`, operation, result, duration. Passwords, tokens, secrets, and business content are forbidden. Metrics: requests/errors/latency, queue and dead jobs, isolation denials, backups, DB connections.

### 3.5 Migrations and testing

- Numbered migrations owned by the package, one ordered central register, run only by `cmd/migrate` under the migration role. Expand/contract: compatible addition, batched backfill, removal only after proven disuse. Every new table ships in the same change with: register classification line, composite keys, RLS + FORCE where applicable, indexes, grant-inventory entry, and negative tests. CI rejects an unclassified table or an uninventoried grant.
- Testing: pure domain tests; integration on real PostgreSQL (RLS is never mocked); isolation/RBAC/limit/status negatives per route; architecture dependency tests; UI E2E for C01/C03/C04/C13/C14 journeys, including first-admin bootstrap/enrolment in a disposable environment. Generated multi-tenant/company/branch test data only, never real data.
- Go/PostgreSQL versions and libraries (HTTP, data access, decimal, password hashing, storage) are pinned in a dependency/licence list with vulnerability scanning before first code; no selection is made here without approval.

## 4. Multi-tenant identity and access

### 4.1 Model

- **User:** one global identity, globally unique email (proposed; phone later by decision), one password. Disabling a membership disables neither the identity nor other memberships.
- **Tenant:** contractual root. **Company:** inside exactly one tenant. **Branch:** inside exactly one company; a dimension and optional permission scope, enforced when set (proposed; founder decision OPEN).
- **Membership:** User × Tenant, status `invited/active/disabled`. Company/branch scopes are explicit rows or a recorded intentional `all_companies`/`all_branches`; an absent row means no access.
- **Role:** tenant-owned; system templates (`tenant_admin`, `member`, `viewer` as a proposed minimum) are copied at provisioning and then owned by the tenant. **Permission:** the closed Phase 1A code catalogue in the API contracts companion; no permission without an owner.
- **Platform Admin:** a separate operator account type (`platform_admins`), with its own identity lifecycle (§4.4), no customer membership, and no entry into tenant data except through a support grant (§4.8).
- Minimum separation of duties (proposed; founder decision OPEN): a tenant admin cannot approve their own support request, cannot approve tenant deletion at all (platform-only, §4.9), and cannot modify audit. A Platform Admin cannot approve their own deletion preparation, count twice toward a deletion quorum, reset their own MFA, or approve a support grant on the tenant's behalf. Financial approval amounts are future scope.

### 4.2 Tenant resolution and active context (proposed; founder decision OPEN)

Recommendation: **membership selection after login on a single application domain** in Phase 1A, not a subdomain per tenant. Reasons: controlled registration and a small pilot; avoiding wildcard certificates and cross-domain cookies/links; context derived from a verified membership rather than a host name. A subdomain may later be added as a display hint only, accepted solely if it matches the session membership, otherwise rejected.

- The client never establishes authorization by submitting `tenant_id`/`company_id`. Any identifier in path or body is compared server-side against the session context and membership; a mismatch returns 404 with no disclosure.
- A session carries exactly one active context or none (after login, before selection). Switching tenant/company is a deliberate audited act that verifies membership, scope, and tenant status, issues a **new session**, revokes the old one, and fully reloads the UI. No token carries two contexts.
- An active branch is optional inside a company context when membership is branch-restricted; its absence under restriction requires choosing an allowed branch before branch-scoped writes.

### 4.3 Session alternatives, recommendation, and session types

| Alternative | Advantages | Disadvantages |
|---|---|---|
| **Opaque server-side session + cookie (recommended)** | Instant revocation, one controlled context, no stale permissions in a token, simple for a web UI | Session lookup per request, CSRF must be controlled, a future external API needs another mechanism |
| Short JWT + refresh | Stateless, API-friendly | Revocation, context switching, and tenant suspension are harder; token leakage is wider; rotation complexity |
| Server session now + API token later | Safe web now, integration later in its own scope | Two mechanisms, only when a public API arrives |

**Proposed recommendation:** cookie `HttpOnly; Secure; SameSite=Lax` (Strict if it does not break mail links), a random value of at least 256 bits, only its hash stored in the database. Proposed design values: 12-hour idle lifetime, 7-day absolute maximum, sliding renewal never beyond the maximum. Revocation on logout, password change, membership/identity disablement, tenant suspension (its context sessions, subject to the control-plane exceptions in §4.7), context switch, and support-grant expiry/revocation/termination. No refresh token in Phase 1A.

**Session types are distinct server-side records, never a client claim.** The API contracts companion names them; this specification fixes their meaning:

| Type | Holder | Carries | May reach | Proposed lifetime |
|---|---|---|---|---|
| T0 | tenant identity, no context selected | identity only | own identity, context list/selection, MFA self-service | as tenant session |
| T | tenant identity with one context | tenant + company (+ branch) context, membership | tenant routes per RBAC and tenant status | idle 12 h / absolute 7 d |
| P | Platform Admin, MFA completed | platform identity, **no tenant context** | platform routes per platform permission; never tenant data directly | idle 4 h / absolute 12 h |
| S | Platform Admin under an active support grant | grant id, tenant (+ company scope), read-only permission set | allow-listed reads only, §4.8 | ends at grant expiry/revocation/termination or P logout, whichever first |
| E | Platform Admin (or tenant admin, if tenant MFA is made mandatory) who has proven password/bootstrap but not yet enrolled/confirmed MFA | identity + enrolment purpose only, **no context, no permissions** | MFA enrol/confirm, logout, and a minimal "enrolment required" status response — nothing else | idle 15 min / absolute 60 min (proposed design values) |
| MFA challenge | identity that has proven password and has an active factor | challenge id only, not a session | MFA challenge completion only | minutes, single-purpose, rate-limited |

A cookie of one type never authenticates another surface: distinct cookie names and path scopes, and the server checks the stored record type on every request. Wrong-type presentation is rejected (401/403) with no fallback. An E session or an MFA challenge calling any other route is rejected and audited in aggregate.

### 4.4 Platform Admin identity, MFA bootstrap, enrolment, and recovery

This section removes the v2.5 circular dependency. The rule that creates the problem is kept — **no usable platform session without enrolled MFA once the system holds real data** — and the missing path to enrolment is specified instead of weakening the rule.

#### 4.4.1 Account states

`platform_admins.status` moves only through these states, each transition audited (§4.4.6):

```text
bootstrap_pending ──(bootstrap token + password set)──▶ mfa_enrolment_pending
invited           ──(invitation token + password set)─▶ mfa_enrolment_pending
mfa_enrolment_pending ──(E session: enrol)──▶ mfa_confirmation_pending
mfa_confirmation_pending ──(E session: valid TOTP code)──▶ active
mfa_confirmation_pending ──(pending secret expires / re-enrol)──▶ mfa_enrolment_pending
active ──(MFA reset by second admin / break-glass, §4.4.5)──▶ mfa_enrolment_pending
any ──(disable by another admin)──▶ disabled ──(re-enable)──▶ mfa_enrolment_pending
```

Only `active` accounts can obtain a P session, hold effective platform permissions, approve anything, or start a support session. Permissions may be recorded on a non-active account but are inert until activation. Disabling an account revokes its P and S sessions immediately, terminates its active support grants (§4.8), and removes it from any not-yet-executed deletion quorum pending re-approval (§4.9). No account can disable, re-enable, or reset MFA for itself.

#### 4.4.2 First-admin bootstrap (no Platform Admin exists yet)

1. Bootstrap is an **operator procedure, not a public route**. It is available only while zero Platform Admin accounts have ever been activated, is disabled by default in a running production deployment, and is enabled only by an explicit deployment/operator action recorded outside the application (who enabled it, when, for which email). Who the bootstrap custodians are, and whether enabling requires two people, is an **OPEN founder decision**; the mechanism below assumes a custodian decision exists before production.
2. The procedure creates exactly one `bootstrap_pending` account bound to a named email and one `platform_bootstrap_tokens` row: a random value of at least 256 bits, stored only as a hash, single-use, bound to that account and email, with a short expiry (proposed design value: 60 minutes). The plaintext token is shown once to the operator through the operator channel and delivered to the named person out of band; it is never emailed by the application, never logged, and never written to audit.
3. Redeeming the token requires setting a password meeting §4.5 policy in the same step. On success the token is consumed atomically (a second redemption, even concurrent, fails), the account moves to `mfa_enrolment_pending`, and an **E session** is issued. No P session is issued.
4. If the token expires unused, a new one may be issued only by re-running the operator procedure, which invalidates any prior unconsumed token for that account. Once any account reaches `active`, the bootstrap path refuses to run; later admins are created only by invitation (§4.4.3). Re-opening bootstrap after all admins are disabled is the break-glass case in §4.4.5, not a silent reuse of this path.
5. Bootstrap attempts (success, failure, expiry, refusal because an active admin exists) are rate-limited where a network surface exists and always written to platform audit with actor type `operator_bootstrap` and no secret material.

#### 4.4.3 Invited Platform Admins

An `active` Platform Admin holding `platform.admin.manage`, in a P session with recent MFA step-up (proposed design value: MFA re-confirmed within 15 minutes for admin-management and deletion-approval actions), invites a new admin by email. The invitation is a hashed, single-use, email-bound token with a short expiry (proposed design value: 72 hours, as tenant invitations), sent via outbox. Accepting it sets a password and issues an E session exactly as in §4.4.2 step 3. There is no self-registration and no tenant-invitation path into `platform_admins`. Inviting, accepting, expiring, and revoking an admin invitation are platform-audited, and other active admins are notified.

#### 4.4.4 Enrolment and confirmation under an E session

1. The E session (§4.3) can call only: MFA enrol, MFA confirm, logout, and the minimal enrolment-status response. It carries no tenant context and no platform permission, and every other route rejects it. This is what breaks the circle: password (or bootstrap/invitation token plus password) proves enough to *enrol*, never enough to *operate*.
2. **Enrol** requires password re-confirmation, generates a fresh TOTP secret, stores it encrypted with the separate MFA key (§7) in `pending` state with its own short expiry (proposed design value: 15 minutes), and returns the provisioning URI/secret once. Re-enrolling invalidates the previous pending secret. Enrolment attempts are rate-limited and audited; the secret never enters logs or audit.
3. **Confirm** requires a valid TOTP code from the pending secret within its expiry and the allowed clock-drift window. On success, atomically: the factor becomes `active`, recovery codes are generated (shown once, stored only hashed, single-use), the account becomes `active`, the E session and any bootstrap/invitation token are revoked/consumed, and platform audit records activation. The person must then log in fresh with password + MFA to obtain a P session; confirmation never upgrades an E session in place into a P session.
4. On failed confirmation the pending secret remains usable only until its expiry or an attempt limit (proposed design value: 5 attempts), after which it is invalidated and enrolment restarts. If the E session expires first, the person logs in with password again and receives a new E session (still no P session) until enrolment completes.
5. MFA disable is forbidden for an `active` Platform Admin. There is no "skip for now", no grace-period P session, and no route by which a P session exists before activation. Development/test environments may seed admins through the same bootstrap path with generated data; a test-only bypass flag in production configuration is forbidden.

#### 4.4.5 Recovery: password, lost MFA, and sole-admin break-glass

- **Password recovery** uses the hashed single-use token mechanism of §4.5 on a separate platform surface with stricter rate limits and a uniform response. It resets only the password: all P/S/E sessions of the account are revoked, other active admins are notified, and the next login still requires MFA (or enrolment via E session if the account is not yet `active`). Password recovery never resets, bypasses, or re-enrols MFA.
- **Lost MFA with another active admin available:** a second `active` admin (never the account holder) initiates MFA reset with step-up MFA and a recorded reason. Atomically: the old factor and all recovery codes are revoked, all P/S/E sessions are revoked, active support grants held by the account are terminated, the account returns to `mfa_enrolment_pending`, and the holder is notified out of band and by email. The holder then re-enrols through password login → E session → §4.4.4. A recovery code, if used instead, is single-use, rate-limited, audited, notifies other admins, and forces re-enrolment of a fresh factor before a P session is issued — a recovery code alone never yields a standing P session without a new factor (proposed; founder decision OPEN if a different recovery-code policy is wanted).
- **Sole admin has lost MFA (break-glass):** there is no in-application self-service path, by design. Recovery requires the documented operator break-glass procedure: out-of-band identity verification, authorization by the named custodians, and a time-boxed operator action that returns the account to `mfa_enrolment_pending` and revokes all its sessions. Who the custodians are, what evidence suffices, and whether two custodians must concur are **OPEN founder decisions** that must be closed before production; until then this path is specified as a mechanism with unfilled authority, and no production launch may assume it. Every break-glass use is platform-audited when the application next runs and also recorded in the external operator record, because an attacker with server access could otherwise erase the only trace (residual risk §12).
- MFA reset, recovery-code use, and break-glass are notified to all other active admins and are mandatory platform-audit events.

#### 4.4.6 Audit for this section

Bootstrap enable/issue/redeem/expire/refuse, admin invite/accept/expire/revoke, E-session issue, enrol, confirm success/failure, activation, password recovery request/completion, MFA reset, recovery-code use, break-glass, disable/re-enable: each writes a platform-audit event with actor type (`operator_bootstrap`, `platform_admin`, `system`), target account, result, and reason where applicable — never a password, token, TOTP secret, or recovery code. An audited transition that cannot write its audit event fails closed (§7.1).

### 4.5 Invitations, recovery, suspension, login limits (tenant identity)

- Provisioning/invitation: single-use hashed token, proposed expiry 72 hours for invitations and 60 minutes for recovery, sent by mail via outbox, never in logs. Accepting an invitation links an existing identity or creates one with a password, and activates exactly one membership.
- Recovery: uniform response revealing nothing about email existence, hashed single-use token; success revokes all identity sessions and is audited. Recovery never changes MFA state (§4.6).
- Passwords: Argon2id with parameters fixed by measurement on the target server (memory/time/parallelism), proposed minimum length 12 characters, breached-password list check if available without sending the password to a third party, no composition rules.
- Proposed login rate limiting: progressively delayed failures by account + IP, temporary lockout after a threshold, audit alerting; numeric values are fixed before the pilot and tested against both abuse and legitimate lockout.
- Identity/membership/tenant suspension: §4.7. Every sensitive act is audited: login success/aggregated failure, invitation, recovery, context switch, role/scope change, support grant lifecycle, suspension, download-token issue/redemption (§8.2), deletion preparation/approval/cancellation (§4.9).

### 4.6 MFA (tenant)

- `mfa_factors` is a **mandatory Phase 1A table**, because Platform Admin MFA is mandatory before production. The v2.4 contradiction — conditional table, unconditional routes — remains removed.
- Proposed policy: **TOTP mandatory for Platform Admin before any production use (§4.4); optional for tenant admins in Phase 1A with a mandatory-enrolment gate before a live pilot if the founders so decide.** Tenant MFA scope and obligation remain a founder decision (OPEN); the routes and table exist either way so the decision changes policy, not schema. If tenant MFA is made mandatory for a role, the same E-session enrolment pattern (§4.4.4) applies to that role — a tenant admin must never face the circular dependency either.
- Self-service MFA routes require an authenticated session plus password re-confirmation, are rate-limited, and are audited. Enrolment is two-step (enroll → confirm with a valid code) before the factor becomes active; disabling requires password + current code, and is forbidden for Platform Admin while the account is `active`.
- TOTP secrets are encrypted with a separate key; recovery codes are hashed and single-use. If tenant MFA is deferred, the written compensation is: strong passwords, rate limiting, new-login notification, and shorter admin sessions.
- Login with MFA enrolled returns a challenge state, not a full session: the session is issued only after the second factor succeeds; challenge attempts are rate-limited and audited, and a challenge cannot call any other route.

### 4.7 Tenant statuses and behaviour in Phase 1A

| Status | Login/read | Write | Export | Jobs | Support (§4.8) | Deletion (§4.9) |
|---|---|---|---|---|---|---|
| provisioning | owner by invitation only | provisioning only | no | provisioning/mail | no grant lifecycle; platform ops metadata only | no |
| active | per RBAC | per RBAC/limits | yes | yes | full lifecycle with two-sided approval | no preparation |
| suspended | admin read only (proposed) | no, except control-plane exceptions below | yes | stopped except export/grant expiry/token cleanup | full lifecycle; S read-only as always | no preparation; cancel first |
| cancelled | read/export within an announced window | no, except control-plane exceptions below | yes, within window | export/deletion preparation | full lifecycle within window | preparation allowed |
| retention | no business login | no | by documented platform request only | deletion preparation | no new/continued access; existing grants terminated on entry | preparation allowed |
| deleted | no | no | no | no | none; all grants terminal | certificate/metadata only |

**Control-plane exceptions** are the only writes allowed while `suspended`, and while `cancelled` within its window, each individually permissioned and audited: requesting, platform-accepting (naming the operator), approving, rejecting, revoking, starting, continuing, and ending a support grant (§4.8); requesting an export and issuing/redeeming its download token (§8.2); and acknowledging cancellation/deletion notices. They exist so a tenant can always get help, get its data out, and withdraw consent; they never include business-data writes, role/membership changes, or settings changes. Any other write while suspended/cancelled fails with `tenant_suspended`/conflict behaviour as defined in the API contracts companion.

Status transitions are platform acts with dedicated permissions (suspend/reactivate/cancel are distinct; deletion preparation/approval are distinct again, §4.9), a recorded reason, tenant notification via outbox, and audit in both stores where the tenant still exists. Entering `retention` or `deleted` revokes all tenant, support, and download-token access (§4.8, §8.2). Reactivation from `suspended` does not resurrect expired/revoked grants, sessions, or tokens. Retention/deletion durations and the export window are OPEN legal/commercial decisions. Phase 1A builds the status mechanism, export, and deletion preparation; it does not execute final deletion of real data before a policy, legal review, and the §4.9 approvals.

### 4.8 Break-glass support grants and the support session (S)

#### 4.8.1 Grant model and two-sided consent

A support grant is a tenant-scoped record (`support_access_grants`) naming: tenant, optional single company scope, the named Platform Admin operator who may use it, reason/ticket reference, the explicit read-only permission subset requested, requested duration, requester (tenant member or Platform Admin), tenant approver, platform accepter, and the timestamps/expiries below. **Both sides must consent before any tenant data is read:**

- If a tenant member requests support (`support.request`), a Platform Admin must first accept it and name the operator; only then can tenant approval complete, so the approver sees the named operator. The requesting tenant member cannot be the sole consent — a second tenant member holding `support.approve` must approve, unless the founders decide a single-admin-tenant exception in writing (OPEN; no silent exception is built).
- If a Platform Admin requests support (`platform.support.grant`), creation records platform acceptance and must name the operator; a tenant member holding `support.approve` must then approve that named operator and exact scope/set/duration. A Platform Admin can never approve on the tenant's behalf, and tenant approval cannot be inferred from a ticket, email, or silence. Changing the operator or widening scope/set/duration after approval requires a new grant.
- The operator who will hold the S session is named in the grant. A different operator cannot use another operator's grant; transfer means a new grant.
- Duration is capped (proposed design value: maximum 4 hours of active access from first start; the cap is a founder/operations decision, OPEN). Approval itself expires if not started (proposed design value: 24 hours from tenant approval). A grant is started once; ending S ends the grant with no re-entry. Extension, another company, or a different operator is a new grant with fresh two-sided consent, never an in-place prolongation.

#### 4.8.2 Grant states and transitions

```text
requested ──(platform accept naming operator, then tenant approve)──▶ approved ──(named operator start, once)──▶ active
requested ──(either side declines / requester withdraws)──▶ rejected / cancelled
approved  ──(approval window lapses)──▶ expired        approved ──(revoke)──▶ revoked
active    ──(operator end / tenant revoke / platform end)──▶ ended / revoked
active    ──(grant expiry reached)──▶ expired
approved|active ──(tenant enters retention/deleted, operator disabled,
                   scoped company archived, tenant deleted)──▶ terminated
```

Every transition records actor, reason, and timestamp, writes a `support_access_events` row plus tenant-visible audit and platform audit, and notifies the other side via outbox. Terminal states (`rejected`, `cancelled`, `revoked`, `ended`, `expired`, `terminated`) never return to a live state; renewed access is a new grant. Expiry is enforced on every S request against the stored expiry, not only by the `support_grant.expire` job (§1.3).

#### 4.8.3 Lifecycle by tenant status

| Tenant status | Request | Approve / accept | Activate (start S) | Continue active S | Revoke / end |
|---|---|---|---|---|---|
| provisioning | no | no | no | n/a — none can exist | n/a |
| active | yes | yes | yes | yes, per-request revalidation | yes, either side, any time |
| suspended | yes (control-plane) | yes (control-plane) | yes | yes; read-only as always; suspension for abuse may be paired with platform revocation | yes, either side, any time |
| cancelled | yes, within export window (control-plane) | yes | yes | yes, within window | yes, either side, any time |
| retention | **no** | **no** | **no** | **no — entry into retention terminates approved and active grants** | already terminated; revocation record remains visible in audit |
| deleted | no | no | no | no | n/a — all grants terminal |

Notes that bind the table:

- `provisioning` support is limited to platform operations metadata (provisioning state, job errors without customer content). If provisioning fails in a way that seems to need tenant data, the remedy is fixing provisioning or re-provisioning, not an S session into a half-created tenant. Any exception is an OPEN founder decision, not built silently.
- `retention` legal verification, if ever required, is **not** a support session: it is a separate documented platform/legal process with its own authorization (OPEN legal decision). No S session may be created or continued in retention under a "legal" label.
- A status transition into `retention` or `deleted` terminates grants and revokes S sessions and download tokens in the same transaction as the status change where possible, and in all cases per-request revalidation (§4.8.4) denies the next S request. A transition `active → suspended` or `→ cancelled` does not by itself terminate a grant, because help during suspension/cancellation is a designed use; the tenant's revocation right is unaffected.
- Reactivation, or return from `cancelled` by a new agreement, never resurrects a grant in a terminal state.

#### 4.8.4 Backend read-only enforcement for S

Read-only is a property of the backend, enforced in depth; hiding buttons in the UI and rejecting non-GET methods are necessary but **not sufficient**:

1. **Operation allow-list.** The server holds an explicit allow-list of operations an S session may invoke (read operations within the grant's company scope). Anything not on the list — including any write use case, context switch, grant approve/revoke/extend, export creation, settings change, membership/role change, and platform routes — is denied before business logic, whatever HTTP method or route alias reaches it. A newly added route is denied to S by default until it is classified read-only and added to the list with tests.
2. **Permission intersection.** Effective S permissions are the intersection of the grant's approved read-only subset and a fixed read-only permission catalogue. A grant can never contain a write permission; a request naming one is rejected at request time, not trimmed silently. Default exclusions even from the read catalogue (proposed; catalogue detail OPEN): tenant audit-log read and membership contact details beyond what the ticket needs; including either requires it to be named in the grant and approved as such. File/export download and export creation are not grantable to S at all in Phase 1A — no grant field can include them; allowing S download would require a founder decision and contract amendment (OPEN).
3. **Per-request revalidation.** Every S request re-checks, server-side: session type is S and bound to this grant; grant is `active` and unexpired; operator account is `active`; tenant status permits continuation (§4.8.3); company scope matches the resource; permission is in the intersection. Revocation, expiry, termination, operator disablement, or entry into retention therefore takes effect on the **next request**. A response already fully sent cannot be recalled, and this specification does not claim otherwise.
4. **Read-only database transaction.** Tenant-data reads for S run in a transaction explicitly set read-only, with the normal transaction-local tenant/company context (§5.4), so an attempted write fails at the database even if application checks are bypassed by a bug. Because a read-only transaction cannot append audit, the support-access event/audit append happens in a separate short insert-only transaction **before** the data read is released; if the audit append fails, the read is denied (fail closed, §7.1). No other write path is opened for S by this exception.
5. **No side-effecting reads.** Allow-listed read operations must be side-effect-free apart from the audit/event append above. In particular, an S session can neither mint nor redeem a download token in Phase 1A (§8.2), under any grant.
6. **Session separation.** Starting S requires a P session, an `approved` grant naming this operator, and step-up MFA if the P session's MFA is stale (proposed design value as §4.4.3). S has its own cookie/record; the P session reaches no tenant data while S exists or otherwise. Ending S, P logout, grant expiry/revocation/termination, or operator disablement revokes S immediately. Ending support returns the operator to no tenant context; it never restores a previous tenant session.
7. **Visibility.** Every S start/end and every sensitive read writes a support event and tenant-visible audit naming operator, grant, resource type, and result. The tenant can list all grants and their states (`support.read`) at any time the status table permits login/read, and the trace remains in tenant audit after the grant ends.

### 4.9 Tenant deletion preparation, independent approvals, execution authorization

Final deletion is irreversible and legally governed; Phase 1A builds preparation and approval machinery only. **No route, job, or operator procedure in Phase 1A executes final deletion of a real tenant.** The states below are nevertheless fully specified now so that preparation cannot drift into execution by accident.

#### 4.9.1 Preparation

- Preparation may start only for a tenant in `cancelled` or `retention` (§4.7), by a Platform Admin holding `platform.tenant.deletion_prepare` with step-up MFA, a recorded reason, and an idempotency key. It is never available under the suspension or cancellation permission.
- Preparation produces a versioned `data_deletion_jobs` record containing: tenant, preparer, reason, a scope inventory (Phase 1A tables/rows in scope, files/objects in scope, and an explicit statement of what is **not** immediately erasable — notably backups, which expire only under the backup-retention policy, and platform audit/deletion certificate metadata retained under legal policy), the final export reference with manifest hash (§8.2) or a recorded tenant waiver of final export where legally permitted (OPEN legal decision), and a preparation content hash binding all of the above.
- Preparation runs as the `tenant.deletion_prepare` job for export/inventory generation; the job prepares and reports, it never deletes tenant data. Tenant notification is sent via outbox where a tenant contact still exists. Preparation states: `preparing → prepared → pending_approval`, or `failed`/`cancelled` (§4.9.4). A failed or superseded preparation cannot be approved; re-preparation creates a new version with a new content hash.

#### 4.9.2 Independent approvals — no self, no duplicate

- Execution readiness requires **two independent Platform Admin approvals** (proposed quorum carried from v2.5; founder/legal confirmation OPEN) recorded as `deletion_approvals` rows. Each approver must: hold `platform.tenant.deletion_approve`, be an `active` account, present step-up MFA, record a reason, and approve the exact preparation version and content hash presented.
- **No self-approval:** the preparer/requester of that preparation version cannot approve it, even holding the approval permission. The backend rejects the attempt; it is not merely hidden in the UI.
- **No duplicate counting:** a uniqueness constraint on (deletion job, preparation version, approver) makes a second approval by the same account impossible to count twice. A repeated submission with the same idempotency key replays the original result; a repeated submission as a new request returns conflict and does not advance the quorum.
- Approvals bind to the preparation content hash. Any material change — new final export, changed scope inventory, tenant status change, legal hold asserted, preparer change, or re-preparation — invalidates existing approvals for execution purposes and returns the job to `pending_approval` against the new version/hash. Invalidated approvals remain in audit history; they are never deleted or rewritten.
- Approvals expire (proposed design value: 7 days from preparation becoming `pending_approval`; duration OPEN legal/operations decision). Expired approvals do not count toward quorum and cannot be refreshed in place; approval after expiry requires the job to be re-presented (and re-prepared if the export/inventory is stale).
- Tenant-side acknowledgement, where the legal framework requires it, is recorded separately and never substitutes for a platform approval; a tenant admin holds no deletion-approval permission.

#### 4.9.3 Execution authorization — separate, expiring, single-use, not bankable

- When quorum is met against a current, unexpired preparation version, the system records an **execution authorization**: a distinct state/record bound to tenant, job, preparation version, content hash, the two approvers, issue time, and a short expiry (proposed design value: 72 hours; OPEN). It is single-use and is not a standing permission.
- In Phase 1A this authorization **executes nothing**: there is no execution route/job to present it to. It records that preparation and approvals were completed and verified at that time. If a later phase is legally authorized to execute deletion, it must revalidate or reissue authorization at that gate — an expired, cancelled, or Phase 1A-era authorization must never be honoured as execution authority later.
- The future execution contract is fixed now only to prevent drift (all OPEN until that gate): executor distinct from preparer and both approvers; step-up MFA; re-check of authorization expiry/cancellation, content hash, tenant status, and legal hold at execution start and before each batch; idempotent, resumable batches; a `deletion_certificates` record stating scope deleted, scope retained and why (backups until retention expiry, certificate/audit metadata), timestamps, and actors; tenant status moves to `deleted` only on verified completion.

#### 4.9.4 Cancellation and invalidation

- A preparation, pending approval, or execution authorization may be cancelled by a Platform Admin holding the proposed dedicated `platform.tenant.deletion_cancel` permission, with step-up MFA, a recorded reason, and an idempotency key. Whether the preparer may cancel their own preparation is OPEN and expressed through permission assignment, not invisible behaviour. Cancellation invalidates all approvals and any execution authorization for that version, notifies the tenant where a contact exists, and is audited in platform audit and, while the tenant exists, tenant audit. A cancelled version can never be approved or executed; starting again means a new preparation version.
- Automatic invalidation (same effect as cancellation, actor `system`): tenant leaves `cancelled`/`retention` (e.g. reactivation by new agreement), legal hold is asserted, final export is superseded, preparation/approval/authorization expiry passes, or an approver account is disabled before execution (authorization suspended pending fresh approval rather than silently standing on a disabled approver — proposed; OPEN).
- Cancellation is idempotent: repeating it against an already-cancelled/expired version returns the recorded terminal state without new side effects.

## 5. PostgreSQL and tenant isolation

### 5.1 Schemas, keys, constraints

- One `public` schema in Phase 1A (proposed; no schema per tenant or module); ownership is by package and table register, not by schema. The PostgreSQL version is pinned before code.
- Server-generated UUID primary keys for every entity; no exposed global sequence identifier. Standard columns: `id, created_at, updated_at, created_by, updated_by, version` (optimistic locking where concurrent edit is possible), status/archive per entity. No hard deletion of tenant data in normal application paths; archive/disable instead.
- Every T table carries `tenant_id NOT NULL` and a unique key `(tenant_id, id)`. Every TC table carries `tenant_id, company_id NOT NULL`, a key `(tenant_id, company_id, id)`, and composite foreign keys to `(tenant_id, company_id, id)` in the target, making cross-tenant/company linkage physically impossible. T* tables carry `scope_type` with the constraint that `company_id` is present if and only if `scope_type='company'`. `download_tokens` additionally binds actor/session/resource/purpose (§8.2); `deletion_approvals` (PG) carries the uniqueness constraint of §4.9.2 and a foreign key to the deletion job and preparation version; `platform_bootstrap_tokens` stores only a token hash, account binding, expiry, and consumption state.
- Uniqueness examples: `users(email_normalized)`, `companies(tenant_id, code)`, `branches(tenant_id, company_id, code)`, `memberships(tenant_id, user_id)`, `roles(tenant_id, code)`, `idempotency_keys(tenant_id, scope_type, company_id, operation, key)` with documented handling of empty company via constraint/partial index, `sessions(token_hash)`, `invitations(token_hash)`, `download_tokens(token_hash)`, `platform_bootstrap_tokens(token_hash)`, `deletion_approvals(deletion_job_id, preparation_version, approver_id)`.
- Indexes start with scope: `(tenant_id, company_id, status, created_at)` or `(tenant_id, status, created_at)`; an index without a real query is forbidden. Partial indexes for live statuses when measured.
- Check constraints for statuses, positive values, limits, and ranges; sensitive status transitions are guarded in the application plus constraint/trigger where the table register says so. Audit: insert-only grant for the application role plus a trigger rejecting update/delete (§7.1).

### 5.2 Phase 1A tables: isolation, policy, negatives

Policy codes follow the database architecture register: `P-PG / P-ID / P-T / P-T* / P-TC`; RLS is enabled and `FORCE`d on T/TC/T*.

| Group | tenant/company | Policy | Mandatory negatives |
|---|---|---|---|
| tenants/permissions/platform_audit/platform_jobs/templates/backup/restore/deletion_certificates/deletion_approvals | no/no (PG) | platform/service role only; tenant user reads nothing except public permission definitions; `deletion_approvals` never tenant-readable | tenant member reading/writing PG fails |
| users/sessions/platform_admins/reset/mfa/login_attempts/bootstrap_tokens | identity (ID) | own row / identity service; a session context opens nothing else; bootstrap token hashes readable only by the identity bootstrap path | session A reads identity B, another session token, any bootstrap token |
| companies/memberships/roles/role_permissions/membership_roles/entitlements/limits/lifecycle/support/tenant settings/invitations/deletion_jobs | tenant yes, company no | `tenant_id` = context | read/write/link another tenant, missing context |
| branches/scopes/company_settings | tenant+company yes | both = context, composite FK | sibling company, another company's branch, forged scope |
| tenant audit/idempotency/outbox/jobs/attachments/export/notifications/download_tokens | tenant yes, company by explicit scope | T* | company scope without company, another company, foreign download, another actor's download token, any Phase 1A deletion-execution path |

Platform-initiated access to a single tenant's T/TC/T* rows (support grant creation/acceptance, deletion preparation, entitlement update) sets transaction-local context to **that one tenant only after platform authorization**, under the same RLS policies; there is no platform-wide bypass context and no query that scans tenant tables across tenants in normal operation. Every future table joins this denominator, the table register, the grant inventory, and the matrix before build; a table with no matrix cell is an incomplete gate.

### 5.3 Minimum-privilege database roles and grant inventory

| Role | Used by | Privileges | Forbidden |
|---|---|---|---|
| `erp_owner` | migration only | schema/table owner | no app/worker connection, no interactive production login |
| `erp_app` | API | table- and policy-scoped SELECT/INSERT/UPDATE/DELETE per grant inventory, audit insert-only | not owner, no BYPASSRLS/SUPERUSER/CREATEROLE/CREATEDB/REPLICATION, no DDL |
| `erp_worker` | jobs | as app, scoped to job/export/mail/cleanup tables | same prohibitions, no unscoped full scan |
| `erp_migrate` | cmd/migrate | DDL and classified backfill | no running service, short-lived audited credential |
| `erp_backup` | backup/restore | backup read / restore into target environment | no interactive business read, no application use |
| `erp_maintenance` | emergency only | read first; write only with plan, approval, expiry | no permanent developer grant, no unrecorded use |

- Grants are **per table, per operation, from a written inventory** checked in CI against the live catalogue: no blanket `ALL TABLES` grants, no PUBLIC grants (revoked and verified), PG platform tables not granted to tenant-facing paths beyond the narrow identity/platform use cases that own them, token-hash columns reachable only through their owning identity/files paths, audit insert-only for `erp_app`/`erp_worker`. A grant not in the inventory, or an inventory entry with no owning use case, fails the gate.
- No `SECURITY DEFINER` in Phase 1A by default; any exception is inventoried, owned by a non-application role, pins `search_path`, checks context, and revokes EXECUTE from PUBLIC. No views in Phase 1A; if later needed, `security_invoker` plus classification.
- Role membership is inventoried transitively: `erp_app`/`erp_worker` must not inherit owner, BYPASSRLS, or maintenance privileges through any group role. The support read-only property (§4.8.4) is achieved with a read-only transaction under `erp_app`, not by granting `erp_app` membership in a more powerful role.

### 5.4 Complete context lifecycle and fail-closed behaviour

```text
HTTP → TLS/rate limit → session cookie (hash) → identity, membership, tenant status
→ one active context from session → RBAC + entitlement/limit → use case
→ transaction: SET LOCAL tenant/company/actor/membership → RLS/composite FK
→ audit + outbox in the same transaction → commit → response revealing nothing foreign
```

- Missing/contradictory context, disabled membership, wrong session type (including E/challenge outside their surfaces, S outside its allow-list), or write to a suspended tenant outside §4.7 exceptions: rejected before business SQL. A query with no context on a T/TC/T* table returns zero rows or fails by policy; it never opens everything.
- Connection pool: context is transaction-local only, verified on connection checkout and return; tested by forcing one connection through A, then B, then no context, then after rollback/timeout/cancellation. Read-only transaction state for S must likewise not leak to the next user of a pooled connection, in either direction.
- Jobs: payload carries `tenant_id`, scope, company, system/membership actor, and idempotency key; the worker verifies, sets context, and re-checks status/entitlement before effect. A job with no context, or a company not belonging to the tenant, is dead-lettered with an alert, never executed. Expiry/cleanup jobs never extend access (§1.3).
- Files/export: membership, permission, and status checked at request, at download-token issue, and again at every download request (§8.2); a download token is never inherited across sessions or actors.
- Reports/search/cache: outside Phase 1A; no hidden surface. Logs carry no business content. Backups are a platform catalogue, not browsable content. Support uses a normal read-only tenant context.

### 5.5 Transactions, concurrency, and idempotency

- Default PostgreSQL isolation with explicit row locks: limit/counter rows on company/branch/membership creation, provisioning/invitation row on acceptance, bootstrap/invitation token row on redemption, pending MFA factor on confirmation, support grant on approval/activation/revocation/expiry, export request on generation, download token on redemption, deletion job on approval/cancellation/authorization. A fixed documented lock order per multi-row path.
- Serialization/deadlock conflicts: bounded retry at the use-case boundary under the same idempotency key; short announced lock/transaction timeouts as design values.
- Idempotency: scope `(tenant, scope/company, operation, key)` for tenant operations and `(platform, operation, key)` for platform operations (provisioning, support-grant creation, deletion preparation/approval/cancellation), plus payload hash, state, result reference, and proposed 30-day retention for non-financial Phase 1A operations; same key and payload replays the result, different payload returns 409, same key in flight returns 409 with retry guidance as defined in the API contracts companion. Idempotency never substitutes for authorization: a replay is returned only to an actor still authorized for that operation, and approval idempotency never lets one approver count twice (§4.9.2).
- Optimistic concurrency: mutable resources carry `version`; a stale-version write returns conflict with no silent last-write-wins. Support-grant, tenant-status, and deletion-job transitions are version-checked so concurrent approve/revoke, suspend/activate, or approve/cancel resolve to exactly one winner, with the loser receiving conflict and both attempts audited where sensitive.

### 5.6 RLS threat model — protection boundary and residual risk

This section states the limit plainly. Any wider wording in any document must be corrected before approval.

**How the mechanism works.** Policies compare `tenant_id` to a custom setting (e.g. `current_setting('app.tenant_id')`) that the application sets transaction-locally from the verified session context. `SET LOCAL` bounds the value's lifetime to the transaction and, with pool verification and testing, prevents context leaking between pooled connections.

**What it protects against.** A developer forgetting `WHERE tenant_id = ...` in an otherwise correct application query (its primary purpose, together with composite FKs); a client submitting another `tenant_id` in body or path, provided context is never built from it (§4.2); and, partially, pooled-connection context leakage.

**What it does not protect against.** The custom setting is a value **controlled by whoever executes the query**. It is not a signed identity, not a secret, and not proof of membership. Any database session that can execute SQL and holds table privileges can run `set_config('app.tenant_id', '<any tenant>', true)` and then query that tenant. Therefore:

- **SQL injection** reaching arbitrary SQL execution under `erp_app`, compromise of the application server, or leakage of the database credential yields not one tenant but every tenant: the attacker sets context tenant by tenant and reads or modifies every table granted to the role, inserts forged audit rows if insert is granted, and steals session/token hashes if readable. RLS does not stop this attacker; it stops only queries that set no context or set it wrongly by accident. The §4.8 read-only transaction and §8.2 download-token checks are application/database-transaction controls under the same assumption; neither survives a compromised application role.
- A leaked owner/BYPASSRLS/maintenance role likewise bypasses the mechanism entirely — hence role separation, inventory, and short-lived audited credentials (§5.3).
- Any `SECURITY DEFINER` function, view without `security_invoker`, or transitive role membership can widen the surface unless inventoried and tested.

**The only correct formulation:** "RLS is a defence layer against application errors, forgotten predicates, and context leakage, within a threat model that assumes application code and the database credential are intact. It is not, by itself, protection against SQL injection or a compromised application role, and it does not by itself prevent arbitrary cross-tenant access." No absolute security claim ("zero leakage") is made anywhere in this package; acceptance is the measurable matrix in §9 with no open Critical/High finding.

**Defensible mitigation strategy.**

1. **Prevent SQL injection in the first place:** parameterised queries only; dynamic SQL and string-built queries forbidden in review and by automated check; allow-lists for sorting/filtering; no user input in table/column names; injection tests on every input surface.
2. **Shrink the application role's blast radius:** per-table, per-operation grants from the §5.3 inventory, never blanket grants; PG platform tables not granted beyond their owning paths; audit insert-only; token hashes readable only through narrow owning paths; `erp_app`, `erp_worker`, and platform/migration/maintenance roles separated; PUBLIC privileges revoked; the database network accepts connections only from the application tier.
3. **Context the client cannot forge:** derived server-side from session and membership (§4.2), transaction-local, verified on pool checkout/return, fail-closed with no context.
4. **Detection, not only prevention:** alerting on out-of-pattern context setting, anomalous bulk reads, and aggregated isolation denials; database logs for sensitive operations without business content.
5. **Optional future hardening, by explicit decision only:** database-verified signed context with a key the application does not hold, a connection broker issuing short-lived per-tenant credentials, or per-tenant database roles. Each is real operational complexity; none is built in Phase 1A without a founder decision and a threat model justifying it — but the residual risk of not building them must be accepted in writing, not hidden.

**Mandatory negative tests for this threat model** (in addition to §9): simulated injection in a test environment documenting that `set_config` under `erp_app` technically succeeds — recorded as accepted residual risk or remediated, never presented as an RLS success; automated catalogue check (no owner/BYPASSRLS/SUPERUSER/transitive membership, no PUBLIC grants, every table grant matches the approved inventory, no uninventoried `SECURITY DEFINER`); forced single connection A → B → no context → after rollback, timeout, and query cancellation, including read-only state; worker job with forged tenant payload; file/export token of another tenant or actor; expired/revoked support session; planted database credential in log/error/export must never appear.

**Residual risk statement.** After the mitigations above, the accepted residual risk is: *a successful SQL injection or application-role compromise exposes all tenants' Phase 1A data reachable by that role's grants.* Accepting this residual risk, or funding stronger isolation, is a founder decision recorded in §11. It is not decided by this document.

## 6. API and UI

Full contracts are in the API contracts companion: closed routes, a unified permission catalogue with every route reconciled to it, schemas, errors, pagination, idempotency, audit, rate limits, and examples. That companion is harmonized to §0.1 in this draft as a proposal: identity/platform-authentication surfaces express the distinct E session and bootstrap/invitation enrolment (§4.4), confirmation revoking E with fresh login for P, and never require a P session for MFA enrolment; support surfaces express two-sided named-operator consent, control-plane lifecycle while suspended/cancelled, the §4.8.3 matrix, and backend read-only S with no S download; file/export surfaces express backend-mediated download tokens (§8.2), the 24-hour export issue window (not a bearer link), and no direct signed URL; tenant-deletion surfaces express preparation, independent approvals, execution authorization, expiry, and cancellation (§4.9) with no execution route/permission/job in Phase 1A. Founder approval remains OPEN. The React UI displays what the server allows and explains refusals; hiding a button is not enforcement. Arabic RTL first; context switching issues a new session and a full reload. Platform console, tenant UI, support mode, and MFA enrolment screens are visually and session-wise separate, with the active session type unmistakable (§4.3).

## 7. Security, operations, environments

Details are in `PHASE_1A_SECURITY_OPERATIONS_v2.5.2.md`: secrets, passwords, sessions, TLS/encryption, files and upload, audit and monitoring (including audit integrity, §7.1), rate limiting, CORS/CSRF, dependencies, development/testing/staging/production environments and their data separation, bootstrap/break-glass operations, and fail-closed behaviour on missing context, permission denial, database outage, job retry, unavailable key, corrupted backup, and export failure.

### 7.1 Audit integrity and corrections

- Audit is append-only for every application and worker role: insert-only grant plus a trigger rejecting update/delete; no role in normal operation can rewrite history, including tenant admin and Platform Admin. This is integrity against normal application paths, **not** tamper-proofing against a compromised application role (which can insert forged events), the table owner, or server/DB compromise (§5.6, §12). No stronger claim is made. Tamper-evident anchoring (for example periodic hash-chained export to separate storage) is an OPEN decision; if adopted it must be specified and tested before any tamper-evidence claim.
- Corrections are **compensating events**, never edits: a mistaken or incomplete audit event is corrected by a new event referencing the original (`corrects_event_id`), stating reason and actor; readers see both. There is no audit "edit" or "delete" route or permission.
- Platform audit and tenant audit are separate stores with separate read permissions (`platform.audit.read`, `audit.read`); tenant audit never contains platform-internal detail, and platform audit reads of tenant-scoped events are themselves audited and tenant-visible where they concern that tenant. Support, deletion, and status events concerning a tenant are tenant-visible while the tenant exists (§4.7–§4.9).
- Audit events are written in the same transaction as the change they describe, with two specified exceptions: denied attempts (short separate transaction that cannot roll back the denial) and support-session reads (insert-only append before the read-only data read, §4.8.4). An audited operation that cannot write its audit event fails closed.
- Masking: before/after values are masked by field classification; passwords, tokens, secrets, TOTP secrets, recovery codes, and file content never enter audit. Planted-secret tests cover audit, logs, errors, and export.
- Mandatory audit events include: bootstrap/admin lifecycle and MFA enrolment/confirmation/reset/break-glass (§4.4.6), login/recovery/context switch, role/scope change, tenant status transition, support grant request/approve/accept/activate/read/revoke/end/expire/terminate, download-token issue/redemption/denial, export request/download, deletion preparation/approval/authorization/cancellation/invalidation, backup verification and restore exercise. Actor type distinguishes tenant member, Platform Admin, support session, enrolment session, operator bootstrap, and system job.

## 8. Backup/restore, tenant export and download, tenant PITR — separate capabilities

### 8.1 Full-platform backup and restore

Encrypted off-server backup of database, files, and configuration; keys recovered through a separate path; exercise in an isolated version-compatible environment; integrity, isolation, audit, and job verification; measured time and data loss. Acceptance covers database, files, required configuration, encryption-key recovery, application/data/schema version compatibility, and post-restore integrity verification. Proposed design values before the hosting/RPO/RTO decision: daily full backup plus WAL/incremental where the provider allows, 30-day retention, an exercise before the pilot and periodically after; no contractual RPO/RTO before measurement and approval.

Restore consequences are specified, not assumed away: restored sessions (T0/T/P/S/E), MFA challenges, bootstrap/invitation/recovery tokens, and download tokens are revoked or invalidated on restore and never silently become live again; support grants restored in `approved`/`active` state require fresh activation checks and are terminated if their expiry passed during the outage; deletion approvals/authorizations restored from backup are revalidated against current preparation hash and expiry before they count for anything (§4.9). A restore never overwrites production as its exercise, and a corrupted backup or missing key fails closed without opening isolation.

### 8.2 Tenant export and backend-mediated download (files and exports)

**Export.** A ZIP containing `manifest.json` (scope, schema version, timestamp, row counts, SHA-256 hashes), JSON/CSV tables for Phase 1A entities, attached files, tenant audit, settings, and memberships/roles — without passwords, session tokens, MFA secrets, or other secrets. Generated by a context-bound job with a declared consistent snapshot; checked at request; failure is announced and never yields a downloadable partial file. Export remains available to suspended/cancelled tenants per §4.7. The export object is available for download-token issue during an announced window (proposed design value: 24 hours from ready), after which the object is deleted by job and issue/redemption fail; the window governs token issue eligibility only, is not a link lifetime or bearer link, and does not extend any token (proposed token lifetime: 5 minutes, single-redemption).

**Download is backend-mediated. There is no direct signed-URL download for tenant files or exports in Phase 1A (proposed; any change is a founder decision with the honesty rule below).**

1. **Token issue.** An authorized tenant actor (T session with `file.download`/`export.download`; S, P, and E can never issue or redeem in Phase 1A, §4.8.4) requests download of a named resource. The backend checks session type, membership, permission, tenant status (§4.7: export download permitted while suspended/cancelled within window; generic attachment download follows read permission and status), and resource state, then issues a download token: random value of at least 256 bits, stored only as a hash in `download_tokens`, bound to actor, session record, tenant/company scope, resource type and id, and purpose, with a short expiry (proposed design value: 5 minutes) and single-redemption semantics. Issue is audited. A notification email never contains a direct file link; it links to login/authorization, after which a token may be issued.
2. **Redemption checked on every request.** Presenting the token does not by itself authorize anything. On each download request (including each range/resume request, which requires a fresh token if the prior one was consumed) the backend re-checks live state: token hash exists, unexpired, unrevoked, unconsumed; bound session still valid and of the bound type; membership/grant still active; permission still held; tenant status still permits this download; resource still exists and is not archived/deleted/expired. Only then does the backend stream the object (proxying storage) with `Content-Disposition: attachment` and a safe content type, marking the token consumed atomically under lock so concurrent redemption yields exactly one success. Redemption and denial are audited.
3. **Revocation and suspension effect.** Revoking a token, revoking/disabling the bound session or membership, removing the permission, terminating the support grant, or moving the tenant to a status that forbids the download takes effect on the **next download request**, because every request re-checks live state. It does not recall bytes already streamed in a response in progress, and no wording in this package claims otherwise.
4. **Signed-URL honesty rule.** If a future decision introduces direct object-storage signed URLs (for example redirecting after the backend check to a very short-lived signed URL for performance), then unless provider revocation is implemented **and proven by test**, the only guaranteed bound is expiry: suspension, membership revocation, permission removal, and grant termination must not be claimed to revoke an already-issued signed URL before it expires. Any such design must state its maximum signed-URL lifetime as an accepted exposure window, keep it as short as the provider allows, and record the residual risk in §12. Phase 1A as specified here does not take that exposure.
5. **Upload side (unchanged in substance).** Tenant-prefixed generated storage keys, T* metadata with SHA-256, temporary/committed/archived states, size/type allow-list with extension and magic-content checks, no execution, orphan cleanup, archive-then-delete after announced retention. Object keys are never authorization: knowing a key grants nothing without the backend check above.

### 8.3 Tenant-specific PITR

Not built and not promised in Phase 1A. Declared alternatives only: full-platform restore, export-and-import into a new environment/tenant later, or freeze-and-reconcile if designed and proven. Tenant PITR is not promised until a successful repeated exercise and a founder decision.

## 9. Measurable Phase 1A acceptance

The exit gate succeeds on evidence against a specific release candidate, not on wording:

1. Complete isolation matrix over the §1.2 denominator (including the three v2.5.2 tables), API routes, jobs, files, export, download tokens, and support: every cell is actor / foreign resource / action / expected result / evidence; the report states cell count, pass/fail/blocked, environment, and date. No open Critical/High finding under the severity governance (definitions, assignment, review, residual-risk approval, and closure evidence; developers may not unilaterally downgrade findings affecting tenant isolation, financial integrity, or customer data).
2. The six PostgreSQL threat cases (table owners, BYPASSRLS, SECURITY DEFINER, connection pool, session-less workers, migration/maintenance roles) plus the §5.6 injection/grant-inventory tests, executed under the real connection roles.
3. Atomic idempotent provisioning; invitation, recovery, and context switch revoking the old session; disabled membership and suspended tenant failing writes outside §4.7 exceptions; limits enforced under concurrency; concurrent approve/revoke and approve/cancel resolving to one winner (§5.5).
4. **Bootstrap/MFA:** in a disposable environment, first-admin bootstrap → password set → E session → enrol → confirm → activation → fresh password+MFA login succeeds; E session and MFA challenge are rejected on every non-enrolment route; bootstrap refuses once an active admin exists; token reuse/concurrent redemption fails; invited-admin enrolment follows the same path; password recovery does not bypass MFA; MFA reset by second admin and sole-admin break-glass procedure are exercised or, for break-glass, tabletop-exercised against the approved custodian decision; every step is platform-audited with no secret material.
5. **Support:** two-sided consent enforced (platform cannot self-approve, tenant requester cannot sole-approve); §4.8.3 matrix tested for every tenant status including termination on entry to retention; S write attempts fail at allow-list, permission, and read-only-transaction layers (including a deliberately misdeclared test route); S cannot mint/redeem download tokens or create/download exports under any grant; support consent/start tested as control-plane acts while suspended/cancelled and denied in provisioning/retention/deleted; wrong-operator start and re-entry after end fail; revocation/expiry/operator-disablement denies the next S request; tenant-visible trace complete.
6. **Download:** token issue/redemption checks tested for expiry, reuse, concurrent redemption, foreign tenant/company/actor/session, revoked membership, removed permission, suspension/cancellation/retention transitions, terminated support grant, and archived resource; no direct signed URL is issued for tenant/export download, or, if a future decision adds one, its expiry-only revocation bound is tested and stated (§8.2 rule 4); export verifies by hashes and row counts with secret-free content re-checked.
7. **Deletion preparation:** preparation refused outside `cancelled`/`retention` and under wrong permissions; preparer self-approval rejected; duplicate approval does not advance quorum; approvals bind to preparation hash and are invalidated by material change, expiry, cancellation, status change, and approver disablement; execution authorization expires, is single-use in the future contract, executes nothing, and has no execution route/permission/job/operator path in Phase 1A (execute path returns 404 / is absent from catalogue and job list); a Phase 1A authorization is not honoured later; cancellation is idempotent and audited.
8. Audit cannot be updated/deleted by application or worker roles; corrections are compensating events; planted secrets appear in no log, error, audit, or export; support-read audit failure denies the read.
9. Full-platform restore exercise per §8.1 with measured time/loss, including revocation of restored sessions/tokens and revalidation of restored grants/approvals; corrupted backup or missing key fails without overwriting production.
10. CI green on a named head: build, unit, real-PostgreSQL integration, negatives, architecture, table/role/grant inventory, secrets/vulnerabilities/licences. Injecting an unclassified table, an uninventoried grant, or a forbidden dependency fails the gate test.
11. Independent security/isolation review by someone other than the implementer, with a severity report; Medium/Low only with plan, owner, gate, and a written risk decision.
12. An approved reference size before any performance measurement; without an approved number there is no performance claim and no SLA. Phase 1A load testing measures login/context-switch/membership-create/export only at the approved size. Backend-proxied download throughput is measured at that size before any performance claim about §8.2.

## 10. First engineering deliverable after approval

After scope approval, blocking decisions, and capacity/budget: one small vertical slice proving the pattern before expansion — controlled tenant provisioning + owner invitation + login + context selection + company/branch + role and permission + audit + isolation negatives on real PostgreSQL + CI inventory/architecture gates, with Platform Admin bootstrap/enrolment (§4.4) included if a Platform Admin provisions the slice. No business module before this slice succeeds and is reviewed.

## 11. OPEN founder decisions (unresolved; not decided by this document)

Carried from the v2.5 open-decisions register, plus decisions exposed by the v2.5.2 corrections. Each remains OPEN until both founders decide in writing.

**Blocking before writing Phase 1A code:** Phase 1A-scope-only vs complete-architecture approval and one governing phase sequence; provisional decisions P-01/P-02/P-04/P-05/P-08/P-09/P-12 insofar as they touch Phase 1A; tenant resolution (membership selection vs subdomain, §4.2); session model (§4.3); tenant MFA obligation (§4.6); simultaneous platform + tenant sessions for the same person (allowed with visual/audit separation vs mutually revoking — safe default proposed in v2.5, still OPEN); corrected permission catalogue including support/deletion/download permissions; RLS residual-risk acceptance or funded stronger isolation (§5.6); branch-scope enforcement, separation-of-duties detail (including any single-admin-tenant support-approval exception, §4.8.1), hosting and design RPO/RTO, reference size; deletion/retention legal framework, durations, export window, final-export waiver, deletion quorum confirmation, approval/authorization durations, approver-disablement rule (§4.9); administrative tenant status before Phase 1B subscription (§1.2); PostgreSQL roles, grant inventory, isolation matrix, severity governance, independent reviewer; encryption-key ownership/recovery/restore acceptance; founder capacity, Phase 1A budget, spending limit; minimum founder agreement (IP ownership, asset access); Go/PostgreSQL versions, libraries and licences, hosting, mail, storage; first-slice order and deferrals (§1.1, §10).

**Exposed by v2.5.2, also blocking before production (some before code):** bootstrap and break-glass custodians, enabling authority, and identity-evidence standard (§4.4.2, §4.4.5); recovery-code policy (§4.4.5); support duration cap, approval window, and read-only catalogue exclusions (§4.8); download-token lifetime, export window, and whether backend-proxied download performance is acceptable or a signed-URL exposure window is ever accepted (§8.2); audit tamper-evident anchoring (§7.1); register lines and approval for the three new tables (§1.2); approval/amendment of the harmonized proposed model and API contracts companion (§6).

**Decidable during implementation:** per-route field length/type limits and sort/filter allow-lists before each handler; registered settings keys; measured rate-limit values; lint/migration tooling within the approved list; minimal UI detail; Argon2id parameters measured on the target server.

**Deferred behind later gates:** pilot country/customer/sector; pricing, plans, full collection, Phase 1B; second-country compliance and legal/local review; final deletion execution and legal retention durations; tenant-specific PITR, on-premise, offline POS, dedicated tenant database; cache/search, business reports, import, public API.

## 12. Residual risks (remain even if implemented as specified)

1. **SQL injection / compromised application role** exposes all tenants reachable by that role's grants; RLS, read-only support transactions, and download-token checks do not contain that attacker (§5.6). Mitigated, not eliminated; acceptance or stronger isolation is OPEN.
2. **Server/operator compromise** can bypass bootstrap, break-glass, audit, and session controls; external operator records and notifications detect some abuse but do not prevent it (§4.4.5, §7.1).
3. **Audit forgery by a compromised application role** is possible by insertion; append-only prevents rewriting through normal paths, not forgery (§7.1).
4. **Already-delivered data cannot be recalled:** a completed support read, a streamed download, or an exported file remains with its recipient after revocation/suspension (§4.8.4, §8.2).
5. **Backups retain deleted/suspended tenant data** until backup retention expires; deletion certificates must state this rather than claim instant erasure everywhere (§4.9.1).
6. **Sole-admin lockout** is possible if MFA and recovery codes are lost and break-glass authority was never properly established; the control that prevents silent bypass creates this availability risk (§4.4.5).
7. **Two-sided support consent can delay urgent help** when no tenant approver is reachable; no emergency bypass is specified, deliberately, until founders decide one in writing (§4.8.1).
8. **Backend-proxied download** costs application bandwidth/CPU and may need revisiting at scale; revisiting it via signed URLs reintroduces the expiry-only revocation window (§8.2).
9. **Restore reintroduces stale state** (sessions, tokens, grants, approvals) unless §8.1 revocation/revalidation is implemented and exercised; an unexercised restore is an unproven claim.

> **DRAFT NOT APPROVED** — end of the main specification. The companion documents are part of it and carry the same status.


## 13. v2.5.2 normative corrections (override earlier text where they conflict)

> **DRAFT NOT APPROVED — NO CODE — NO IMPLEMENTATION — FOUNDER APPROVAL REQUIRED.**
> This section is part of the proposed specification, not a report about it.
> Where §1–§12 conflict with §13, §13 governs the proposal. Founder decisions
> D1–D27 remain OPEN; numeric values below are proposed design values.

### 13.1 Closed denominator restated: 45 tables

The 41-table denominator is superseded. Add four tables, each requiring a
register line, classification, keys, RLS/grant entry and matrix cells before
build: `platform_permission_assignments` (PG; platform_admin_id + permission
code, unique pair, granted_by/at, reason; default-deny, no implicit all),
`mfa_challenges` (ID restricted; hashed challenge, identity, purpose
login/step_up/enrol_confirm, expiry, attempts, consumed_at), `recovery_codes`
(ID restricted; identity, code hash, used_at; never plaintext), and
`platform_invitations` (PG restricted; separate from tenant `invitations`,
which always has tenant_id NOT NULL). `idempotency_keys` gains nullable
tenant_id/company_id plus mandatory surface (`tenant|platform`), actor_id and
operation; a CHECK requires tenant scope iff surface=tenant. Platform
permission assignment changes require `platform.admin.manage`, step-up MFA,
reason, audit, and may not be self-granted or self-removed where removal would
strand deletion/support duties; initial bootstrap permissions are an explicit
founder-approved list recorded in the bootstrap runbook, never "all".
Separation of duties is person-level where identity linkage is known: the same
natural person may not be deletion preparer and approver, support operator and
tenant approver, or inviter and approver of an account they control; where
linkage cannot be proven, admin creation/assignment needs second-admin
approval and the residual sock-puppet risk is recorded under D18/D23.

### 13.2 Pre-context and cross-tenant database paths (F1/F11)

RLS context alone cannot serve pre-context reads. The following narrow paths
are the only exceptions, each a separate least-privilege DB role (or an
inventoried SECURITY DEFINER function owned by a non-login owner, fixed
search_path, no dynamic SQL) with column-limited grants and negative tests:
`erp_identity_svc` (lookup user by normalized email hash, read own memberships
for context list by verified user_id, session/challenge/token hash lookup),
`erp_job_claimer` (claim due rows from background_jobs/outbox_events returning
only id/type/context/attempt, lease update), and `erp_platform_app` (platform
tables and cross-tenant support-grant metadata only, no tenant business rows).
Tenant requests use `erp_tenant_app`; support reads use `erp_support_ro`
(SELECT-only grants on allow-listed tenant tables, read-only transaction).
Worker execution re-enters tenant context from the claimed row and uses
`erp_worker` with the same RLS policies as tenant app. No role has
BYPASSRLS/SUPERUSER/ownership/PUBLIC grants. ID tables get own-row policies
keyed by transaction-local actor_id where read through app roles; password,
session, token and MFA-secret columns are column-grant-restricted to identity
paths. Missing/empty context is one defined result: context-setting code
validates UUIDs before set_config; absent context yields zero rows on
SELECT and policy denial on write, never a cast error or unrestricted query.
Exact policy shape per class: T `tenant_id = ctx_tenant`; TC additionally
`company_id = ctx_company` for company-scoped access, with tenant-scope
resources governed by §13.6; T* rows carry explicit scope columns and policy
matches surface+tenant+company exactly (platform-surface rows tenant-invisible).

### 13.3 Identity corrections (F2/F4/F12/F13/F20)

Invitation acceptance linking an existing identity requires password proof or
an existing authenticated session for that identity; the invitation token
alone never issues a general T0 session. Token alone may only set a password
for a brand-new identity. Step-up MFA is a defined mechanism: POST step-up
creates an `mfa_challenges` row purpose=step_up bound to session+action class;
success stamps session.mfa_verified_at; sensitive platform actions require
freshness within a proposed 15 minutes, else 403 `step_up_required`.
Tenant MFA recovery: recovery codes are accepted at tenant challenge and force
re-enrolment via E; tenant-admin MFA reset route exists (dual control: admin
with membership.manage-equivalent permission + step-up where available, target
notified, sessions revoked, re-enrol via E), so mandatory tenant MFA (D5)
cannot lock out. Platform re-enable always returns the account to
`mfa_enrolment_pending` and revokes the prior factor and recovery codes
(Spec rule governs; API amended). MFA mechanics: TOTP drift ±1 step, each
code single-use per factor (last accepted counter stored), challenge expiry
proposed 5 minutes, max 5 attempts, one live challenge per identity+purpose,
recovery codes proposed 10, shown once after confirmation for both tenant and
platform, regeneration revokes all prior codes. First enrolment after MFA
reset requires notification to other admins and a proposed cooling delay or
second-admin confirmation before P issuance (value OPEN under D19); password
reset alone never enrols a factor silently. Bootstrap is an operator command,
not an HTTP route: the conditional HTTP claim route is removed from the closed
route list; bootstrap is available only while no Platform Admin has ever been
activated, an abandoned bootstrap_pending account is operator-revoked and
audited before reissue, and the token is bound to the pre-created account.

### 13.4 Lifecycle, provisioning, RBAC guards (F6/F7/F22)

Tenant transitions are a closed table: provisioning→active on owner
invitation acceptance plus HQ company/branch and template roles present
(atomic check); active↔suspended (suspend/reactivate); active|suspended→
cancelled (cancel sets cancelled_at and window end); cancelled→retention only
by platform transition after window end or approved early move; retention→
deleted only in the future execution phase. Reactivate is allowed from
suspended only; deletion preparation from cancelled/retention is invalidated
by any return to active/suspended if such a transition is ever approved.
"Tenant admin" means a membership holding `tenant.update` plus
`membership.read` (proposed definition, D25/D26). Provisioning contract:
initial limits/entitlements are seeded from an approved default set (no row =
deny, never unlimited), owner role is the copied tenant_admin template with the
closed tenant permission list at provisioning time (copied, not dynamic),
usage counts count active+invited memberships, non-archived companies/branches;
limit values must be positive integers or explicit null=not-offered.
RBAC guards: tenant roles may contain tenant codes only (DB CHECK via
permission scope); an actor may not add to any role a permission they do not
hold, nor modify their own role assignment/scope; last-admin invariant
(at least one active membership holding tenant_admin-equivalent permissions)
is enforced on disable, role unassign, role permission strip, scope narrowing
and template-role archive; template roles are tenant-owned copies, editable
under the same guards.

### 13.5 Support, deletion, download completion (C2–C5 residuals, F14/F21)

Default S grant set excludes settings.read and file.read metadata; conditional
reads (memberships, audit, export metadata, tenant settings, entitlements)
require explicit grant naming and tenant approver visibility. A tenant-wide
grant binds S to a chosen company for company-scoped reads; tenant-scope reads
are admitted only if explicitly in the grant set. Requested grants expire
after a proposed 72 hours (field request_expires_at); platform re-acceptance
may not change the named operator after first acceptance (new request instead);
every transition requires version, including end; S logout ends the grant.
Audit-before-read revalidates grant/status immediately before data release;
the residual TOCTOU window is stated, not claimed away. Deletion: approvers
approve a body containing preparation version and content/manifest hashes;
expired approvals may be refreshed by re-presentation (same approver re-approves
the unchanged hash, recorded as a new approval row superseding the expired
one; uniqueness is on live approvals only); disabled approver approvals are
void and the slot reopens. Material change = any write to in-scope tenant
tables/files after preparation except audit appends and the deletion record
itself; a tenant data_version counter increments on such writes and mismatch
invalidates approvals. Content hash scope is the export manifest plus row
counts per in-scope table, excluding platform audit. Final-export token-issue
window restarts on re-preparation and must not lapse before approval expiry;
if it would, preparation must be refreshed. Cancel repeat returns the recorded
terminal state idempotently when key matches, version conflict only for a
different concurrent transition. Download: token consumption is recorded at
first byte-range start; a failed stream may be retried with a newly issued
token under live re-check (no range/resume contract in 1A, D21); revocation
mid-stream stops further chunks where the server controls the stream, bytes
already sent are not recallable; object deletion during download fails the
stream closed and is audited.

### 13.6 Scope eligibility, export contents, files (F8/F15/F28)

Tenant-scope artefacts (tenant export, tenant settings, tenant audit) require
an all-companies scope or tenant-admin definition above; company-scoped
members may create/read only company-scope artefacts for their companies.
List routes filter by membership scope. Export contents per scope are a closed
table in the API contracts (§15): tenant export includes companies, branches,
memberships, roles, settings, entitlements/limits, support grant metadata,
tenant audit, file metadata+objects, export history; excludes secrets, tokens,
login attempts, idempotency payloads, outbox payloads, platform audit.
Company export includes only that company's branches/settings/files and
memberships scoped to it, never sibling data or tenant audit. Snapshot: single
repeatable-read transaction for DB rows plus object list frozen at start;
size/concurrency quotas are entitlement-checked (proposed one concurrent
export per tenant). Uploads: idempotency key mandatory, storage quota
entitlement, type allow-list excludes HTML/SVG executable content in 1A,
original filename stored as metadata only, generated storage name.

### 13.7 Jobs, outbox, idempotency, audit catalogue (F9/F10/F26/F27)

Closed job denominator adds: `backup.create`, `file.orphan_cleanup`,
`file.object_remove`, `idempotency.cleanup`, `invitation.cleanup`,
`tenant.lifecycle_transition` (cancelled-window/retention moves),
`audit.retention` (policy-gated, no deletion before D24). Scheduler is a
single leader via advisory lock; recurring jobs are enqueued idempotently by
period key; per-tenant concurrency cap proposed 2, platform jobs separate.
`outbox_events` = external-effect intents written in the business transaction;
`background_jobs` = tenant work; `platform_jobs` = platform work with no
customer data. Idempotency claim protocol: insert claim row in the business
transaction (unique surface+actor+operation+key); in-flight duplicate returns
409 with Retry-After; crash before commit leaves no claim; stored replay body
is secret-free (provision/invite replays return identifiers and state, never
tokens); payload hash is SHA-256 over canonical JSON of declared fields; key
format 16–128 visible ASCII. Outbox mail payloads never contain token
plaintext: worker generates the single-use token at send time from a stored
token-request record, stores only its hash, and a redelivery generates a new
token revoking the prior. Audit event catalogue (names, actor types, masking
classes) is enumerated in Security Operations §12; tenant-visible platform
events are duplicated as tenant audit events at write time; denied-attempt
audit is rate-aggregated to prevent audit flooding.

### 13.8 Backup, capacity, gates (F18/F24/F25)

One gate table governs: OD gates B-code/B-pilot/B-delete/B-sale are the single
source; Spec §11 is read subject to them (RLS acceptance D8 and key recovery
D13 block pilot/real data, wording discipline blocks code; hosting/RPO/RTO
evidence blocks pilot). Backup contract: scheduled full backup plus WAL
archiving only where the chosen platform proves it in the restore exercise;
RPO claim equals measured exercise result, never the schedule intention;
DB/object consistency point is the backup manifest timestamp with object
hashes; one immutable/offline copy is required before pilot; key rotation
re-encrypts MFA secrets and backup keys under dual control with a loss test.
Capacity model with proposed values for D9/D16 decision: pool size, statement
timeout, session lookup cache prohibition in 1A, synchronous audit cost,
export/download bandwidth cap per tenant, rate-limit store shared across
replicas (DB-backed counters in 1A; per-replica limits are not acceptable),
trusted-proxy configuration explicit. Alert thresholds/channels/owners are
named in the runbook before pilot; unnamed owner = not ready.

### 13.9 Module contracts

Cross-package use cases name their interfaces: tenancy→identity
(CreateOwnerInvitation), tenancy→entitlement (CheckLimit within caller tx),
support/deletion→audit (AppendTenant+AppendPlatform in caller tx where the
operation is a write; S read audit is the stated exception), all→idempotency
(Claim/Complete), all→jobs (EnqueueOutbox). Participants receive the opaque
tx handle and must not begin/commit; architecture test checks import graph
plus a SQL-statement inventory per package (statement templates registered to
owning tables), not merely table-name text search.
