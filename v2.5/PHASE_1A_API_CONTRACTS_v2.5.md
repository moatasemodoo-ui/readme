# Phase 1A API Contracts v2.5 (Corrected)

> **DRAFT NOT APPROVED** — companion to the Phase 1A engineering specification v2.5. No implementation and no compatibility promise before approval. This revision reconciles every route with one permission catalogue (v2.4.1 P1–P11) and completes request/response, validation, conflict, idempotency, and error behaviour per route.

## 1. Conventions

- Base: `/api/v1` for tenant routes, `/api/v1/platform` for platform routes, separate by permission, session type, and path. A breaking change is a new version; an added optional field is compatible.
- JSON UTF-8, RFC 3339 UTC timestamps, UUID identifiers as strings, future money as decimal strings never float (no money in Phase 1A).
- Every response carries `X-Request-Id`. Success body `{data, meta?}`; error body `{error:{code, message_ar, details?, request_id}}`. User messages Arabic, codes stable English. `details` for validation errors lists `{field, code}` pairs and never echoes secret values.
- Pagination: `?limit=50&cursor=...`, proposed maximum 200; sorting is an allow-list per resource; filtering only on declared fields; an unknown parameter is rejected 400, never silently ignored. List responses carry `meta:{next_cursor, limit}`.
- Errors: 400 `validation_failed`, 401 `unauthenticated`, 403 `permission_denied`, 404 `resource_not_found` (including another tenant's/company's resource, with no disclosure), 409 `conflict` / `idempotency_conflict` / `limit_exceeded` / `tenant_suspended` / `version_conflict`, 429 `rate_limited` with `Retry-After`, 500 `internal_error` with no internal detail.
- Context comes from the session cookie only. `tenant_id`/`company_id` in body or path never creates context; a mismatch with the session returns 404. Routes with no context are explicitly listed in §2 and §5.
- Optimistic concurrency: mutable resources return `version`; PATCH requires `version` matching the current value, otherwise 409 `version_conflict` with the current version in `details`. No silent last-write-wins.
- Idempotency: `Idempotency-Key` header is mandatory for provisioning, company, branch, membership invitation, export, and support-grant creation; scope is tenant+company+operation with a payload hash. Same key and payload after completion replays the stored status and body. Same key while the first request is in flight returns 409 `idempotency_conflict` with `Retry-After`. Same key with a different payload returns 409 `idempotency_conflict`. After the retention period (proposed 30 days) the key may be reused as new. A missing key on a mandatory route returns 400 `validation_failed`.
- Audit: every sensitive write in the route tables. Rate limiting: general per IP + account/session; stricter for login, recovery, invitation, upload, and export. Proposed design values are in the security/operations companion and are fixed by measurement before the pilot.
- Session types: **T** = tenant session with context, **T0** = tenant identity session without context, **P** = platform session, **S** = support session (read-only, grant-bound). A route rejects the wrong session type with 401/403 and never falls back.

## 2. Unified permission catalogue (closed for Phase 1A)

Every route in §3–§5 names exactly one catalogue code or an explicit "session only" justification. No code exists without a route; no route exists without a code or justification. This closes v2.4.1 P1–P11.

**Tenant permissions** (held via tenant roles):

`tenant.read`, `tenant.update`,
`company.read`, `company.create`, `company.update`, `company.archive`,
`branch.read`, `branch.create`, `branch.update`, `branch.archive`,
`membership.read`, `membership.invite`, `membership.update`, `membership.disable`, `membership.enable`,
`role.read`, `role.create`, `role.update`, `role.archive`, `role.assign`,
`settings.read`, `settings.update`,
`file.read`, `file.upload`, `file.download`, `file.delete`,
`export.create`, `export.read`, `export.download`,
`audit.read`,
`support.request`, `support.read`, `support.approve`, `support.revoke`,
`entitlement.read`

**Platform permissions** (held only by Platform Admin accounts):

`platform.tenant.provision`, `platform.tenant.read`, `platform.tenant.suspend`, `platform.tenant.reactivate`, `platform.tenant.cancel`,
`platform.tenant.deletion_prepare`, `platform.tenant.deletion_approve`,
`platform.entitlement.update`,
`platform.support.grant`, `platform.support.end`,
`platform.ops.read`, `platform.ops.job_retry`, `platform.ops.backup_verify`,
`platform.audit.read`,
`platform.admin.manage`

Rules:

- A tenant admin holds all tenant permissions by default **except** approving their own support request and any deletion approval (deletion approval is platform-only and dual, §5).
- `role.assign` is distinct from `membership.update`: changing a membership's roles requires `role.assign`; changing scopes/status requires `membership.update`/`disable`/`enable`. Both are audited with before/after.
- Archive is the only removal for company/branch/role; there is no hard-delete route. Archiving a company/branch/role still in use returns 409 `conflict` naming the blocking count, never a cascade.
- `file.read` (metadata/list) and `file.download` (content) are distinct; upload scope (tenant vs company) is an explicit validated field, §4.
- MFA self-service and context selection are **session-only** by design (identity acts on itself), justified here explicitly; they still require password re-confirmation where stated, rate limits, and audit. They are not permission-free routes.

## 3. Identity and context routes (no context or optional context)

| Method / route | Session | Permission | Request schema | Success | Errors / behaviour |
|---|---|---|---|---|---|
| POST `/auth/login` | none | session only | `{email, password}` | 200 session cookie, or 200 `{mfa_required:true, challenge_id}` with no session | Uniform 401 for unknown email/wrong password; 429 rate limit; audit success and aggregated failure |
| POST `/auth/mfa/challenge` | challenge | session only | `{challenge_id, code}` | 200 session cookie | 401 wrong/expired code; challenge is single-purpose, rate-limited, cannot call other routes; audit |
| POST `/auth/logout` | T0/T/S | session only | `{}` | 204, session revoked | Idempotent: already-revoked session still 204 |
| POST `/auth/password-reset/request` | none | session only | `{email}` | 202 uniform body whether or not the email exists | 429; mail via outbox; no existence disclosure |
| POST `/auth/password-reset/confirm` | reset token | session only | `{token, new_password}` | 204; all identity sessions revoked | 400 weak password; 401 invalid/expired/used token; audit |
| POST `/invitations/accept` | invitation token | session only | `{token, password?}` (password only when creating identity) | 200 session without context | 401 invalid/expired/used token; 409 identity conflict; audit |
| GET `/me` | T0/T | session only | — | `{user, memberships[], context?}` | 401 no session |
| GET `/me/contexts` | T0/T | session only | — | allowed tenants/companies/branches for selection | Only memberships in scope; disabled memberships omitted |
| POST `/me/context` | T0/T | session only + membership | `{tenant_id, company_id, branch_id?}` from `/me/contexts` | 200 + new session cookie, old session revoked, `{tenant, company, branch, permissions[]}` | 404 membership/scope/status unavailable, no disclosure; audit; rate limit |
| POST `/me/mfa/enroll` | T0/T + password | session only | `{password}` | `{secret_provisioning_uri, recovery_codes[]}` shown once | 403 wrong password; 409 already enrolled; audit |
| POST `/me/mfa/confirm` | T0/T | session only | `{code}` | 204, factor active | 401 wrong code; enrolment expires if unconfirmed; audit |
| POST `/me/mfa/disable` | T0/T + password | session only | `{password, code}` | 204 | 403 wrong password/code; audit; tenant policy may forbid for admins (founder decision) |
| GET `/health/live` | none | public | — | 200 `{status:"ok"}` no data | Rate limit |
| GET `/health/ready` | internal network only | infrastructure | — | 200/503 dependency status, no tenant data | Not reachable from public ingress; definition fixed at deployment design |

Example context switch:

```json
// POST /api/v1/me/context
{"tenant_id":"<uuid-from-me-contexts>","company_id":"<uuid>","branch_id":null}
// 200 + Set-Cookie new session; old session revoked
{"data":{"tenant":{"id":"...","name":"..."},"company":{"id":"...","name":"..."},"branch":null,"permissions":["company.read"]}}
// membership absent or company of another tenant
{"error":{"code":"resource_not_found","message_ar":"السياق المطلوب غير متاح","request_id":"..."}}
```

## 4. Tenant routes (tenant session with context mandatory)

| Method / route | Permission | Request schema | Success | Idempotency / audit / notes |
|---|---|---|---|---|
| GET `/tenant` | `tenant.read` | — | tenant identity fields + status | — |
| PATCH `/tenant` | `tenant.update` | `{name?, version}` only; status, entitlements, and country are not tenant-editable | 200 tenant | Audit before/after; 409 `version_conflict` |
| GET `/companies` | `company.read` | pagination, filter `status`, sort allow-list `name,created_at` | list | Scope: tenant |
| POST `/companies` | `company.create` | `{code, name, country_code, base_currency, timezone, fiscal_year_start_month}` shape-validated only in 1A, no country compliance | 201 company | Idempotency mandatory; limit enforced under lock → 409 `limit_exceeded`; audit |
| GET `/companies/{id}` | `company.read` | — | company | 404 foreign company |
| PATCH `/companies/{id}` | `company.update` | `{name?, timezone?, version}`; `code`, `country_code`, `base_currency` immutable after creation | 200 | Audit; 409 version |
| POST `/companies/{id}/archive` | `company.archive` | `{version}` | 200 archived | 409 if active branches/memberships scope it; audit |
| GET `/branches` | `branch.read` | pagination, filter `status` | list for context company | Company from session, never body |
| POST `/branches` | `branch.create` | `{code, name}` | 201 branch | Idempotency mandatory; limit; audit |
| GET/PATCH `/branches/{id}` | `branch.read`/`branch.update` | PATCH `{name?, version}` | 200 | 404 sibling-company branch; audit |
| POST `/branches/{id}/archive` | `branch.archive` | `{version}` | 200 archived | 409 if memberships scope it; audit |
| GET `/memberships` | `membership.read` | pagination, filter `status` | list with roles and scopes | No password/token fields ever |
| POST `/memberships/invite` | `membership.invite` (+`role.assign` if roles included) | `{email, role_ids[], company_scope:{type:"all"\|"list", company_ids[]}, branch_scope?}`; every id validated inside tenant | 201 membership `invited` | Idempotency mandatory; limit; mail via outbox; audit |
| PATCH `/memberships/{id}` | `membership.update` (+`role.assign` if `role_ids` present) | `{company_scope?, branch_scope?, role_ids?, version}` | 200 | Scope to a foreign company → 404; audit before/after |
| POST `/memberships/{id}/disable` | `membership.disable` | `{version}` | 200 disabled; its context sessions revoked | Cannot disable the last tenant admin → 409; audit |
| POST `/memberships/{id}/enable` | `membership.enable` | `{version}` | 200 active | Limit re-checked; audit |
| GET `/roles`, GET `/roles/{id}` | `role.read` | pagination | list/role with permission codes | — |
| POST `/roles` | `role.create` | `{code, name, permission_codes[]}` codes from catalogue only | 201 role | Unknown code → 400; audit |
| PATCH `/roles/{id}` | `role.update` | `{name?, permission_codes?, version}` | 200 | Removing a permission takes effect next request; audit |
| POST `/roles/{id}/archive` | `role.archive` | `{version}` | 200 archived | 409 if memberships hold it; template roles archivable only if unused; audit |
| GET `/permissions` | `role.read` | — | closed Phase 1A catalogue with owner module | Public definitions only, no tenant data |
| GET `/settings/tenant`, GET `/settings/company` | `settings.read` | — | registered keys with values | Unregistered keys never returned |
| PATCH `/settings/tenant`, PATCH `/settings/company` | `settings.update` | `{values:{key:value}}` registered keys, typed validation per key | 200 effective values | Unknown key/wrong type → 400 naming the key; audit masked before/after |
| POST `/files` | `file.upload` | multipart `{file, scope:"tenant"\|"company"}`; company from session when scope=company | 201 metadata `{id, scope, size, sha256, status}` | Size/type allow-list; audit; upload rate limit |
| GET `/files/{id}` | `file.read` | — | metadata only | 404 foreign file |
| GET `/files/{id}/download` | `file.download` | — | content, `Content-Disposition: attachment`, safe type | Membership/permission/status re-checked at download; audit |
| DELETE `/files/{id}` | `file.delete` | — | 204 archived; object removed by job after announced retention | Audit; repeat delete → 404 |
| POST `/exports` | `export.create` | `{scope:"tenant"\|"company"}`; company from session | 202 export request | Idempotency mandatory; audit; export rate limit |
| GET `/exports`, GET `/exports/{id}` | `export.read` | pagination | request state, manifest summary when ready | No download URL in list responses |
| GET `/exports/{id}/download` | `export.download` | — | ZIP content | Link expiry and membership re-checked; expired → 404; audit |
| GET `/audit-logs` | `audit.read` | pagination, filter `action, actor_id, from, to` | masked tenant audit, newest first | No platform-internal detail; read itself not audited |
| POST `/support-requests` | `support.request` | `{reason, company_id?, duration_minutes}` within announced maximum | 201 grant `requested` | Idempotency mandatory; audit; notifies platform |
| GET `/support-grants` | `support.read` | pagination, filter `status` | grants with state and expiry | Tenant-visible trace of all support access |
| POST `/support-grants/{id}/approve` | `support.approve` | `{version}` | 200 grant `approved` | Requester cannot approve own request → 403; audit |
| POST `/support-grants/{id}/revoke` | `support.revoke` | `{version}` | 200 grant `revoked`; support session revoked immediately | Audit; platform notified |
| GET `/entitlements` | `entitlement.read` | — | effective entitlements and limits with current usage | Read-only; changes are platform routes |

Support sessions (S) may call only GET routes above within the grant's company scope, with the grant's read-only permission set; every write returns 403, and sensitive reads write support events. A support session cannot approve, revoke, export, or download files unless the grant explicitly includes export read — proposed default: it does not.

## 5. Platform routes (Platform Admin session only, no tenant context)

Platform authentication is a separate surface (specification §4.4):

| Method / route | Session | Permission | Request / success | Behaviour |
|---|---|---|---|---|
| POST `/platform/auth/login` | none | session only | `{email, password}` → MFA challenge always (MFA mandatory) | Uniform 401; strict rate limit; platform audit |
| POST `/platform/auth/mfa/challenge` | challenge | session only | `{challenge_id, code}` → platform session cookie | 401 wrong/expired; audit |
| POST `/platform/auth/logout` | P | session only | 204, session and any support session revoked | Idempotent |
| POST `/platform/auth/password-reset/request` | none | session only | `{email}` → 202 uniform | Strict rate limit; other admins notified on completion |
| POST `/platform/auth/password-reset/confirm` | reset token | session only | `{token, new_password}` → 204; all platform sessions of the account revoked | Audit; MFA still required at next login |
| POST `/platform/auth/mfa/enroll`, `/confirm` | P + password | session only | as tenant MFA, §3 | Forced at first login before any other platform route; disable forbidden while account active |
| POST `/platform/admins` | P | `platform.admin.manage` | `{email}` → 201 invited admin, forced MFA enrolment at first login | Audit; no self-registration |
| POST `/platform/tenants/provision` | P | `platform.tenant.provision` | `{tenant_name, owner_email, company:{code,name,country_code,base_currency,timezone,fiscal_year_start_month}}` → 201 tenant `provisioning` + owner invitation | Idempotency mandatory; atomic; platform audit |
| GET `/platform/tenants`, GET `/platform/tenants/{id}` | P | `platform.tenant.read` | list/summary: status, counts, limits — no business data | Pagination; filters `status` |
| POST `/platform/tenants/{id}/suspend` | P | `platform.tenant.suspend` | `{reason, version}` → 200 `suspended` | Tenant notified; context sessions revoked for writes per status table; audit |
| POST `/platform/tenants/{id}/reactivate` | P | `platform.tenant.reactivate` | `{reason, version}` → 200 `active` | Audit; tenant notified |
| POST `/platform/tenants/{id}/cancel` | P | `platform.tenant.cancel` | `{reason, version}` → 200 `cancelled` with announced export window | Distinct permission from suspend (P1 fix); audit; tenant notified |
| PUT `/platform/tenants/{id}/entitlements` | P | `platform.entitlement.update` | `{entitlements:{...}, limits:{users,companies,branches}}` → 200 effective | Lowering a limit below usage never deletes; blocks new creation; audit before/after |
| POST `/platform/support-grants` | P | `platform.support.grant` | `{tenant_id, company_id?, reason, duration_minutes}` → 201 grant `requested` | Idempotency mandatory; requires tenant approval before use; audit both stores |
| POST `/platform/support-grants/{id}/start` | P | `platform.support.grant` | approved grant → 200 support session cookie (S), platform session retained server-side but tenant data reachable only via S | Grant must be approved and unexpired; audit both stores |
| POST `/platform/support-grants/{id}/end` | P or S | `platform.support.end` | 200 grant `ended`; support session revoked | Distinct permission from grant (P6 fix); audit |
| GET `/platform/ops/health`, `/platform/ops/jobs`, `/platform/ops/backups` | P | `platform.ops.read` | health, dead-letter jobs, backup catalogue — no customer content | Pagination for jobs/backups |
| POST `/platform/ops/jobs/{id}/retry` | P | `platform.ops.job_retry` | `{reason}` → 202 requeued | Audited manual retry; idempotent consumer still applies |
| POST `/platform/ops/backups/{id}/verify` | P | `platform.ops.backup_verify` | 202 verification job | Result in backup catalogue; audit |
| GET `/platform/audit-logs` | P | `platform.audit.read` | masked platform audit, pagination, filters | Reads concerning a tenant are tenant-visible where specified |
| POST `/platform/tenants/{id}/deletion-prepare` | P | `platform.tenant.deletion_prepare` | `{reason, version}` → 202 final export + preparation job; tenant must be `cancelled` | Dedicated permission, never suspend (P2 fix); idempotency mandatory; audit |
| POST `/platform/tenants/{id}/deletion-approve` | P | `platform.tenant.deletion_approve` | `{reason, version}` → 200 approval recorded | **Dual approval:** two distinct Platform Admins, neither the preparer; final deletion execution remains a later legal gate and has no route in Phase 1A |

## 6. Route → permission → entity traceability

| Routes | Permission | Entity / table |
|---|---|---|
| auth login/logout/reset, invitations/accept | session only (justified §2) | `users`, `sessions`, `invitations`, `password_reset_tokens`, `login_attempts` |
| auth/mfa/challenge, me/mfa/* | session only + password | `mfa_factors`, `sessions` |
| me, me/contexts, me/context | session + membership | `memberships`, scopes, `sessions` |
| tenant GET/PATCH | `tenant.read` / `tenant.update` | `tenants`, `tenant_settings` |
| companies CRUD + archive | `company.*` | `companies` |
| branches CRUD + archive | `branch.*` | `branches` |
| memberships invite/update/disable/enable | `membership.*` (+`role.assign`) | `memberships`, scopes, `membership_roles`, `invitations` |
| roles CRUD + archive; permissions list | `role.*` | `roles`, `role_permissions`, `permissions` |
| settings tenant/company | `settings.read/update` | `tenant_settings`, `company_settings` |
| files upload/meta/download/delete | `file.upload/read/download/delete` | `attachments` |
| exports create/list/get/download | `export.create/read/download` | `export_requests` |
| audit-logs (tenant) | `audit.read` | `tenant_audit_logs` |
| support-requests/grants approve/revoke | `support.request/read/approve/revoke` | `support_access_grants`, `support_access_events` |
| entitlements GET | `entitlement.read` | `tenant_entitlements`, `tenant_limits` |
| platform auth + admins | session only / `platform.admin.manage` | `platform_admins`, `sessions`, `mfa_factors` |
| platform provision/list/get | `platform.tenant.provision/read` | `tenants`, `companies`, `memberships`, `invitations` |
| platform suspend/reactivate/cancel | `platform.tenant.suspend/reactivate/cancel` | `tenants`, `tenant_lifecycle_events` |
| platform entitlements PUT | `platform.entitlement.update` | `tenant_entitlements`, `tenant_limits` |
| platform support grant/start/end | `platform.support.grant/end` | `support_access_grants`, `support_access_events`, `sessions` |
| platform ops health/jobs/backups/retry/verify | `platform.ops.read/job_retry/backup_verify` | `platform_jobs`, `backup_catalog` |
| platform audit-logs | `platform.audit.read` | `platform_audit_logs` |
| deletion-prepare / deletion-approve | `platform.tenant.deletion_prepare/approve` | `data_deletion_jobs`, `deletion_certificates` |
| health live/ready | public / internal | — |

## 7. Contract acceptance

Every write route has negative tests: no session 401, wrong session type 401/403, no permission 403, foreign tenant/company resource 404, missing/contradictory context rejected, suspended-tenant write 409, duplicate/conflicting idempotency, stale `version` 409, unknown field/parameter 400, rate limit 429. A route without its negative tests does not enter the acceptance gate. Per-field length/type limits and per-resource sort/filter allow-lists are fixed in the implementation contract for each route before its handler is written; the schemas above are the binding shape.

> **DRAFT NOT APPROVED**
