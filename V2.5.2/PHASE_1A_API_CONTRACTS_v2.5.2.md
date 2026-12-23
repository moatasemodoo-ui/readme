# Phase 1A API Contracts v2.5.2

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


> **DRAFT NOT APPROVED** — companion to the Phase 1A engineering specification
> v2.5.2 and security/operations companion v2.5.2, harmonized to the model above. No implementation, no code, no commit, and no compatibility promise is
> authorized by this document. It becomes binding only if both founders
> approve it explicitly, together with the decisions marked **OPEN** in §14.
>
> **Basis:** `../v2.5-en/PHASE_1A_API_CONTRACTS_v2.5.md`, read with
> `../v2.5-en/PHASE_1A_ENGINEERING_SPECIFICATION_v2.5.md`,
> `../v2.5-en/PHASE_1A_SECURITY_OPERATIONS_v2.5.md`, and
> `../v2.5-en/V2.5_OPEN_DECISIONS_REGISTER.md`. Every v2.5 route and
> permission is preserved unless §1 lists a correction and explains why.
> Nothing in this revision decides an OPEN founder, legal, or commercial
> question; where a route shape is defined for a decision that is still open,
> the route is conditional on that decision and must not be built before it.

**Reading rule:** "must" is a proposed contract term, binding only on
approval. Numeric values carried over from v2.5 companions are *proposed
design values*, not promises or SLAs. New numeric values are not invented
here; where a value is needed and v2.5 did not propose one, it is OPEN (§14).

## 1. Changes from v2.5, and what is preserved

### 1.1 Preserved unchanged

- Base paths (`/api/v1`, `/api/v1/platform`), envelope, error shape,
  pagination, optimistic-concurrency `version`, idempotency model, and the
  session types **T0 / T / P / S / E** (§2, §3), with E distinct from P.
- The complete v2.5 tenant and platform permission catalogue (§4), including
  the v2.4.1 corrections it already contained (`platform.tenant.cancel`,
  `platform.tenant.deletion_prepare` / `deletion_approve`, `export.read`,
  `support.revoke`, `platform.support.end`, `file.read` vs `file.download`,
  archive/enable permissions, `platform.ops.job_retry` / `backup_verify`,
  `platform.audit.read`). No v2.5 permission is removed or renamed.
- Every v2.5 route, with its method, path, permission, and request/response
  shape, except where §1.2 says otherwise. In particular: archive is still
  the only removal for company/branch/role; there is still no hard-delete
  route for tenant data in normal operation; a tenant admin still cannot
  approve their own support request; deletion preparation/approval/
  execution-authorization/cancellation is still platform-only, approval is
  dual, and there is still no deletion-execution route in Phase 1A.

### 1.2 Corrections and completions (each requires approval with this draft)

| # | Change | Why v2.5 was insufficient |
|---|---|---|
| C-01 | Complete route/session compatibility matrix for **every** route × T0/T/P/E/S (plus none/challenge/token), §5 | v2.5 stated session type per table, not per route; several routes (logout, support end, downloads) were ambiguous for S, P, and enrolment |
| C-02 | Support session S is **default-deny**: explicit GET allow-list (§3.4), intersection with the grant's read-only permission set and scope, backend enforcement layers (§3.3), two-sided consent with a named operator, and control-plane approval/start while suspended/cancelled (§8). All tenant-data writes and all S downloads denied in Phase 1A | v2.5 said "only GET routes … with the grant's read-only permission set" without naming the routes, the default permission set, the operator, the consent order, or how read-only is enforced server-side |
| C-03 | Platform Admin MFA lifecycle completed: conditional bootstrap claim, invitation accept, distinct enrolment-only **E** session (§3.1), enroll, confirm (revokes E, issues no P; fresh password+MFA login required), recovery-code challenge forcing re-enrolment via E, recovery-code regeneration, second-admin MFA reset, admin list/get/disable/enable (§10.1–10.2) | v2.5 required forced MFA enrolment but had no route to set the first password, no bootstrap route shape, no recovery path, and no way to reset another admin's factor or even list admins to identify one |
| C-04 | Tenant MFA recovery-code regeneration route (§6); platform MFA **disable route explicitly does not exist** | Recovery codes existed with no regeneration path; the platform disable prohibition was prose, not a route absence |
| C-05 | File/export download specified as backend-mediated token issue + redemption with a full decision table: expiry, revocation, membership/permission loss, tenant suspension/cancellation/retention (§9). No signed/bearer link; proposed 24 h is the export token-*issue* window only | v2.5 said "re-checked at download; expired → 404" without stating the mechanism, what revokes access, or who may download while suspended |
| C-06 | Support grant lifecycle completed: platform accept naming the operator, tenant approve/reject, platform list/get/cancel, explicit two-sided state machine, grant permission-set field, company binding at start, control-plane lifecycle while suspended/cancelled (§8) | v2.5 had request/approve/revoke/start/end but no platform acceptance, named operator, reject, platform-side visibility, cancel, or field carrying the read-only permission set |
| C-07 | Tenant deletion completed **without execution**: status read, prepare, dual approve, expiring execution-authorization recorded on quorum, and cancel routes; approval binding to the prepared record; no-self/no-duplicate by identity; minimum-admin consequence stated (§11). **No deletion-execute route/permission/job is buildable in Phase 1A** — execution is future, behind legal approval | v2.5 defined prepare/approve and said final execution "has no route in Phase 1A"; that absence is kept, and the missing authorization/cancel/abort states are contracted instead of inventing an execute route |
| C-08 | Two proposed new platform permissions, marked † in §4: `platform.support.read`, `platform.tenant.deletion_cancel` | Platform grant visibility and deletion cancellation cannot reuse a lesser permission without recreating the v2.4.1 P2/P6 defect class. No `deletion_execute` permission exists in Phase 1A |
| C-09 | `GET /files` (list) and `GET /support-grants/{id}` (tenant detail) added | v2.5 §2 defined `file.read` as "metadata/list" but gave no list route; a grant could be approved/revoked by id with no route to read that grant |
| C-10 | `version` added to `PUT /platform/tenants/{id}/entitlements` and to settings PATCH; deletion `{version}` clarified as the deletion record's version, checked together with the tenant's | v2.5 allowed silent last-write-wins on entitlements/settings and left the deletion version's owner ambiguous |
| C-11 | Auth/validation/conflict ordering fixed (§2.4), wrong-surface session distinguished from no session, S-write denial and suspended-write denial given distinct codes (§2.5) | v2.5 left "401/403" undecided for wrong session type, which makes negative tests unwritable |
| C-12 | Idempotency scope defined per surface (tenant vs platform), replay re-checks authorization, mandatory-route list extended to support accept, deletion prepare/approve/cancel, and platform admin invite (§2.7) | v2.5 scoped keys to tenant+company+operation, which cannot describe platform operations with no tenant context |

No other route, permission, or behaviour is changed. If any correction above
is not approved, the corresponding v2.5 text stands and the gap it addressed
remains open; corrections are not severable silently — rejecting one must be
recorded with its consequence.

## 2. Conventions

### 2.1 Base, envelope, formats

- Base: `/api/v1` for tenant and identity routes, `/api/v1/platform` for
  platform routes. The surfaces are separate by path, session type, cookie,
  and permission; no route exists on both surfaces. A breaking change is a
  new API version; an added optional response field is compatible; removing
  or re-typing a field, or tightening validation on an existing field, is
  breaking.
- JSON UTF-8. RFC 3339 UTC timestamps. UUID identifiers as strings. Future
  money as decimal strings, never float (no money in Phase 1A).
- Every response carries `X-Request-Id`. Success body `{data, meta?}`; error
  body `{error:{code, message_ar, details?, request_id}}`. User messages are
  Arabic; codes are stable English and are the contract — clients must branch
  on `code`, never on `message_ar`. `details` for validation errors lists
  `{field, code}` pairs and never echoes secret values (passwords, tokens,
  codes, file content).
- Proposed JSON request size limit 1 MB and file upload limit 20 MB with a
  type allow-list (security/operations companion, proposed design values).
  Oversize JSON → 400 `validation_failed`; oversize or disallowed file →
  400 `validation_failed` naming the field, never a truncated acceptance.

### 2.2 Context

- Context comes from the session cookie only. `tenant_id` / `company_id` in a
  body or path never creates context; it is compared against the session and
  membership, and a mismatch returns 404 with no disclosure. The only routes
  that accept context identifiers as *selection input* are
  `POST /me/context` (values previously returned by `GET /me/contexts`) and
  platform routes that name a tenant as their object (provisioning targets,
  support grants, deletion) — those are platform acts on a named tenant, not
  tenant context, and they grant the caller no tenant-data access.
- A session carries exactly one active context or none. Switching context
  issues a new session and revokes the old (§6). No token carries two
  contexts. A support session's context is fixed by its grant at start (§8)
  and cannot be switched.

### 2.3 Pagination, filtering, sorting

- `?limit=50&cursor=...`, proposed maximum `limit` 200; `limit` above the
  maximum is rejected 400, not clamped silently. Sorting is an allow-list per
  resource; filtering only on declared fields; an unknown query parameter,
  filter, or sort value is rejected 400 `validation_failed`, never silently
  ignored. List responses carry `meta:{next_cursor, limit}`; `next_cursor`
  is null on the last page. Cursors are opaque, bound to the session's
  context and the filter/sort they were issued for; a cursor replayed under
  another context or filter returns 400, never another tenant's page.
- Per-resource sort/filter allow-lists are declared in the route tables (§7,
  §10) where v2.5 declared them; completing the remaining allow-lists is an
  implementation-contract task before each handler is written (§14, decidable
  during implementation), not a licence to accept arbitrary fields meanwhile.

### 2.4 Order of checks (auth before validation before state)

Every request is decided in this order, so that negative tests have one
expected result and no check leaks what an earlier check would have hidden:

1. Transport: TLS, rate limit (429), request-size and content-type (400).
   Rate limiting reveals nothing about account or resource existence.
2. Session: no session, expired, or revoked → 401 `unauthenticated`. A valid
   session of the wrong type for the surface → 403 `permission_denied` with
   `details:{reason:"session_type_mismatch"}` and no data. A challenge or
   token credential presented to any route other than its own → 401.
3. CSRF (browser writes, §2.9): missing/invalid token or Origin → 403
   `permission_denied` with `details:{reason:"csrf_failed"}`.
4. Context and membership: missing context where required, disabled
   membership, or scope mismatch → 404 `resource_not_found` (no disclosure),
   except a write against a suspended/cancelled/retention tenant, which is
   409 `tenant_suspended` (§2.5) because the caller is legitimately inside
   that tenant and must be told why writes refuse.
5. Permission: authenticated, in context, but lacking the route's permission
   → 403 `permission_denied`. A support session attempting any write → 403
   `permission_denied` with `details:{reason:"support_read_only"}` (§3.3),
   decided here, before the handler and before body validation of the write.
6. Validation: unknown field, wrong type, missing required field, failed
   shape rule → 400 `validation_failed` with `{field, code}` details.
7. Idempotency (§2.7), then state and concurrency: wrong lifecycle state →
   409 `conflict`; stale `version` → 409 `version_conflict`; limit reached →
   409 `limit_exceeded`.
8. Existence inside scope is decided with steps 4–5: a resource of another
   tenant/company, or outside the caller's scope, is 404 even if it exists;
   a resource inside scope that does not exist is the same 404. The two are
   indistinguishable by design.

### 2.5 Error catalogue (closed for Phase 1A)

| HTTP | Code | Meaning / when |
|---|---|---|
| 400 | `validation_failed` | Unknown field/parameter, wrong type, missing required field, shape rule, missing mandatory `Idempotency-Key`, oversize body/file. `details` lists `{field, code}` |
| 401 | `unauthenticated` | No/expired/revoked session; wrong password or unknown email (uniform); invalid/expired/used token or MFA code; challenge credential on a non-challenge route |
| 403 | `permission_denied` | Valid session, insufficient permission; wrong session type for the surface (`details.reason:"session_type_mismatch"`); CSRF failure (`"csrf_failed"`); support-session write (`"support_read_only"`); self-approval attempts (§8, §11) |
| 404 | `resource_not_found` | Not found **or** foreign tenant/company **or** outside scope **or** expired download/export (§9) — deliberately indistinguishable |
| 409 | `conflict` | Lifecycle state forbids the transition; archive while in use; duplicate approval; already-enrolled MFA; last-admin guards |
| 409 | `version_conflict` | Stale `version`; `details` carries the current version. No silent last-write-wins |
| 409 | `idempotency_conflict` | Same key, different payload; or same key still in flight (with `Retry-After`) |
| 409 | `limit_exceeded` | Entitlement limit (users/companies/branches) reached, enforced under lock |
| 409 | `tenant_suspended` | Write (or non-export read, §9) refused by tenant status: suspended, cancelled, or retention. The status itself is visible to the tenant's own admin via `GET /tenant` |
| 429 | `rate_limited` | With `Retry-After`; reveals nothing about existence |
| 500 | `internal_error` | No internal detail, no stack, no SQL, no secret; `request_id` is the only handle |

No other top-level code is introduced in Phase 1A. Finer distinctions travel
in `details.reason` (stable English) where §2.4/§8/§9/§11 name them; a client
that ignores `details` still behaves correctly on `code` alone. In
particular there is no separate "grant expired" or "download expired" code:
an expired grant makes its support session unauthenticated (401) or its
start a 409 `conflict`, and an expired download is 404, per §8–§9.

### 2.6 Validation rules (all routes)

- Unknown fields are rejected, not ignored — including `tenant_id` /
  `company_id` fields on routes that do not declare them, and any attempt to
  set server-owned fields (`id`, `status`, `version` on create, `created_at`,
  permission codes outside the catalogue).
- Types are strict: a string where a UUID, boolean, integer, or enum is
  declared is 400, with no coercion. Enums accept only their declared values.
  `null` is accepted only where the schema shows the field nullable;
  omitting an optional field and sending it as `null` are distinct where the
  schema says so (e.g. `branch_id` in context selection).
- Every identifier in a body (`role_ids[]`, `company_ids[]`, …) is validated
  to exist **inside the caller's tenant/scope**; a foreign or nonexistent id
  is 404 for the whole request, with no partial application and no disclosure
  of which id failed beyond the field name.
- Per-field length/type limits are fixed in the implementation contract for
  each route before its handler is written (v2.5 §7, carried over). Until a
  limit is fixed, the route is not implemented; this draft does not invent
  the numbers. Email shape, password policy (proposed minimum length 12, no
  composition rules — specification §4.5), and code formats (company/branch/
  role `code`) are validated as declared there.
- Multipart upload (§7) validates scope field, size, extension **and** magic
  content against the allow-list; the stored name is server-generated.

### 2.7 Idempotency

- `Idempotency-Key` header is **mandatory** on: `POST /platform/tenants/provision`,
  `POST /companies`, `POST /branches`, `POST /memberships/invite`,
  `POST /exports`, `POST /support-requests`, `POST /platform/support-grants`,
  `POST /platform/support-grants/{id}/accept`, `POST /platform/admins` (C-12),
  `POST /platform/tenants/{id}/deletion-prepare`,
  `POST /platform/tenants/{id}/deletion-approve`, and
  `POST /platform/tenants/{id}/deletion-cancel`. A missing key on a mandatory
  route → 400 `validation_failed`. On other create routes the header is
  accepted and honoured if sent; whether file upload requires it is OPEN
  (§14) — until decided, upload without a key is accepted and a retried upload
  may duplicate, which the UI must not hide. Download-token issue is not
  idempotency-replayed into a second usable token: a replay returns no token
  secret and the caller must request issue again under live authorization (§9).
- Scope: tenant surface — tenant + scope/company + operation + key; platform
  surface — platform + operation + key, plus the target tenant where the
  route names one (C-12). The same key under a different scope is a different
  key. A payload hash is stored with the key.
- Same key + same payload after completion → replay of the stored status and
  body, marked `Idempotency-Replayed: true`. Replay **re-checks** session,
  context, permission, and tenant status first (§2.4 steps 2–5): a caller who
  has since lost permission or membership gets 401/403/404, not the stored
  body. Same key while the first request is in flight → 409
  `idempotency_conflict` with `Retry-After`. Same key + different payload →
  409 `idempotency_conflict`, and the original result stands.
- Retention: proposed 30 days (specification §5.5); after retention the key
  may be reused as new. Deletion preparation/approval/cancellation keys are
  retained at least as long as the deletion record and any future certificate
  policy requires (duration OPEN with §14 D10); replaying an approval returns
  the recorded approval and never counts as a second approval.
- Idempotency never substitutes for state guards: replaying an approval with
  a *new* key is a duplicate approval and fails as such (§11), and a replayed
  create does not resurrect a resource archived since.

### 2.8 Optimistic concurrency

- Mutable resources return `version` (integer, server-incremented on every
  write). PATCH and state-transition routes require `version` equal to the
  current value; a mismatch → 409 `version_conflict` with the current version
  in `details`, and nothing is written. This applies to tenant, company,
  branch, membership, role, settings (per scope, C-10), entitlements (C-10),
  support grants, platform tenant lifecycle transitions, platform admin
  disable/enable/MFA-reset, and the deletion record (§11).
- `version` is not a permission and not a lock: holding the current version
  grants nothing, and two holders of the same version race to exactly one
  success. Limit enforcement (companies/branches/memberships) is under row
  lock inside the transaction, independent of `version`, so two concurrent
  creates at the limit yield one 201 and one 409 `limit_exceeded`
  (specification §5.5).

### 2.9 Audit, rate limiting, browser protections

- Audit: every sensitive write in the route tables, plus support-session
  sensitive reads (§3.4), MFA lifecycle, platform login/recovery, deletion
  lifecycle, and export/file download (§9). Audit is append-only; corrections
  are compensating events; there is no audit edit/delete route or permission
  (specification §7.1). An audited operation that cannot write its audit event
  fails closed. Denied attempts on sensitive routes (self-approval, S write,
  foreign download) are audited in a short separate transaction that cannot
  roll back the denial.
- Rate limiting: general per IP + account/session; stricter for login,
  recovery, invitation accept, MFA challenge/recovery, bootstrap claim,
  upload, and export. Proposed design values are in the security/operations
  companion and are fixed by measurement before the pilot; 429 responses
  reveal nothing about existence.
- Browser: distinct cookie names and path scopes per session type;
  `HttpOnly; Secure; SameSite=Lax` (Strict if it does not break mail links —
  OPEN, §14); session-bound CSRF token plus Origin/Referer verification on
  every browser write, including E enrol/confirm/logout, support consent/start/end, download-token
  issue/redemption, deletion approval/cancellation, and S session-termination
  routes (§3.3); CORS
  known UI origin only, never `*` with credentials. Proposed session
  lifetimes: tenant idle 12 h / absolute 7 days; platform idle 4 h /
  absolute 12 h; enrolment E idle 15 min / absolute 60 min; support session ends with its
  grant or earlier (§8) —
  all proposed design values from specification §4.3–4.4.

## 3. Session types and backend enforcement

### 3.1 The five session types

| Type | Who | Context | Cookie / surface | Issued by |
|---|---|---|---|---|
| **T0** | Tenant identity (global user), no context chosen | none | tenant cookie, `/api/v1` | `POST /auth/login` (+ MFA challenge), `POST /invitations/accept` |
| **T** | Tenant identity with one active context | exactly one tenant + company (+ optional branch) | tenant cookie, `/api/v1` | `POST /me/context` only; replaces and revokes the previous session |
| **P** | Platform Admin with active MFA | **no tenant context, ever** | distinct platform cookie, path-scoped to `/api/v1/platform` and the platform console | `POST /platform/auth/login` + MFA challenge only (§10.1); never by enrolment confirmation |
| **E** | Platform Admin (or tenant admin only if tenant MFA is made mandatory) who has proven password/bootstrap/invitation but has no active MFA factor | enrolment purpose only; **no context, no permissions** | distinct enrolment cookie/record, enrolment surface only | Bootstrap claim, platform invitation accept, password login with no active factor, or recovery-code challenge (§10.1) |
| **S** | Named Platform Admin operator acting inside one tenant under one two-sided-approved support grant | the grant's tenant + company scope, read-only | distinct support cookie, `/api/v1` tenant surface | `POST /platform/support-grants/{id}/start` only (§8) |

Session type is a property of the server-side session record, never of a
client-supplied claim, header, or cookie value beyond the opaque token whose
hash is looked up. A cookie of one type presented to another surface is a
wrong-type session (§2.4 step 2), not a fallback: a P session cannot call
tenant routes, a T/T0 session cannot call platform routes, an E session can
call only enrol/confirm/logout/minimal enrolment status, and an S session
cannot call platform routes except its own termination (§3.3). E is not a
sub-state of P and never rotates, upgrades, or converts into P; confirmation
revokes E and the person logs in fresh with password + MFA. Whether the
same person may hold a P session and a T session simultaneously remains an
OPEN founder decision (v2.5 D6, §14); this contract works under either
answer and assumes neither.

### 3.2 Challenge and token credentials (not sessions)

- **Challenge credential** (tenant and platform): issued by login when MFA is
  enrolled, instead of a session. Single-purpose, short-lived, rate-limited.
  Tenant challenge → only `POST /auth/mfa/challenge`. Platform challenge →
  only `POST /platform/auth/mfa/challenge` and
  `POST /platform/auth/mfa/recovery-challenge`. A challenge is not a session
  and carries no context or permission. Platform recovery-code success does
  not issue P: it consumes the code, revokes the old factor/codes, and issues
  E for forced re-enrolment (§10.1; founder approval of the recovery policy
  remains OPEN, §14).
- **E session** is a full distinct session type in §3.1, not a restricted P.
  It may call only `POST /platform/auth/mfa/enroll`,
  `POST /platform/auth/mfa/confirm`, `GET /platform/auth/enrolment-status`
  (minimal state only; no permissions, no admin list, no tenant data), and
  `POST /platform/auth/logout`. Every other route rejects E as a wrong-type
  session. A tenant-side E pattern exists only if tenant MFA is made
  mandatory — OPEN (v2.5 D5, §14).

Token credentials (invitation, password-reset, bootstrap claim) are likewise
single-purpose: each is valid for exactly one route, is hashed at rest,
single-use, and expiring (proposed: invitations 72 h, password reset
60 minutes — specification §4.5; bootstrap claim expiry OPEN, §14), and
confers no session until that route succeeds (bootstrap/invitation success
issues E, never P).

### 3.3 Support session S: read-only backend enforcement

Read-only is a server property, enforced in layers so that no single missed
check in a handler can turn S into a write path. The UI hiding buttons is
not enforcement and is never relied on.

1. **Route allow-list gate (middleware, before handler):** an S session may
   reach only the GET routes in §3.4 plus the two session-termination routes
   below. Every other route — including every POST/PATCH/PUT/DELETE on the
   tenant surface, and every platform route except its own end — is refused
   403 `permission_denied` / `support_read_only` before body validation,
   before the handler, and before any business SQL. HEAD is treated as GET
   (allow-list applies, no body returned); OPTIONS is CORS preflight only and
   returns no data.
2. **Permission-set gate:** the grant carries an explicit read-only permission
   set (§8). The set can contain only `*.read` codes from §4 plus
   `entitlement.read`; a grant creation request naming any write code is
   rejected 400. An allow-listed GET whose permission is not in the grant's
   set returns 403. Allow-list ∩ permission set ∩ grant scope is the
   effective access — all three must admit the request.
3. **Scope gate:** the session context is the grant's tenant and the one
   company bound at start (§8). Company-scoped reads return only that
   company's data; a tenant-wide grant does not widen a single S session
   beyond its bound company. There is no context-switch route for S and no
   re-entry under the same grant: ending S ends the grant, and reading
   another company requires a new grant with fresh two-sided consent.
4. **Read-only transaction:** every S request runs its database work in a
   read-only transaction with the normal tenant/company RLS context (no RLS
   bypass, specification §4.4). A write attempted by any code path inside an
   S request therefore fails at the database as well as at the gates above.
   The only writes an S request may cause are its own audit/support-event
   rows, written by the audit path, never by the handler's business logic.
5. **Lifetime gate:** grant expiry, revocation, end, tenant status change to
   retention/deleted, or the operator's platform logout revokes the S session
   immediately; the next request is 401. Expiry is checked per request
   against the grant, not only at start, so a session cannot outlive its
   grant by staying active.

The two termination exceptions mutate no tenant data and are the only
non-GET routes S may call:

- `POST /auth/logout` — revokes the S session itself. Idempotent (§6).
- `POST /platform/support-grants/{id}/end` — only for the grant the S session
  is bound to; ends that grant and revokes the S session (§8). An S session
  naming any other grant id gets 404.

Both require CSRF protection like any browser write (§2.9) and are audited in
both audit stores. "Deny all writes" in this contract means: no S request can
create, modify, archive, delete, invite, approve, revoke, export, upload, or
download tenant data, under any permission set, including a grant created in
error with write codes (rejected at creation, layer 2). In particular S can
neither mint nor redeem a download token in Phase 1A (§9).

### 3.4 Support session GET allow-list (closed)

Default is deny. A GET route not listed here is denied to S even if it is
read-only for T. "Grant permission" must be present in the grant's set
(layer 2); scope narrowing (layer 3) always applies. Sensitive reads write a
support event and tenant-visible audit (specification §7.1); which reads count
as sensitive is marked ●.

| GET route | Grant permission | S access |
|---|---|---|
| `/tenant` | `tenant.read` | ● Identity fields and status only; no entitlements detail beyond status |
| `/companies` | `company.read` | ● Filtered to the bound company; never the tenant's full company list under a company-scoped grant |
| `/companies/{id}` | `company.read` | ● Bound company only; any other id → 404 |
| `/branches`, `/branches/{id}` | `branch.read` | ● Bound company only |
| `/roles`, `/roles/{id}` | `role.read` | ● Permission codes visible; no membership assignment detail |
| `/permissions` | `role.read` | Public catalogue definitions; no tenant data |
| `/settings/company` | `settings.read` | ● Bound company only |
| `/settings/tenant` | `settings.read` | ● Only under a tenant-wide grant; denied under a company-scoped grant |
| `/entitlements` | `entitlement.read` | ● Effective entitlements/limits and usage, read-only |
| `/files`, `/files/{id}` | `file.read` | ● Metadata only; never content (§9) |
| `/memberships` | `membership.read` | ◐ **Conditional:** excluded from the default grant set (exposes member emails); admitted only if the grant explicitly includes `membership.read` and the tenant approver saw that inclusion. Whether it is includable at all is OPEN (§14) |
| `/audit-logs` | `audit.read` | ◐ **Conditional:** excluded by default; explicit inclusion only, same condition as above, OPEN (§14) |
| `/exports`, `/exports/{id}` | `export.read` | ◐ **Conditional:** metadata/manifest summary only, excluded by default; explicit inclusion only. This is the v2.5 "export read" case, clarified by C-02: it never includes download |
| `/files/{id}/download-token`, `/files/{id}/download`, `/exports/{id}/download-token`, `/exports/{id}/download` | — | **Always denied to S in Phase 1A**, under any grant (§9). Granting download to support would need an explicit founder decision and a contract amendment (OPEN, §14) |
| `/support-grants`, `/support-grants/{id}` | — | Always denied: S does not inspect or manage grants, including its own, beyond the start response |
| `/me`, `/me/contexts` | — | Always denied: S is not a tenant identity; its context is the start response (§8) |
| All platform GETs | — | Always denied: tenant data is reachable only via S, platform data only via P |

The default grant permission set proposed when a creation request omits
`permission_codes[]` is the unconditioned ●/plain rows above
(`tenant.read`, `company.read`, `branch.read`, `role.read`, `settings.read`,
`entitlement.read`, `file.read`), narrowed by scope. The default set and the
conditional rows are OPEN for founder confirmation (§14); until confirmed, a
grant must name its permission set explicitly and the tenant approver approves
that exact set — approval of a grant whose set later widens is not approval
of the widened set, and widening requires a new grant.

## 4. Unified permission catalogue (closed for Phase 1A)

Every route in §5–§11 names exactly one catalogue code or an explicit
"session only" justification. No code exists without a route; no route exists
without a code or justification. Codes marked † are the C-08 additions and
exist only if this draft is approved.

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
`platform.tenant.deletion_cancel` †,
`platform.entitlement.update`,
`platform.support.grant`, `platform.support.end`, `platform.support.read` †,
`platform.ops.read`, `platform.ops.job_retry`, `platform.ops.backup_verify`,
`platform.audit.read`,
`platform.admin.manage`

Rules (v2.5, preserved, with C-08 additions noted):

- A tenant admin holds all tenant permissions by default **except** approving
  their own support request. Support requires two-sided consent (§8): a
  tenant request still needs platform acceptance naming the operator and a
  second tenant approver; a platform request still needs tenant approval of
  the named operator. Deletion preparation/approval/execution-authorization/
  cancellation is platform-only (§11); no tenant permission reaches it, and
  **no `platform.tenant.deletion_execute` permission or execute route exists
  in Phase 1A** (future phase only, behind legal approval).
- `role.assign` is distinct from `membership.update`: changing a membership's
  roles requires `role.assign`; changing scopes/status requires
  `membership.update`/`disable`/`enable`. Both are audited with before/after.
- Archive is the only removal for company/branch/role; there is no hard-delete
  route. Archiving a company/branch/role still in use returns 409 `conflict`
  naming the blocking count, never a cascade.
- `file.read` (metadata/list) and `file.download` (content) are distinct;
  `export.read` (state/manifest) and `export.download` (content) are
  distinct; upload/export scope (tenant vs company) is an explicit validated
  field (§7, §9).
- Support reject (§8) reuses `support.approve` — the authority that decides a
  request decides it either way. Platform support cancel (§8) reuses
  `platform.support.end` — the authority that terminates a grant terminates it
  in any state. Platform admin disable/enable/MFA-reset (§10.2) reuse
  `platform.admin.manage`. No further codes are added for these.
- MFA self-service, context selection, bootstrap claim, invitation accept,
  E enrol/confirm/logout/enrolment-status, and `GET /platform/me` (full P
  only) are **session-only** by design (identity acts on
  itself, or no identity exists yet), justified here explicitly; they still
  require password re-confirmation where stated, rate limits, and audit. They
  are not permission-free routes.
- Platform permissions are granted to Platform Admin accounts by a mechanism
  outside this contract's routes (no route edits platform permission
  assignments in Phase 1A); how assignments are made and reviewed is OPEN
  (§14) and must be settled before production, because deletion dual approval
  (§11) depends on who holds which deletion permission.

## 5. Complete route / session compatibility matrix

This matrix is the contract (C-01). §6–§11 detail behaviour; if a detail
table and this matrix ever disagree, the matrix governs session admission and
the disagreement is a defect to fix before approval, not an implementation
choice.

Legend: **✓** admitted (still subject to permission, context, scope, status,
and validation); **—** denied (401 if no valid session of an admitted type is
presented, 403 `session_type_mismatch` if a valid session of a denied type is
presented, §2.4 — except T0 on context-bound tenant routes, which is 404 per
§5.2); **◐** admitted only under the condition named in the notes.
"None / token / challenge" covers callers with no session, a single-purpose
token, or an MFA challenge credential (§3.2); a ✓ there names exactly which
credential. **E is its own column** and is denied everywhere except its four
enrolment routes. Routes are shown without the `/api/v1` prefix; platform
routes carry their `/platform` segment.

### 5.1 Identity, context, health

| Route | Permission | None/token/challenge | T0 | T | P | E | S | Notes |
|---|---|---|---|---|---|---|---|---|
| POST `/auth/login` | session only | ✓ none | — | — | — | — | — | Existing session is not a login path; logout first |
| POST `/auth/mfa/challenge` | session only | ✓ tenant challenge only | — | — | — | — | — | Challenge cannot call anything else |
| POST `/auth/logout` | session only | — | ✓ | ✓ | — | — | ✓ | S: own session only (§3.3). P uses `/platform/auth/logout` |
| POST `/auth/password-reset/request` | session only | ✓ none | — | — | — | — | — | Uniform 202 (§6) |
| POST `/auth/password-reset/confirm` | session only | ✓ reset token only | — | — | — | — | — | Revokes all identity sessions |
| POST `/invitations/accept` | session only | ✓ invitation token only | — | — | — | — | — | Issues T0 |
| GET `/me` | session only | — | ✓ | ✓ | — | — | — | S denied (§3.4) |
| GET `/me/contexts` | session only | — | ✓ | ✓ | — | — | — |  |
| POST `/me/context` | session only + membership | — | ✓ | ✓ | — | — | — | Issues new T, revokes old session |
| POST `/me/mfa/enroll` | session only + password | — | ✓ | ✓ | — | — | — |  |
| POST `/me/mfa/confirm` | session only | — | ✓ | ✓ | — | — | — |  |
| POST `/me/mfa/disable` | session only + password + code | — | ✓ | ✓ | — | — | — | Tenant policy may forbid for admins (OPEN) |
| POST `/me/mfa/recovery-codes/regenerate` | session only + password + code | — | ✓ | ✓ | — | — | — | C-04 |
| GET `/health/live` | public | ✓ none | ✓ | ✓ | ✓ | — | ✓ | No data; session ignored |
| GET `/health/ready` | infrastructure | ◐ internal network only | ◐ | ◐ | ◐ | — | ◐ | Not reachable from public ingress, any session |

### 5.2 Tenant routes

T is admitted subject to permission/scope/status. T0 is denied on every route
in this table (no context → §2.4 step 4; presented as a valid session of the
wrong state for the route, the response is 404 `resource_not_found` for
context-bound resources, never data). P is denied on every route in this
table without exception: platform access to tenant data exists only as S
under a grant. S is admitted only per §3.4.

| Route | Permission | None/token/challenge | T0 | T | P | E | S | Notes |
|---|---|---|---|---|---|---|---|---|
| GET `/tenant` | `tenant.read` | — | — | ✓ | — | — | ◐ | S: §3.4 |
| PATCH `/tenant` | `tenant.update` | — | — | ✓ | — | — | — | S write denied |
| GET `/companies` | `company.read` | — | — | ✓ | — | — | ◐ | S: bound company only |
| POST `/companies` | `company.create` | — | — | ✓ | — | — | — | Idempotency mandatory |
| GET `/companies/{id}` | `company.read` | — | — | ✓ | — | — | ◐ | S: bound company only, else 404 |
| PATCH `/companies/{id}` | `company.update` | — | — | ✓ | — | — | — |  |
| POST `/companies/{id}/archive` | `company.archive` | — | — | ✓ | — | — | — |  |
| GET `/branches` | `branch.read` | — | — | ✓ | — | — | ◐ | Context/grant company only |
| POST `/branches` | `branch.create` | — | — | ✓ | — | — | — | Idempotency mandatory |
| GET `/branches/{id}` | `branch.read` | — | — | ✓ | — | — | ◐ |  |
| PATCH `/branches/{id}` | `branch.update` | — | — | ✓ | — | — | — |  |
| POST `/branches/{id}/archive` | `branch.archive` | — | — | ✓ | — | — | — |  |
| GET `/memberships` | `membership.read` | — | — | ✓ | — | — | ◐ | S: conditional, §3.4 |
| POST `/memberships/invite` | `membership.invite` (+`role.assign` if roles included) | — | — | ✓ | — | — | — | Idempotency mandatory |
| PATCH `/memberships/{id}` | `membership.update` (+`role.assign` if `role_ids` present) | — | — | ✓ | — | — | — |  |
| POST `/memberships/{id}/disable` | `membership.disable` | — | — | ✓ | — | — | — |  |
| POST `/memberships/{id}/enable` | `membership.enable` | — | — | ✓ | — | — | — |  |
| GET `/roles` | `role.read` | — | — | ✓ | — | — | ◐ |  |
| GET `/roles/{id}` | `role.read` | — | — | ✓ | — | — | ◐ |  |
| POST `/roles` | `role.create` | — | — | ✓ | — | — | — |  |
| PATCH `/roles/{id}` | `role.update` | — | — | ✓ | — | — | — |  |
| POST `/roles/{id}/archive` | `role.archive` | — | — | ✓ | — | — | — |  |
| GET `/permissions` | `role.read` | — | — | ✓ | — | — | ◐ | Public definitions only |
| GET `/settings/tenant` | `settings.read` | — | — | ✓ | — | — | ◐ | S: tenant-wide grant only |
| PATCH `/settings/tenant` | `settings.update` | — | — | ✓ | — | — | — |  |
| GET `/settings/company` | `settings.read` | — | — | ✓ | — | — | ◐ |  |
| PATCH `/settings/company` | `settings.update` | — | — | ✓ | — | — | — |  |
| POST `/files` | `file.upload` | — | — | ✓ | — | — | — |  |
| GET `/files` | `file.read` | — | — | ✓ | — | — | ◐ | C-09; S metadata only |
| GET `/files/{id}` | `file.read` | — | — | ✓ | — | — | ◐ | Metadata only |
| POST `/files/{id}/download-token` | `file.download` | — | — | ✓ | — | — | — | Issue backend token (§9); S/E/P denied |
| POST `/files/{id}/download` | `file.download` + download token | — | — | ✓ | — | — | — | Redeem; live re-check every request (§9); no signed link |
| DELETE `/files/{id}` | `file.delete` | — | — | ✓ | — | — | — | Archives (§7) |
| POST `/exports` | `export.create` | — | — | ✓ | — | — | — | Idempotency mandatory; suspended/cancelled exception §9 |
| GET `/exports` | `export.read` | — | — | ✓ | — | — | ◐ | S: conditional metadata, §3.4 |
| GET `/exports/{id}` | `export.read` | — | — | ✓ | — | — | ◐ | No download URL (§9) |
| POST `/exports/{id}/download-token` | `export.download` | — | — | ✓ | — | — | — | Issue within proposed 24 h window (§9); S/E/P denied |
| POST `/exports/{id}/download` | `export.download` + download token | — | — | ✓ | — | — | — | Redeem; live re-check every request (§9); 24 h is not a bearer link |
| GET `/audit-logs` | `audit.read` | — | — | ✓ | — | — | ◐ | S: conditional, §3.4 |
| POST `/support-requests` | `support.request` | — | — | ✓ | — | — | — | Idempotency mandatory; control-plane while suspended/cancelled (§8) |
| GET `/support-grants` | `support.read` | — | — | ✓ | — | — | — | S denied (§3.4) |
| GET `/support-grants/{id}` | `support.read` | — | — | ✓ | — | — | — | C-09 |
| POST `/support-grants/{id}/approve` | `support.approve` | — | — | ✓ | — | — | — | Named operator required first; requester cannot self-approve; control-plane while suspended/cancelled (§8) |
| POST `/support-grants/{id}/reject` | `support.approve` | — | — | ✓ | — | — | — | C-06; control-plane while suspended/cancelled (§8) |
| POST `/support-grants/{id}/revoke` | `support.revoke` | — | — | ✓ | — | — | — | Revokes S immediately; control-plane while suspended/cancelled (§8) |
| GET `/entitlements` | `entitlement.read` | — | — | ✓ | — | — | ◐ | Read-only |

### 5.3 Platform routes

T0, T, and S are denied on every route in this table except the single S
termination row marked. E is admitted only on its four enrolment routes; a
full P session calling enrol/confirm gets 409 `conflict` (factor already
active), never a second factor (§10.1).

| Route | Permission | None/token/challenge | T0 | T | P | E | S | Notes |
|---|---|---|---|---|---|---|---|---|
| POST `/platform/bootstrap/claim` | session only (bootstrap token) | ◐ bootstrap token, only while zero Platform Admins exist | — | — | — | — | — | C-03; conditional on OPEN mechanism decision (§10.1, §14) |
| POST `/platform/invitations/accept` | session only (invitation token) | ✓ invitation token only | — | — | — | — | — | C-03; issues E, never P |
| POST `/platform/auth/login` | session only | ✓ none | — | — | — | — | — | Always MFA challenge (factor active) or E (no factor), never full P directly (§10.1) |
| POST `/platform/auth/mfa/challenge` | session only | ✓ platform challenge only | — | — | — | — | — | Issues full P |
| POST `/platform/auth/mfa/recovery-challenge` | session only | ✓ platform challenge + recovery code | — | — | — | — | — | C-03; success issues E for re-enrolment, never P (§10.1) |
| POST `/platform/auth/logout` | session only | — | — | — | ✓ P | ✓ E own session | — | P logout also revokes operator's S sessions; E logout revokes only E |
| POST `/platform/auth/password-reset/request` | session only | ✓ none | — | — | — | — | — | Uniform 202 |
| POST `/platform/auth/password-reset/confirm` | session only | ✓ reset token only | — | — | — | — | — | Revokes all P/E/S of the account |
| POST `/platform/auth/mfa/enroll` | session only + password | — | — | — | — | ✓ E only | — | C-03; full P cannot enrol a second factor |
| POST `/platform/auth/mfa/confirm` | session only | — | — | — | — | ✓ E only | — | Revokes E, issues no P; fresh password+MFA login required |
| POST `/platform/auth/mfa/recovery-codes/regenerate` | session only + password + code | — | — | — | ✓ full P only | — | — | C-03/C-04 |
| GET `/platform/auth/enrolment-status` | session only | — | — | — | — | ✓ E only | — | Minimal enrolment state only; no permissions/data |
| GET `/platform/me` | session only | — | — | — | ✓ full P only | — | — | Own identity, permissions, MFA state; E denied |
| POST `/platform/admins` | `platform.admin.manage` | — | — | — | ✓ | — | — | Invite; idempotency mandatory (C-12) |
| GET `/platform/admins` | `platform.admin.manage` | — | — | — | ✓ | — | — | C-03 |
| GET `/platform/admins/{id}` | `platform.admin.manage` | — | — | — | ✓ | — | — | C-03 |
| POST `/platform/admins/{id}/disable` | `platform.admin.manage` | — | — | — | ✓ | — | — | C-03; not self, not last admin |
| POST `/platform/admins/{id}/enable` | `platform.admin.manage` | — | — | — | ✓ | — | — | C-03 |
| POST `/platform/admins/{id}/mfa-reset` | `platform.admin.manage` + password | — | — | — | ✓ | — | — | C-03; never self (§10.1) |
| POST `/platform/tenants/provision` | `platform.tenant.provision` | — | — | — | ✓ | — | — | Idempotency mandatory |
| GET `/platform/tenants` | `platform.tenant.read` | — | — | — | ✓ | — | — | No business data |
| GET `/platform/tenants/{id}` | `platform.tenant.read` | — | — | — | ✓ | — | — | Summary only |
| POST `/platform/tenants/{id}/suspend` | `platform.tenant.suspend` | — | — | — | ✓ | — | — |  |
| POST `/platform/tenants/{id}/reactivate` | `platform.tenant.reactivate` | — | — | — | ✓ | — | — |  |
| POST `/platform/tenants/{id}/cancel` | `platform.tenant.cancel` | — | — | — | ✓ | — | — | Distinct from suspend |
| PUT `/platform/tenants/{id}/entitlements` | `platform.entitlement.update` | — | — | — | ✓ | — | — | `version` required (C-10) |
| POST `/platform/support-grants` | `platform.support.grant` | — | — | — | ✓ | — | — | Idempotency mandatory; named operator required; tenant approval required before use; control-plane while suspended/cancelled (§8) |
| GET `/platform/support-grants` | `platform.support.read` † | — | — | — | ✓ | — | — | C-06/C-08 |
| GET `/platform/support-grants/{id}` | `platform.support.read` † | — | — | — | ✓ | — | — | C-06/C-08 |
| POST `/platform/support-grants/{id}/accept` | `platform.support.grant` | — | — | — | ✓ | — | — | Platform acceptance naming operator for tenant-initiated grant (§8); idempotency mandatory; control-plane while suspended/cancelled |
| POST `/platform/support-grants/{id}/start` | `platform.support.grant` | — | — | — | ✓ named operator only | — | — | Issues S once; P retained server-side, tenant data only via S; control-plane while suspended/cancelled (§8) |
| POST `/platform/support-grants/{id}/end` | `platform.support.end` | — | — | — | ✓ | — | ◐ own grant only | The one platform route S may call (§3.3) |
| POST `/platform/support-grants/{id}/cancel` | `platform.support.end` | — | — | — | ✓ | — | — | C-06; requested grants (§8) |
| GET `/platform/ops/health` | `platform.ops.read` | — | — | — | ✓ | — | — | No customer content |
| GET `/platform/ops/jobs` | `platform.ops.read` | — | — | — | ✓ | — | — |  |
| GET `/platform/ops/backups` | `platform.ops.read` | — | — | — | ✓ | — | — | Catalogue only |
| POST `/platform/ops/jobs/{id}/retry` | `platform.ops.job_retry` | — | — | — | ✓ | — | — |  |
| POST `/platform/ops/backups/{id}/verify` | `platform.ops.backup_verify` | — | — | — | ✓ | — | — |  |
| GET `/platform/audit-logs` | `platform.audit.read` | — | — | — | ✓ | — | — |  |
| POST `/platform/tenants/{id}/deletion-prepare` | `platform.tenant.deletion_prepare` | — | — | — | ✓ | — | — | Idempotency mandatory (§11) |
| GET `/platform/tenants/{id}/deletion` | `platform.tenant.read` | — | — | — | ✓ | — | — | C-07; status only, no content |
| POST `/platform/tenants/{id}/deletion-approve` | `platform.tenant.deletion_approve` | — | — | — | ✓ | — | — | Dual, no self/duplicate (§11) |
| POST `/platform/tenants/{id}/deletion-cancel` | `platform.tenant.deletion_cancel` † | — | — | — | ✓ | — | — | C-07/C-08 (§11); idempotency mandatory |

There is deliberately **no** `POST /platform/auth/mfa/disable` route: a
Platform Admin factor is removed only by a second admin's MFA reset
(§10.1) or by disabling the account. There is likewise **no**
`POST /platform/tenants/{id}/deletion-execute` route and no deletion-execute
permission in Phase 1A (§11): a request to either path is 404 like any
unlisted route. There is no route by which P reads tenant business data, no
route by which T/T0/E reads platform data, and no route that converts one
session type into another. Issuance routes create a new distinct session and
revoke or bound the predecessor as stated (context selection T0/T→T, grant
start P→S); enrolment confirmation creates **no** session — E is revoked and
P is obtained only by a fresh password+MFA login.

## 6. Identity and context routes (no context or optional context)

Session admission per §5.1. All routes rate-limited; login, recovery,
invitation, and MFA routes stricter (§2.9).

| Method / route | Request schema | Success | Errors / behaviour |
|---|---|---|---|
| POST `/auth/login` | `{email, password}` | 200 T0 session cookie; or, if MFA enrolled, 200 `{mfa_required:true, challenge_id}` with **no** session | Uniform 401 for unknown email / wrong password (same body, same timing class); 429; audit success and aggregated failure. A disabled identity and an identity whose memberships are all disabled still authenticate to T0 with no contexts — membership state is not disclosed at login |
| POST `/auth/mfa/challenge` | `{challenge_id, code}` | 200 T0 session cookie | 401 wrong/expired code or expired challenge; challenge single-purpose, attempts rate-limited and counted; audit. Recovery codes are **not** accepted here for tenant accounts unless the founders decide otherwise (OPEN, §14); platform recovery has its own route (§10.1) |
| POST `/auth/logout` | `{}` | 204, session revoked | Idempotent: already-revoked or expired session still 204. For S, revokes only the S session; the grant itself is unaffected unless ended/revoked (§8). CSRF required |
| POST `/auth/password-reset/request` | `{email}` | 202 uniform body whether or not the email exists | 429; mail via outbox; no existence disclosure in body, status, or timing class |
| POST `/auth/password-reset/confirm` | `{token, new_password}` | 204; **all** identity sessions (T0/T) revoked; MFA factor unchanged | 400 weak password (policy §2.6); 401 invalid/expired/used token; audit; new-login notification per specification §4.6 compensation controls |
| POST `/invitations/accept` | `{token, password?}` — password required only when creating the identity, forbidden when linking an existing one | 200 T0 session; exactly one membership activated | 401 invalid/expired/used token; 409 `conflict` identity conflict (email already bound to a different identity state); limit re-checked at acceptance under lock → 409 `limit_exceeded`, invitation remains usable until expiry if the limit is raised; audit |
| GET `/me` | — | `{user, memberships[], context?}` | Own identity only; no other user's data; 401 no session |
| GET `/me/contexts` | — | Allowed tenants/companies/branches for selection, with tenant status | Only memberships in scope; disabled memberships omitted; suspended/cancelled tenants shown with status so the UI can explain read/export-only access (§9) |
| POST `/me/context` | `{tenant_id, company_id, branch_id?}` with values from `/me/contexts` | 200 + new T session cookie, old session revoked, `{tenant, company, branch, permissions[]}` | 404 membership/scope/status unavailable, no disclosure; branch required if membership is branch-restricted and no allowed branch is implied → 400 naming `branch_id`; audit; rate limit. Selecting a suspended/cancelled tenant succeeds for an admin (read/export, §9) and fails 404 for a non-admin member — proposed, tied to the status table (specification §4.7) and OPEN with it (§14) |
| POST `/me/mfa/enroll` | `{password}` | `{secret_provisioning_uri, recovery_codes[]}` shown **once**; factor pending, codes inactive until confirm | 403 wrong password; 409 `conflict` already enrolled (disable or regenerate instead); enrolment expires if unconfirmed (duration fixed in implementation contract); audit |
| POST `/me/mfa/confirm` | `{code}` | 204, factor active, recovery codes active | 401 wrong/expired code; audit. Confirming does not rotate the session (the session was already authenticated); the next login requires the factor |
| POST `/me/mfa/disable` | `{password, code}` | 204; recovery codes invalidated | 403 wrong password/code; audit; tenant policy may forbid disabling for tenant admins — founder decision OPEN (v2.5 D5) |
| POST `/me/mfa/recovery-codes/regenerate` | `{password, code}` | `{recovery_codes[]}` shown once; previous codes invalidated immediately | 403 wrong password/code; 409 no active factor; audit. Code count fixed in implementation contract, not invented here |
| GET `/health/live` | — | 200 `{status:"ok"}`, no data | Rate limit |
| GET `/health/ready` | — | 200/503 dependency status, no tenant data | Internal network only; not reachable from public ingress; definition fixed at deployment design |

Example context switch (unchanged from v2.5):

```json
// POST /api/v1/me/context
{"tenant_id":"<uuid-from-me-contexts>","company_id":"<uuid>","branch_id":null}
// 200 + Set-Cookie new session; old session revoked
{"data":{"tenant":{"id":"...","name":"..."},"company":{"id":"...","name":"..."},"branch":null,"permissions":["company.read"]}}
// membership absent or company of another tenant
{"error":{"code":"resource_not_found","message_ar":"السياق المطلوب غير متاح","request_id":"..."}}
```

## 7. Tenant routes (T mandatory; S only per §3.4)

Context company/branch come from the session, never the body (§2.2). Writes
against a suspended/cancelled/retention tenant return 409
`tenant_suspended` except the control-plane exceptions in §8–§9 (support
request/approve/reject/revoke, export create, download-token issue/redemption
for an authorized admin, and notice acknowledgement while suspended, and
while cancelled within its window); reads follow the
status table (specification §4.7) as specified in §9.3 for files/exports and
by the same principle elsewhere: suspended = tenant-admin read only,
cancelled = read/export within the announced window, retention/deleted = no
tenant login. The announced window and retention durations are OPEN legal/
commercial decisions (v2.5 D10); the mechanism is contracted here, the
durations are not invented.

| Method / route | Permission | Request schema | Success | Idempotency / concurrency / audit / notes |
|---|---|---|---|---|
| GET `/tenant` | `tenant.read` | — | Tenant identity fields + status | Status visible to own members; S per §3.4 |
| PATCH `/tenant` | `tenant.update` | `{name?, version}` only; status, entitlements, country not tenant-editable (unknown/forbidden field → 400) | 200 tenant | Audit before/after; 409 `version_conflict` |
| GET `/companies` | `company.read` | Pagination, filter `status`, sort allow-list `name,created_at` | List | Scope: tenant; S narrowed to bound company |
| POST `/companies` | `company.create` | `{code, name, country_code, base_currency, timezone, fiscal_year_start_month}` shape-validated only in 1A, no country compliance claim | 201 company | Idempotency mandatory; limit under lock → 409 `limit_exceeded`; duplicate `code` in tenant → 409 `conflict`; audit. Creating a company does not switch the session context to it |
| GET `/companies/{id}` | `company.read` | — | Company | 404 foreign company |
| PATCH `/companies/{id}` | `company.update` | `{name?, timezone?, version}`; `code`, `country_code`, `base_currency` immutable after creation (sending them → 400) | 200 | Audit; 409 version |
| POST `/companies/{id}/archive` | `company.archive` | `{version}` | 200 archived | 409 `conflict` if active branches/memberships scope it, naming blocking count; archiving the session's own context company revokes sessions bound to it; audit |
| GET `/branches` | `branch.read` | Pagination, filter `status` | List for context company | Company from session, never body |
| POST `/branches` | `branch.create` | `{code, name}` | 201 branch in context company | Idempotency mandatory; limit; duplicate `code` in company → 409; audit |
| GET `/branches/{id}` | `branch.read` | — | Branch | 404 sibling-company branch |
| PATCH `/branches/{id}` | `branch.update` | `{name?, version}` | 200 | Audit; 409 version |
| POST `/branches/{id}/archive` | `branch.archive` | `{version}` | 200 archived | 409 if memberships scope it; audit |
| GET `/memberships` | `membership.read` | Pagination, filter `status` | List with roles and scopes | No password/token fields ever; S conditional (§3.4) |
| POST `/memberships/invite` | `membership.invite` (+`role.assign` if roles included) | `{email, role_ids[], company_scope:{type:"all"\|"list", company_ids[]}, branch_scope?}`; every id validated inside tenant; `all` is recorded as intentional, absent scope is never "all" | 201 membership `invited` | Idempotency mandatory; limit; duplicate active/invited membership for the email in this tenant → 409 `conflict`; mail via outbox; audit. Inviting does not disclose whether the email already has an identity in another tenant |
| PATCH `/memberships/{id}` | `membership.update` (+`role.assign` if `role_ids` present) | `{company_scope?, branch_scope?, role_ids?, version}` | 200 | Scope to a foreign company → 404; narrowing scope revokes the member's context sessions that fall outside the new scope; audit before/after. A member cannot widen their own scope/roles unless they hold the permissions and the change is audited — self-escalation guard beyond that is OPEN (§14) |
| POST `/memberships/{id}/disable` | `membership.disable` | `{version}` | 200 disabled; its context sessions for this tenant revoked immediately | Cannot disable the last tenant admin → 409 `conflict`; cannot disable oneself if that would breach the same guard; identity and other tenants unaffected; audit |
| POST `/memberships/{id}/enable` | `membership.enable` | `{version}` | 200 active | Limit re-checked under lock; audit. Enabling does not restore revoked sessions |
| GET `/roles`, GET `/roles/{id}` | `role.read` | Pagination | List/role with permission codes | S per §3.4 |
| POST `/roles` | `role.create` | `{code, name, permission_codes[]}` codes from catalogue (§4) only, tenant codes only — a `platform.*` code → 400 | 201 role | Unknown code → 400; duplicate `code` → 409; audit |
| PATCH `/roles/{id}` | `role.update` | `{name?, permission_codes?, version}` | 200 | Removing a permission takes effect on the next request of every holder (no stale permission in session); audit before/after |
| POST `/roles/{id}/archive` | `role.archive` | `{version}` | 200 archived | 409 if memberships hold it; template roles archivable only if unused; audit |
| GET `/permissions` | `role.read` | — | Closed Phase 1A catalogue with owner module | Public definitions only, no tenant data |
| GET `/settings/tenant`, GET `/settings/company` | `settings.read` | — | Registered keys with effective values + scope `version` | Unregistered keys never returned |
| PATCH `/settings/tenant`, PATCH `/settings/company` | `settings.update` | `{values:{key:value}, version}` registered keys only, typed validation per key | 200 effective values + new `version` | Unknown key/wrong type → 400 naming the key; stale version → 409 (C-10); audit masked before/after. Partial application never happens: one bad key rejects the whole PATCH |
| POST `/files` | `file.upload` | Multipart `{file, scope:"tenant"\|"company"}`; company from session when `scope=company` | 201 metadata `{id, scope, company_id?, size, sha256, status}` | Size/type allow-list (§2.6); audit; upload rate limit; suspended/cancelled tenant → 409 `tenant_suspended`. Object written under a temporary key, metadata committed in transaction; orphan cleanup by job (specification §3.4) |
| GET `/files` | `file.read` | Pagination, filter `scope`, `status` | Metadata list within scope: tenant-scope files plus context-company files | C-09. No content, no download URL in list responses |
| GET `/files/{id}` | `file.read` | — | Metadata only | 404 foreign/out-of-scope file |
| POST `/files/{id}/download-token` | `file.download` | `{}` | 200 `{download_token, expires_at}` shown once | Backend-mediated issue (§9); token hashed at rest, bound to actor/session/scope/resource/purpose; audit issue/denial |
| POST `/files/{id}/download` | `file.download` + token | `{download_token}` | 200 content, `Content-Disposition: attachment`, safe type | Redemption re-checks live authorization on every request (§9); single-redemption; audit every download and denied attempt by an authenticated caller; no signed/bearer link |
| DELETE `/files/{id}` | `file.delete` | — | 204; file archived, object removed by job after announced retention | Audit; repeat delete → 404; outstanding download tokens invalidated immediately (§9). Retention duration OPEN (D10) |
| POST `/exports` | `export.create` | `{scope:"tenant"\|"company"}`; company from session | 202 export request `{id, scope, status:"requested"}` | Idempotency mandatory; audit; export rate limit; allowed while suspended/cancelled (§9), refused in retention/deleted |
| GET `/exports`, GET `/exports/{id}` | `export.read` | Pagination | Request state; manifest summary (scope, schema version, timestamp, row counts, hashes) when ready | **No download URL in list or detail responses** (§9); a failed export shows failure state, never a partial download |
| POST `/exports/{id}/download-token` | `export.download` | `{}` | 200 `{download_token, expires_at}` shown once | Issue only within proposed 24 h window from ready (§9); that window is not a bearer link; audit issue/denial |
| POST `/exports/{id}/download` | `export.download` + token | `{download_token}` | ZIP content | Redemption re-checks live authorization on every request (§9); token expired/consumed or issue window elapsed → 404; audit |
| GET `/audit-logs` | `audit.read` | Pagination, filter `action, actor_id, from, to` | Masked tenant audit, newest first | No platform-internal detail; the read itself is not audited for T, but is a support event when read by S under conditional inclusion (§3.4) |
| POST `/support-requests` | `support.request` | §8 | 201 grant `requested` | Idempotency mandatory; §8; control-plane while suspended/cancelled |
| GET `/support-grants`, GET `/support-grants/{id}` | `support.read` | Pagination, filter `status` | Grants with state, scope, permission set, expiry | Tenant-visible trace of all support access (§8) |
| POST `/support-grants/{id}/approve` | `support.approve` | `{version}` | 200 grant `approved` | Named operator + platform acceptance required first; requester cannot approve own request → 403; control-plane while suspended/cancelled (§8) |
| POST `/support-grants/{id}/reject` | `support.approve` | `{version, reason?}` | 200 grant `rejected` | C-06; §8 |
| POST `/support-grants/{id}/revoke` | `support.revoke` | `{version}` | 200 grant `revoked`; S session revoked immediately | §8; platform notified |
| GET `/entitlements` | `entitlement.read` | — | Effective entitlements and limits with current usage | Read-only; changes are platform routes (§10.3) |

## 8. Support grant lifecycle: two-sided consent, named operator

Break-glass support is read-only, grant-bound, time-limited, and visible to
the tenant (specification §4.8). A Platform Admin never enters tenant data
with a P session; entry is only the S session issued at start to the grant's
**named operator**, after **both** sides have consented to the same grant
record: platform acceptance naming the operator, and tenant approval of that
named operator, scope, permission set, reason, and duration. Neither side can
consent for the other, and consent is never inferred from a ticket, email, or
silence. There is no standing support access and no emergency bypass in
Phase 1A; any bypass is an OPEN founder decision requiring a contract
amendment (§14).

### 8.1 Grant record and creation fields

A grant carries: `id`, tenant, optional company scope (absent = tenant-wide,
recorded intentionally), reason/ticket, requested-by (tenant membership
**or** Platform Admin), platform accepter, `operator_admin_id` (the one
named Platform Admin who may start it), tenant approver, read-only
`permission_codes[]` (§3.4), `duration_minutes`, `requested_at`,
`approval_expires_at` (proposed: 24 hours after tenant approval to start),
`started_at`, `expires_at` (set at first start: start + duration; proposed
maximum active duration 4 hours, OPEN §14), state, and `version`. The
operator, scope, permission set, reason, and duration shown to the tenant
approver are the exact values approved; widening any of them, changing the
operator, or extending duration requires a new grant with fresh two-sided
consent — never an in-place edit or prolongation.

Creation routes (either side may initiate; both consents are always required
before use):

| Route | Permission | Request | Success | Rules |
|---|---|---|---|---|
| POST `/support-requests` (T) | `support.request` | `{reason, company_id?, duration_minutes, permission_codes?}` — `company_id` must be inside the caller's scope; duration within the proposed maximum (OPEN, §14) | 201 grant `requested` | Idempotency mandatory; audit both stores; platform notified via outbox. This is tenant *request*, not tenant approval: the requesting member cannot approve it, platform acceptance must name the operator first (§8.2), and a second tenant member holding `support.approve` must then approve. No single-admin-tenant exception is built (OPEN, §14) |
| POST `/platform/support-grants` (P) | `platform.support.grant` | `{tenant_id, operator_admin_id, company_id?, reason, duration_minutes, permission_codes?}` — company must belong to the named tenant, operator must be an active Platform Admin, else 404/409 | 201 grant `requested` with platform acceptance recorded | Idempotency mandatory; audit both stores; tenant notified. Creation records the platform side's consent and names the operator; it creates no access by itself — tenant approval is still required and an unapproved grant cannot be started |

Validation common to both: `reason` required non-empty; `duration_minutes`
positive integer within the proposed maximum (above → 400); every
`permission_codes[]` entry a tenant `*.read`/`entitlement.read` code — a
write code, a `platform.*` code, a download code, or an unknown code → 400
for the whole request; omitted `permission_codes` means the proposed default
set (§3.4), stored explicitly on the grant so the approver approves a
concrete set, never "whatever the default later becomes". Conditional codes
(`membership.read`, `audit.read`, `export.read`) are stored and displayed to
the approver as conditional inclusions (§3.4); `export.read` is metadata
only and never includes download.

**Control-plane status rule.** Request, platform accept, tenant
approve/reject/revoke, platform cancel, start, continue, and end are
control-plane acts: permitted while the tenant is `active`, while
`suspended`, and while `cancelled` within its announced window, each
individually permissioned and audited. They are **not** permitted in
`provisioning` (platform operations metadata only), `retention` (entry into
retention terminates approved/active grants and revokes S), or `deleted`.
Suspension/cancellation therefore does not block getting help or withdrawing
consent; it still blocks every business-data write (§7, §9.3).

### 8.2 State machine and transitions

States: `requested → approved → active → ended | expired | revoked |
terminated`, with `requested → rejected | cancelled | expired | revoked`
and `approved → ended | expired | revoked | terminated`. Terminal states:
`rejected`, `cancelled`, `ended`, `expired`, `revoked`, `terminated`. No
transition leaves a terminal state, a grant is started **once**, and ending
S ends the grant; a new need, another company, or a different operator is a
new grant. Every transition requires the grant's current `version` (except
system expiry/termination), is audited in **both** the tenant and platform
audit stores, and notifies the other side via outbox. A transition attempted
from the wrong state → 409 `conflict` with the current state in `details`; a
stale version → 409 `version_conflict`. Two racing transitions resolve to
exactly one success.

| Transition | Route | Actor / permission | From → to | Rules |
|---|---|---|---|---|
| Platform accept | POST `/platform/support-grants/{id}/accept` `{operator_admin_id, version}` | P, `platform.support.grant` | `requested → requested` (platform consent recorded) | Required for a tenant-initiated grant before tenant approval can complete; names the one operator (active Platform Admin) the tenant approver will see. Idempotency mandatory. For a platform-initiated grant this consent and operator were recorded at creation and accept → 409. Changing the operator after tenant approval is impossible — new grant. Control-plane while suspended/cancelled |
| Approve | POST `/support-grants/{id}/approve` `{version}` | T, `support.approve` | `requested → approved` | Requires platform acceptance and a named operator already on the grant, else 409 `conflict`. **Requester cannot approve their own request → 403** `permission_denied`, by membership identity, even holding `support.approve` as tenant admin. Approval fixes the operator/scope/permission set/duration as displayed and sets `approval_expires_at`; approving after the request has expired → 409. Control-plane while suspended/cancelled. Audit both stores; platform notified |
| Reject | POST `/support-grants/{id}/reject` `{version, reason?}` | T, `support.approve` | `requested → rejected` | C-06. The requester may withdraw via revoke instead; reject is the approver's refusal. Reason tenant-visible and platform-visible; control-plane while suspended/cancelled; audit both |
| Revoke | POST `/support-grants/{id}/revoke` `{version}` | T, `support.revoke` | `requested`/`approved`/`active → revoked` | Tenant's unconditional stop, including while suspended/cancelled: any S session under the grant is revoked immediately (§3.3 layer 5); in-flight S reads fail on their next request. Audit both; platform notified |
| Cancel | POST `/platform/support-grants/{id}/cancel` `{version, reason?}` | P, `platform.support.end` | `requested → cancelled` | C-06. Platform withdraws its own unapproved request/acceptance. An approved/active grant is ended, not cancelled |
| Start | POST `/platform/support-grants/{id}/start` `{company_id, version}` | P, `platform.support.grant`, **the named operator only**, step-up MFA if stale | `approved → active` (once) | Caller identity must equal `operator_admin_id`, else 403; grant must be two-sided-approved and within `approval_expires_at`; tenant status must admit support (active/suspended/cancelled-within-window; provisioning/retention/deleted → 409 `conflict`). `company_id` is required, must be within grant scope, and binds the one company for this S session (§3.3 layer 3). Sets `started_at`/`expires_at`. Issues the S cookie; P session retained server-side but reaches no tenant data. Response carries grant, tenant, bound company, operator, permission set, and `expires_at`. A second start (concurrent, after end, or by another operator) → 409. Audit both stores; tenant-visible event |
| End | POST `/platform/support-grants/{id}/end` `{version?}` | P `platform.support.end`, or S own grant (§3.3) | `approved`/`active → ended` | Revokes the S session immediately and terminates the grant (no re-entry); ending returns the operator to no tenant context, never to a previous tenant session. Idempotent for the S caller whose session the end itself revokes: a repeat with the revoked session is 401, and the grant state is already `ended` — clients must not treat that 401 as failure of the end. Audit both |
| Expire / terminate | system job `support_grant.expire`; status/operator events | system | `requested`/`approved`/`active → expired`; `approved`/`active → terminated` | At request expiry, `approval_expires_at` (unstarted), or `expires_at`; termination on entry to retention/deleted, operator disablement, or scoped-company archive. Revokes any S session; audit both; both sides notified. Expiry/termination is also enforced per request (§3.3 layer 5), so a delayed job never extends access. Transition to suspended/cancelled does **not** by itself terminate a grant |

Read routes: tenant `GET /support-grants` + `GET /support-grants/{id}`
(`support.read`) show every grant concerning the tenant in every state — the
tenant-visible trace is complete, including rejected/expired grants, the
named operator, both consent records, and who started each session. Platform
`GET /platform/support-grants` + `GET /platform/support-grants/{id}`
(`platform.support.read` †, C-06/C-08) show grants across tenants by filter
(`status`, `tenant_id`) with the same fields and no tenant business data.
Neither read route returns session tokens, and S can call neither (§3.4).

Concurrency/idempotency: creation and platform accept are
idempotency-mandatory (§2.7); transitions are version-guarded, so a retried
approve with the same version after success → 409 `version_conflict` (the
state already moved), never a second approval. Approval is a single tenant
act plus the platform acceptance above — unlike deletion (§11) it is not
dual on either side — but requester/approver separation and named-operator
binding are absolute.

## 9. File and export download authorization: backend-mediated tokens

### 9.1 Principles

- Metadata and content are different permissions (`file.read`/`file.download`,
  `export.read`/`export.download`, §4). Holding metadata access never implies
  content access, for T or for S.
- **Download is backend-mediated only. There is no direct signed-URL or
  bearer-link download for tenant files or exports in Phase 1A.** No download
  URL or token is returned in list/detail responses, audit, mail, or logs;
  mail links only to login/authorization, after which a token may be issued.
- **Token issue:** `POST /files/{id}/download-token` or
  `POST /exports/{id}/download-token` (T session holding
  `file.download`/`export.download`) re-checks session type, membership and
  scope, permission, resource state, and tenant status, then issues a token:
  random value of at least 256 bits, shown once in the issue response, stored
  only as a hash, bound to actor, session record, tenant/company scope,
  resource type and id, and purpose, with a short expiry (proposed design
  value: 5 minutes) and single-redemption semantics. Issue and denial are
  audited. The token is a secret: it is sent only in the redemption request
  body, never in a URL, and never logged.
- **Export 24-hour window:** an export object is available for token *issue*
  during an announced window (proposed design value: 24 hours from ready),
  after which the object is deleted by job and issue returns 404. The 24-hour
  value governs issue eligibility only — it is **not** a link lifetime, not a
  bearer credential, and does not extend any token: a token issued inside the
  window still expires in minutes, is single-redemption, and redemption
  re-checks that the window/object still permits download.
- **Redemption checked on every request:** `POST /files/{id}/download` or
  `POST /exports/{id}/download` with `{download_token}`. Presenting the token
  does not by itself authorize anything. On each download request (including
  each range/resume request, which requires a freshly issued token if the
  prior one was consumed; range/resume support itself is OPEN, §14) the
  backend re-checks live state: token hash exists, unexpired, unrevoked,
  unconsumed, and bound to this actor/session/scope/resource/purpose; bound
  session still valid and of the bound type; membership still active and in
  scope; permission still held; tenant status still permits this download;
  resource still exists and is not archived/deleted/expired. Only then does
  the backend stream the object (proxying storage) with
  `Content-Disposition: attachment` and a safe content type, marking the
  token consumed atomically under lock so concurrent redemption yields
  exactly one success. Redemption and denial are audited; bytes already
  streamed in a response in progress cannot be recalled and no wording
  claims otherwise.
- Revoking a token, revoking/disabling the bound session or membership,
  removing the permission, or moving the tenant to a status that forbids the
  download takes effect on the **next download request**, because every
  request re-checks live state. If a future decision ever introduces direct
  object-storage signed URLs, revocation/suspension effect must not be
  claimed beyond expiry unless provider revocation is implemented and proven
  by test, and the exposure window must be recorded as residual risk
  (specification §8.2). Phase 1A does not take that exposure.
- Every successful download and every denied issue/redemption attempt by an
  authenticated caller is audited (actor, resource, scope, result). Denied
  attempts by unauthenticated callers are rate-limited and aggregated, not
  individually audited with invented identity.

### 9.2 Decision table

Applies to token issue and redemption for files and exports identically
except where a row names one. "Deny" responses follow §2.4 ordering; the
table gives the resulting code.

| Situation at issue/redemption time | Result |
|---|---|
| T session, in scope, holds `file.download`/`export.download`, resource ready/committed, tenant active, valid unconsumed bound token (redemption) | Issue: 200 token shown once. Redemption: 200 content, `Content-Disposition: attachment`, safe content type, `Cache-Control: no-store` |
| No/expired/revoked session; token without its bound session; token bound to another actor/session/scope/resource/purpose | 401 `unauthenticated` (foreign-resource binding may instead be 404 where §2.4 requires no disclosure) |
| P or E session | 403 `session_type_mismatch` — platform/enrolment sessions reach no tenant content; there is no platform download of tenant files/exports in Phase 1A |
| S session, any grant, any permission set | 403 `support_read_only` for both issue and redemption (§3.3/§3.4). Export/file **metadata** may be conditionally visible (§3.4); content never in Phase 1A |
| T0 session (no context) | 404 `resource_not_found` |
| Membership disabled, or scope narrowed to exclude the resource's company, since upload/request/issue | 404 (session for that context already revoked on disable/narrow, §7; a still-valid session for another context sees a foreign resource); outstanding tokens for that membership/scope invalidated |
| Permission removed (`file.download`/`export.download` revoked via role edit) since upload/request/issue | 403 `permission_denied`, effective next request; outstanding tokens invalidated |
| Resource of another tenant/company, or tenant-scope file requested from a context without tenant-scope access | 404, indistinguishable from nonexistent |
| File archived/deleted (`DELETE /files/{id}`), export deleted after retention | 404; outstanding tokens invalidated at archive/delete time, not at object-removal time |
| Export still `requested`/`generating`, or `failed` | Issue/redemption 409 `conflict` with current state in `details` for a caller holding `export.read`; 404 for a caller without it (state is metadata). A failed export never yields a partial file |
| Export ready but proposed 24 h token-issue window elapsed | Issue 404; redemption of a previously issued token also 404 once the window/object no longer permits download. The export record remains visible via `export.read` with expired state; a new export may be requested (new idempotency key) |
| Download token expired (proposed 5 min), already redeemed, revoked, or resource state changed since issue | 404 (401 where the bound session itself is gone); a fresh token may be issued only under live authorization and, for exports, inside the issue window |
| Tenant **suspended**: tenant admin with the download permission | Export create + token issue/redemption **allowed** (control-plane exit path, specification §4.7); file download allowed as admin read. Non-admin member: no context session (§6), download 404. File upload denied 409 `tenant_suspended`; support consent/start also remain control-plane (§8) |
| Tenant **cancelled**, inside announced export window | As suspended: admin read/export/download and support consent/start allowed; business writes denied 409 `tenant_suspended`. Window duration OPEN (D10) |
| Tenant cancelled, window elapsed; tenant in **retention** | Tenant download denied: 409 `tenant_suspended` for a still-authenticated admin, else 404/401 as sessions are revoked; outstanding tokens invalidated. Export in retention is by documented platform request only (specification §4.7) — that procedure is operational and OPEN; it creates no tenant download route and no support session |
| Tenant **deleted** (future phase only; no Phase 1A execution, §11) | 404; sessions and tokens revoked. In Phase 1A a tenant cannot reach `deleted` by any route/job/procedure in this contract |
| Password reset / MFA reset / logout since token issue | Bound session revoked → redemption 401; a fresh login must request token issue again |
| Support grant ended/expired/revoked/terminated | S session revoked → 401; and S could never issue/redeem a token while live |

### 9.3 Suspension summary (files, exports, support, and reads generally)

Suspension and cancellation stop business writes, not exit or help: a tenant
admin keeps read plus export create/download-token issue/redemption so data
can always leave, and support request/accept/approve/reject/revoke/start/
continue/end remain control-plane acts (§8) so help can be consented to,
given, and withdrawn during an incident (specification §4.7–§4.8). What
suspension revokes immediately is non-admin context sessions and every
business write path, including upload, invite, and settings. Retention ends
tenant access and support entirely; deletion execution is not a Phase 1A
path at all (§11). Exact status-transition session effects are tested per
route in §13.

## 10. Platform routes (P only, no tenant context)

Session admission per §5.3. Platform authentication is a separate surface
(specification §4.4): separate accounts (`platform_admins`), separate cookie
and path scope, shorter proposed lifetimes (§2.9), MFA mandatory before any
usable session once real data exists. A Platform Admin has no tenant
membership under the same identity record and no entry into tenant data
except an S session under an approved grant (§8).

### 10.1 Platform Admin MFA: bootstrap, enrolment (E), confirmation, recovery

Lifecycle: `invited → (accept: password set) → E session → (enroll +
confirm) → active with MFA → fresh password+MFA login → P`. Login mirrors
it: password alone never yields a full P session — it yields an MFA
challenge (factor active) or an E session (no active factor). E is a
distinct enrolment-only session (§3.1): own record/cookie, no context, no
permissions, only enrol/confirm/logout/minimal enrolment status.
**Confirmation revokes E and issues no session**; P is obtained only by a
fresh login with password + MFA challenge. There is no state in which a
Platform Admin holds a full P session without an active factor, no
E→P rotation/upgrade, and no disable route (§5.3).

**Bootstrap (first admin, C-03).** v2.5 required "a one-time bootstrap
procedure documented before production" without a shape. This contract
defines the HTTP shape **conditionally**: whether bootstrap is this route or
a CLI/operator-only procedure with no HTTP surface is an OPEN founder/ops
decision (§14), and exactly one of the two may exist in a deployment — if the
CLI procedure is chosen, this route must not be registered. Either way the
outcome is the same: password set + E session, never P.

| Route | Caller | Request | Success | Rules |
|---|---|---|---|---|
| POST `/platform/bootstrap/claim` | bootstrap token, **only while zero Platform Admins exist** | `{bootstrap_token, email, password}` | 201 first admin `mfa_enrolment_pending` + E cookie; forced enrolment before any platform route | Token generated out-of-band by the deployment procedure, single-use, hashed at rest, short expiry (duration OPEN), never in logs/mail. The zero-admin condition is checked atomically with creation: two racing claims yield one 201 and one 404. Once any admin exists the route returns uniform 404 (disabled, indistinguishable from unlisted) forever, including after that admin is disabled — bootstrap is not a recovery path. Strict rate limit; platform audit + alert to the founder channel. Password policy §2.6 |

**Invitation, enrolment, confirmation.**

| Route | Caller | Request | Success | Rules |
|---|---|---|---|---|
| POST `/platform/admins` | P, `platform.admin.manage` | `{email}` | 201 invited admin; invitation mail via outbox | Idempotency mandatory (C-12); duplicate email among platform admins → 409 `conflict`; no self-registration; audit. The invitee holds no permission and no session until accept + enrolment + fresh login complete |
| POST `/platform/invitations/accept` | invitation token | `{token, password}` | 200 E cookie | 401 invalid/expired/used token (proposed expiry 72 h, aligned with tenant invitations); 400 weak password; audit; other admins notified. Accepting sets the password and issues E only; it does not activate the account or issue P |
| POST `/platform/auth/login` | none | `{email, password}` | Factor active → 200 `{mfa_required:true, challenge_id}`, no session. No active factor → 200 E cookie + `{mfa_enrollment_required:true}` | Uniform 401 unknown email / wrong password / disabled admin (disabled is not disclosed); strict rate limit; platform audit success and aggregated failure |
| POST `/platform/auth/mfa/enroll` | **E only** + password re-confirmation | `{password}` | `{secret_provisioning_uri}` shown once; factor pending, no recovery codes yet | 403 wrong password; full P caller → 409 `conflict` (factor already active; regenerate codes or request reset instead — never a silent second factor); pending enrolment expires if unconfirmed (proposed 15 min, specification §4.4.4); re-enrol invalidates the previous pending secret; audit. Re-enrolment after reset/recovery also goes through E, never through P |
| POST `/platform/auth/mfa/confirm` | **E only** | `{code}` | 200 `{recovery_codes[]}` shown once; factor and recovery codes active; account `active`; **E revoked, no P/session issued — fresh password+MFA login required** | 401 wrong/expired code, attempts rate-limited; audit; other admins notified on first activation. Confirm never rotates/upgrades E into P |
| GET `/platform/auth/enrolment-status` | **E only** | — | `{mfa_state:"enrollment_required"\|"pending_confirmation"}` minimal state only | No permissions, no admin/tenant data; the one read E may make (§3.2) |
| GET `/platform/me` | full P only | — | `{admin, permissions[], mfa_state:"active"}` | Own record only; E denied (wrong-type session) |
| POST `/platform/auth/mfa/challenge` | platform challenge | `{challenge_id, code}` (TOTP) | 200 full P cookie | 401 wrong/expired code or challenge; challenge single-purpose, rate-limited; audit. This fresh-login challenge is the only route that issues P |
| POST `/platform/auth/logout` | P, or E (own session) | `{}` | 204; the presented P/E session revoked; P logout also revokes the operator's S sessions | Idempotent; CSRF required; grants themselves unaffected unless ended (§8) |

**Recovery.** Three distinct paths, none of which bypasses MFA silently and
none of which issues P directly except a fresh password+MFA login after
re-enrolment:

| Path | Route | Caller | Rules |
|---|---|---|---|
| Recovery code (device lost, codes kept) | POST `/platform/auth/mfa/recovery-challenge` `{challenge_id, recovery_code}` | platform challenge | Proposed model (founder approval OPEN, §14): code is single-use and hashed at rest; success consumes it, revokes the old factor and all remaining recovery codes, returns the account to `mfa_enrolment_pending`, issues **E** for forced re-enrolment, audits, and notifies all other admins. It never issues P. After confirm, fresh password+MFA login issues P. Wrong code → uniform 401, rate-limited with the challenge |
| Recovery-code regeneration (device kept) | POST `/platform/auth/mfa/recovery-codes/regenerate` `{password, code}` | full P | New codes shown once; all previous codes invalidated immediately; 403 wrong password/code; audit. Code count in implementation contract |
| MFA reset (device and codes lost) | POST `/platform/admins/{id}/mfa-reset` `{reason, version, password}` | P, `platform.admin.manage`, **a different admin** | **Self-reset is forbidden → 403**, by identity, even holding `platform.admin.manage`. Target's factor and recovery codes invalidated, all target P/E/S sessions revoked, active support grants held by the target terminated, target notified and forced through E at next login; resetting admin re-confirms own password; reason required; audit; all admins notified. A reset never issues the target a session or a factor |
| Sole admin, factor and codes lost | — no route — | — | Break-glass operator procedure, documented before production, dual-controlled, audited (specification §4.4). Deliberately no HTTP route: any route that recovers the sole admin without a second admin is a standing bypass. Procedure design/custodians are OPEN (§14) and blocking before production; its outcome is enrolment-pending + E on next login, never P |

**Password recovery** is separate from MFA recovery and never substitutes
for it: `POST /platform/auth/password-reset/request` `{email}` → 202 uniform;
`POST /platform/auth/password-reset/confirm` `{token, new_password}` → 204,
all P/E/S sessions of the account revoked, other admins notified on
completion, MFA still required at next login (challenge if a factor is
active, E if not). Strict rate limit; audit. A password reset does not
reset, disable, or enrol an MFA factor.

### 10.2 Platform admin management (C-03)

| Route | Permission | Request / success | Rules |
|---|---|---|---|
| GET `/platform/admins` | `platform.admin.manage` | List: id, email, status, MFA state, created_at; pagination | No secrets, no factor material, no session data |
| GET `/platform/admins/{id}` | `platform.admin.manage` | One admin, same fields + `version` | 404 unknown id |
| POST `/platform/admins/{id}/disable` | `platform.admin.manage` | `{reason, version}` → 200 disabled; all target P/E/S sessions revoked; target's active support grants terminated and S sessions revoked; target removed from any deletion quorum pending fresh approval | Cannot disable oneself → 403; cannot disable the last active admin → 409 `conflict`; audit; all admins notified. A disabled admin cannot log in (uniform 401), approve deletion, or be counted toward dual approval (§11) |
| POST `/platform/admins/{id}/enable` | `platform.admin.manage` | `{reason, version}` → 200; account returns to enrolment-pending unless an active factor survived disablement (specification §4.4.1); enabling issues no session and next login yields challenge or E accordingly | Audit; enabling issues no session |
| POST `/platform/admins/{id}/mfa-reset` | `platform.admin.manage` + password | §10.1 recovery table | Never self; §10.1 |

### 10.3 Tenants, entitlements, operations, audit

| Method / route | Permission | Request / success | Behaviour |
|---|---|---|---|
| POST `/platform/tenants/provision` | `platform.tenant.provision` | `{tenant_name, owner_email, company:{code,name,country_code,base_currency,timezone,fiscal_year_start_month}}` → 201 tenant `provisioning` + owner invitation | Idempotency mandatory; atomic (tenant + first company + HQ branch + template roles + owner invitation, or nothing); replay returns the same tenant, never a second; platform audit |
| GET `/platform/tenants`, GET `/platform/tenants/{id}` | `platform.tenant.read` | List/summary: status, counts, limits, deletion state (§11) — **no business data** | Pagination; filter `status` |
| POST `/platform/tenants/{id}/suspend` | `platform.tenant.suspend` | `{reason, version}` → 200 `suspended` | Tenant notified; non-admin context sessions revoked; business writes refuse per §9.3; support request/accept/approve/reject/revoke/start/continue/end remain control-plane (§8); audit. Wrong-state (e.g. already cancelled) → 409 `conflict` |
| POST `/platform/tenants/{id}/reactivate` | `platform.tenant.reactivate` | `{reason, version}` → 200 `active` | Only from `suspended`; audit; tenant notified. Reactivation does not restore revoked sessions and invalidates any deletion preparation (§11) |
| POST `/platform/tenants/{id}/cancel` | `platform.tenant.cancel` | `{reason, version}` → 200 `cancelled` with announced export window | Distinct permission from suspend; audit; tenant notified. Support/export control-plane acts remain available within the window (§8–§9). Cancellation is not deletion, executes nothing, and starts no deletion clock by itself — retention/deletion timing is OPEN (D10) |
| PUT `/platform/tenants/{id}/entitlements` | `platform.entitlement.update` | `{entitlements:{...}, limits:{users,companies,branches}, version}` → 200 effective + new `version` | C-10 version required; lowering a limit below usage never deletes or disables anything — it blocks new creation until usage falls; unknown entitlement key → 400; audit before/after |
| POST/GET support grants, accept/start/end/cancel | `platform.support.grant` / `platform.support.read` † / `platform.support.end` | §8 | §8 in full |
| GET `/platform/ops/health`, `/platform/ops/jobs`, `/platform/ops/backups` | `platform.ops.read` | Health, dead-letter jobs, backup catalogue — no customer content | Pagination for jobs/backups |
| POST `/platform/ops/jobs/{id}/retry` | `platform.ops.job_retry` | `{reason}` → 202 requeued | Audited manual retry; idempotent consumer still applies, so a retry never duplicates effect |
| POST `/platform/ops/backups/{id}/verify` | `platform.ops.backup_verify` | `{}` → 202 verification job | Result in backup catalogue; audit |
| GET `/platform/audit-logs` | `platform.audit.read` | Masked platform audit, pagination, filters `action, actor_id, tenant_id, from, to` | Reads concerning a tenant are tenant-visible where §8/§11 specify; the read itself is audited when filtered to a tenant |

## 11. Tenant deletion: prepare, approve, authorize, cancel — no execution in Phase 1A

Deletion is the only irreversible lifecycle in the package and the only one
where a contract must not be mistaken for authorization. **Phase 1A builds
preparation, independent approvals, expiring execution-authorization, and
cancellation only. There is no deletion-execute route, no
`platform.tenant.deletion_execute` permission, no execution job, and no
operator procedure in Phase 1A that executes final deletion of a real
tenant.** A request to any execute path is 404 like any unlisted route.
Final execution is a future phase behind legal approval (§11.4); building
prepare/approve/authorize/cancel does not authorize execution, and a Phase
1A authorization cannot be banked and honoured later.

### 11.1 States and separation of duties

Deletion record states in Phase 1A: `preparing → prepared →
awaiting_approvals → execution_authorized`, with
`preparing`/`prepared`/`awaiting_approvals`/`execution_authorized →
cancelled | expired | invalidated` (§11.3). There are no `executing`,
`failed`-execution, or `deleted` transitions reachable in Phase 1A; those
belong to the future execution contract (§11.4). The tenant itself is
`cancelled` (or `retention`) throughout preparation, approval, and
authorization. A minimal tombstone/certificate record is a future-execution
artefact (contents and retention OPEN, legal); Phase 1A creates no deletion
certificate because nothing is deleted.

Separation of duties, enforced by **admin identity**, not by session,
permission, or device:

- The **preparer** (prepare requester) cannot approve. Self-approval → 403
  `permission_denied`.
- Approval requires **two distinct** Platform Admins holding
  `platform.tenant.deletion_approve`, neither of them the preparer, each an
  `active` account presenting step-up MFA and a recorded reason, approving
  the exact preparation version and content hash (proposed quorum;
  founder/legal confirmation OPEN, §14).
- The same admin approving twice → 409 `conflict` (duplicate approval),
  including via a second session or after re-login; an idempotent replay of
  the *same* approval request with the same key returns the stored result
  and is not a second approval (§2.7). A uniqueness constraint on
  (deletion record, preparation version, approver) makes double-counting
  impossible.
- Approvals bind to the preparation version/content hash and final-export
  manifest hash. Material change (re-preparation, regenerated final export,
  changed scope, tenant status change/reactivation, legal hold) invalidates
  prior approvals and any authorization. Approvals expire (proposed design
  value: 7 days from `awaiting_approvals`; duration OPEN). A disabled
  approver's approval stops counting and suspends any authorization pending
  fresh approval (proposed; OPEN, §14).
- When quorum is met against a current, unexpired preparation, the system
  records an **execution authorization**: distinct record/state bound to
  tenant, deletion record, preparation version, content hash, the two
  approvers, issue time, and short expiry (proposed design value: 72 hours;
  OPEN). It is single-use in the future contract and **executes nothing in
  Phase 1A**: there is no route/job/procedure to present it to. Expired,
  cancelled, invalidated, or Phase 1A-era authorization must never be
  honoured as execution authority later; a future phase must revalidate or
  reissue authorization at its own legal gate.
- Consequence, stated plainly: preparation + dual approval needs at least
  **three** active Platform Admins (preparer + two approvers). The future
  executor must additionally be distinct from the preparer and both
  approvers under the proposed future contract (§11.4), i.e. four distinct
  admins at execution time, unless founders/legal amend that rule in
  writing (OPEN). If fewer exist, the step cannot proceed and there is no
  bypass route, no self-approval fallback, and no bootstrap recovery
  (§10.1). Staffing to this number is an operational precondition, OPEN.
- No tenant-side actor can prepare, approve, authorize, cancel, or execute
  deletion; tenant routes for it do not exist. Tenant acknowledgement, where
  the legal framework requires it, is recorded separately and never
  substitutes for a platform approval. The tenant's contracted rights here
  are notification and the final export window, plus whatever the OPEN legal
  framework grants.

### 11.2 Prepare, approve, execution-authorization

| Route | Permission | Request / success | Rules |
|---|---|---|---|
| POST `/platform/tenants/{id}/deletion-prepare` | `platform.tenant.deletion_prepare` | `{reason, version, legal_basis_reference?}` → 202 deletion record `preparing` + final-export/preparation job (`tenant.deletion_prepare`, preparation only — it never deletes tenant data) | Tenant must be `cancelled` (or `retention`) — preparing an active/suspended/provisioning tenant → 409 `conflict`. Step-up MFA; idempotency mandatory; dedicated permission, never suspend/cancel. `version` is the tenant's version at prepare; the deletion record gets its own `version` for all later transitions (C-10). Preparation produces a scope inventory (tables/rows and files/objects in scope, and what is **not** immediately erasable — notably backups and platform audit/certificate metadata), generates and verifies the final export (manifest, hashes, row counts — specification §8.2) or records a tenant waiver only where legally permitted (OPEN), records manifest + content hashes, notifies the tenant, and opens the announced final-export window (duration OPEN, D10). Re-preparing while a live preparation exists → 409 `conflict` (cancel first, §11.3); re-preparation creates a new version/hash and voids prior approvals. Audit platform + tenant-visible event |
| GET `/platform/tenants/{id}/deletion` | `platform.tenant.read` | Deletion record summary: state, preparer, approvals (admin ids, timestamps), final-export manifest hash and verification state, window end, authorization issue/expiry when present | C-07. Status only: no tenant content, no export download, no confirmation/execution value of any kind. 404 if no deletion record exists for the tenant |
| POST `/platform/tenants/{id}/deletion-approve` | `platform.tenant.deletion_approve` | `{reason, version}` → 200 approval recorded; second valid approval atomically records the expiring execution authorization and moves the record to `execution_authorized` | `version` is the deletion record's. Step-up MFA; idempotency mandatory. Preparer → 403; duplicate approver → 409; approving before preparation completes (final export unverified or preparation not `awaiting_approvals`) → 409 `conflict`. Whether the final-export window must also elapse before approval, or only before any future execution, is OPEN (§14; proposed: verified export gates approval, elapsed window gates future execution). Approvals/authorization bind and invalidate per §11.1. Each approval audited; tenant notified of state change, not of approver identities unless the legal framework requires it (OPEN) |

There is deliberately **no** `deletion-authorize` route either:
authorization is recorded atomically on quorum (§11.1), so no separate
actor can mint, extend, or revive it. Extending an expiring authorization is
impossible; starting again means re-presentation/re-preparation with fresh
approvals.

### 11.3 Cancel and invalidation (abort)

| Route | Permission | Request / success | Rules |
|---|---|---|---|
| POST `/platform/tenants/{id}/deletion-cancel` | `platform.tenant.deletion_cancel` † | `{reason, version}` → 200 deletion record `cancelled`; approvals and any execution authorization void | C-07/C-08. Step-up MFA; idempotency mandatory. Allowed from `preparing`, `prepared`, `awaiting_approvals`, and `execution_authorized`. Tenant remains/returns to `cancelled` (or `retention` if adopted — OPEN). The final export is retained or deleted per the OPEN retention policy; cancelling deletion never deletes tenant data by itself. A later deletion starts again at prepare, with fresh approvals — voided approvals/authorization never revive. Audit both stores; tenant notified |

Who may cancel beyond holding `platform.tenant.deletion_cancel` † —
whether the preparer may cancel their own preparation unilaterally (safe
direction — data is preserved — but able to frustrate an approved deletion)
or cancellation needs a non-preparer — is OPEN (§14) and is expressed
through permission assignment (§4), not invisible implementation behaviour.
Automatic invalidation (same effect as cancellation, actor `system`):
tenant leaves `cancelled`/`retention`, legal hold is asserted, final export
is superseded, preparation/approval/authorization expiry passes, or an
approver is disabled (§11.1). Cancellation/invalidation is idempotent:
repeating it against an already terminal version returns the recorded
terminal state without new side effects.

### 11.4 Future execution — explicitly not built in Phase 1A

For drift prevention only, and all OPEN until a later legal gate: a future
phase may design an execution contract in which an executor distinct from
the preparer and both approvers, with step-up MFA, re-checks fresh/reissued
authorization expiry and cancellation, content hash, tenant status, legal
hold, final-export window, and backup/certificate honesty at execution
start and before each batch; execution is idempotent and resumable in
batches; sessions/support/download tokens are revoked at start; a
`deletion_certificates` record states scope deleted, scope retained and why
(backups until retention expiry, certificate/audit metadata), timestamps,
and actors; tenant status moves to `deleted` only on verified completion;
partial deletion is never presented as `deleted`; and the certificate must
never claim erasure that backups contradict. **None of this is a Phase 1A
route, permission, job, UI action, or operator procedure, and no Phase 1A
approval or authorization enables it.** Enabling execution requires, at
minimum, the OPEN legal/retention framework (D10/D23/D24), a separately
approved execution design, and fresh authorization at that gate.

## 12. Route → permission → entity traceability

| Routes | Permission | Entity / table |
|---|---|---|
| auth login/logout/reset, invitations/accept | session only (justified §4) | `users`, `sessions`, `invitations`, `password_reset_tokens`, `login_attempts` |
| auth/mfa/challenge, me/mfa/* (incl. recovery-code regeneration) | session only + password where stated | `mfa_factors`, `sessions` |
| me, me/contexts, me/context | session + membership | `memberships`, scopes, `sessions` |
| tenant GET/PATCH | `tenant.read` / `tenant.update` | `tenants`, `tenant_settings` |
| companies CRUD + archive | `company.*` | `companies` |
| branches CRUD + archive | `branch.*` | `branches` |
| memberships invite/update/disable/enable | `membership.*` (+`role.assign`) | `memberships`, scopes, `membership_roles`, `invitations` |
| roles CRUD + archive; permissions list | `role.*` | `roles`, `role_permissions`, `permissions` |
| settings tenant/company | `settings.read/update` | `tenant_settings`, `company_settings` |
| files upload/list/meta/download-token/download/delete | `file.upload/read/download/delete` | `attachments`, `download_tokens` |
| exports create/list/get/download-token/download | `export.create/read/download` | `export_requests`, `download_tokens` |
| audit-logs (tenant) | `audit.read` | `tenant_audit_logs` |
| support-requests/grants approve/reject/revoke/read (tenant side of two-sided consent) | `support.request/read/approve/revoke` | `support_access_grants`, `support_access_events` |
| entitlements GET | `entitlement.read` | `tenant_entitlements`, `tenant_limits` |
| platform bootstrap claim, invitations/accept, auth login/logout/reset, mfa enroll/confirm (E only)/challenge/recovery-challenge/regenerate, enrolment-status (E), me (P) | session only (justified §4) | `platform_admins`, `sessions`, `mfa_factors`, `invitations`, `password_reset_tokens`, `login_attempts` |
| platform admins invite/list/get/disable/enable/mfa-reset | `platform.admin.manage` | `platform_admins`, `sessions`, `mfa_factors`, `invitations` |
| platform provision/list/get | `platform.tenant.provision/read` | `tenants`, `companies`, `memberships`, `invitations` |
| platform suspend/reactivate/cancel | `platform.tenant.suspend/reactivate/cancel` | `tenants`, `tenant_lifecycle_events` |
| platform entitlements PUT | `platform.entitlement.update` | `tenant_entitlements`, `tenant_limits` |
| platform support grant/list/get/accept/start/end/cancel (platform side of two-sided consent; named operator starts) | `platform.support.grant/read †/end` | `support_access_grants`, `support_access_events`, `sessions` |
| platform ops health/jobs/backups/retry/verify | `platform.ops.read/job_retry/backup_verify` | `platform_jobs`, `backup_catalog` |
| platform audit-logs | `platform.audit.read` | `platform_audit_logs` |
| deletion prepare/status/approve (authorization on quorum)/cancel — **no execute route** | `platform.tenant.deletion_prepare/read/approve/cancel †` | `data_deletion_jobs`, `deletion_approvals`, `export_requests` (final export); `deletion_certificates` is future-execution only, not created in Phase 1A |
| health live/ready | public / internal | — |

Every table named here is inside the specification §1.2 closed denominator
(including its three v2.5.2 tables: bootstrap tokens, deletion approvals,
download tokens); this revision introduces no further table. Bootstrap and
download tokens are stored hashed and bound as specified; there is no
signed-link artefact and no deletion confirmation/execution value in
Phase 1A. If implementation finds it needs a new table, that table joins the
register, classification, and isolation matrix before build (specification
§3.5) — it is not authorized by this draft.

## 13. Contract acceptance (negative tests)

Every route has negative tests; a route without them does not enter the
acceptance gate. The matrix (§5) is tested mechanically: for each route, each
denied session type is presented and must receive the §2.4 result with no
data, and each admitted type without the permission must receive 403.

General, per write route: no session 401; wrong session type 403
`session_type_mismatch`; challenge/token credential on a wrong route 401; no
permission 403; foreign tenant/company resource 404; missing/contradictory
context rejected; unknown field/parameter 400; missing mandatory
`Idempotency-Key` 400; duplicate/conflicting idempotency 409; stale `version`
409 `version_conflict`; suspended-tenant write 409 `tenant_suspended`; CSRF
failure 403; rate limit 429. Validation negatives: wrong types, null where
not nullable, server-owned fields, foreign ids in arrays (whole request 404,
nothing applied), oversize body/file.

Support specifically: tenant request without platform acceptance/named
operator cannot be approved or started; platform request without tenant
approval cannot be started; tenant requester self-approval 403; approver
sees named operator/scope/set/duration; wrong operator start 403; second
start and re-entry after end 409; request/accept/approve/reject/revoke/
start/continue/end succeed as control-plane acts while suspended and while
cancelled within window, and fail in provisioning/retention/deleted; entry
to retention terminates grant and S. S: every non-allow-listed GET denied;
every write denied `support_read_only` including with a grant erroneously
naming write codes (creation itself must have rejected them); allow-listed
GET without the grant permission 403; company-scoped grant reading a sibling
company 404; tenant-wide grant S session bound to one company reading
another 404; download-token issue/redemption always 403; grant
expiry/revocation/end/termination mid-session → next request 401; S calling
platform routes (except own end) denied; P/E calling tenant routes denied;
sensitive S reads present in tenant-visible audit.

Platform MFA specifically: password-only login never yields full P; E is a
distinct session denied on every route except enrol/confirm/logout/minimal
enrolment-status, and E cookie/record never authenticates P (and vice
versa); enrol with active factor/full P 409; confirm activates factor/codes,
revokes E, issues **no** session, and only a fresh password+MFA login yields
P; recovery code single-use (second use 401), success issues E for forced
re-enrolment (never P) and invalidates old factor/codes, regeneration/reset
invalidate codes; self MFA-reset 403; reset by second admin revokes target
P/E/S sessions, terminates target support grants, and forces E at next
login; bootstrap claim after any admin exists 404, racing claims yield
exactly one admin; disabled admin login uniform 401; no
`/platform/auth/mfa/disable` route exists (404).

Download specifically: every row of the §9.2 table executed as a test at
both issue and redemption — permission removed, membership disabled, scope
narrowed, file archived, export expired/failed/generating, token
expired/redeemed/revoked/unbound/concurrently redeemed, proposed 24 h issue
window elapsed (issue and redemption fail; window is not a bearer link),
suspended admin vs non-admin, cancelled inside/outside window, retention,
S, P, E, T0, cross-tenant/company, range/resume without a fresh token. No
list/detail/audit/mail/log artefact contains a download URL, signed link, or
token secret; no direct storage signed URL is issued; planted-secret tests
cover download audit rows.

Deletion specifically: prepare on provisioning/active/suspended tenant 409;
preparer self-approval 403; duplicate approval 409 (including via fresh
session) and idempotent replay counts once; approval before preparation
completes 409; approvals/authorization voided by cancel/re-prepare/
reactivation/regenerated final export/legal hold/expiry; disabled approver
does not count and suspends authorization; second approval records an
expiring authorization that executes nothing; cancel from every Phase 1A
state voids approvals/authorization and deletes no data; **no
deletion-execute route, permission, job, or UI/operator path exists (404 /
absent from catalogue and job list), and a Phase 1A authorization presented
later is not honoured**. Deletion tests run only against generated tenants,
never real data.

## 14. OPEN decisions (not decided by this draft)

Nothing below is decided here. Items D5/D6/D10 carry over from the v2.5 open
decisions register; the rest are opened or sharpened by the §1.2 corrections.
Each needs an explicit founder (and where marked, legal/ops) decision recorded
before the affected route is built or enabled.

| # | Decision | Affects |
|---|---|---|
| D5 (v2.5) | Tenant MFA obligation: optional in 1A vs mandatory before live pilot; tenant-admin MFA-disable policy; tenant recovery-code acceptance at challenge | §6; if mandatory, the distinct E-session pattern (§3.1) applies — never a restricted T/P sub-state |
| D6 (v2.5) | Simultaneous P + T sessions for one person: allowed with visual/audit separation vs mutually revoking | §3.1 |
| D10 (v2.5) | Retention/deletion legal framework and durations; cancelled export-window length; final-export window; export token-issue window value; file-object retention after archive; tombstone/certificate contents and retention; deletion propagation to backups and honest certificate wording; tenant notification/approver-disclosure duties | §7, §9, §11 — **final execution is future-phase only and stays blocked until legal approval; no execute route is built in Phase 1A** |
| O-01 | Approve corrections C-01…C-12 (§1.2) and the harmonized proposed model, including the two † permissions, or record rejection/amendment with consequence | Whole draft |
| O-02 | Approve/amend two-sided named-operator support model (§8); support default permission set; whether `membership.read` / `audit.read` / `export.read` are includable in a grant at all; S download proposed never grantable in 1A; maximum active duration and approval-to-start window values; unapproved-request expiry; single-admin-tenant approval exception (proposed: none built); emergency bypass (proposed: none in 1A) | §3.4, §8 |
| O-03 | Bootstrap mechanism: HTTP claim route (§10.1) vs CLI/operator-only with no HTTP surface; bootstrap token expiry and generation procedure; sole-admin break-glass recovery procedure (blocking before production) | §10.1 |
| O-04 | Approve/amend recovery-code model: success forces re-enrolment via E, never P (proposed, §10.1); recovery-code count; pending-enrolment and E lifetime values | §6, §10.1 |
| O-05 | Platform permission assignment mechanism: who grants/revokes `platform.*` permissions, review cadence — deletion separation (§11) depends on it | §4, §10, §11 |
| O-06 | Deletion approval/authorization expiry durations; disabled-approver rule (§11.1); who may cancel (preparer allowed?); which gate the final-export window applies to (approval vs future execution, proposed future execution); minimum active-admin staffing (3 for prepare/approve; proposed 4 distinct at future execution, executor ≠ preparer and both approvers) | §11 |
| O-07 | Approve/amend backend-mediated download-token model (§9): token lifetime (proposed 5 min, single-redemption), export issue-window value (proposed 24 h, not a bearer link), range/resume support. Direct signed/bearer links are not part of the Phase 1A proposal; introducing one requires amendment + residual-risk acceptance | §9 |
| O-08 | File upload idempotency: mandatory key or accepted duplication (§2.7); per-field length limits, remaining sort/filter allow-lists, settings keys (implementation-contract items, decidable during implementation per v2.5 register §2) | §2.3, §2.6, §2.7 |
| O-09 | Suspended/cancelled context selection for non-admin members (proposed 404, §6); member self-escalation guard beyond permission + audit (§7); `SameSite=Strict` vs `Lax` (§2.9) | §2.9, §6, §7 |
| O-10 | All other v2.5 register items (D1–D4, D7–D9, D11–D17) remain open exactly as recorded there; this draft neither decides nor narrows them | Package |

> **DRAFT NOT APPROVED** — end of Phase 1A API contracts v2.5.2. No code, no
> commit, and no implementation is authorized by this document.


## 15. v2.5.2 normative contract corrections (override earlier text)

> **DRAFT NOT APPROVED — NO CODE — NO IMPLEMENTATION — FOUNDER APPROVAL REQUIRED.**
> D1–D27 remain OPEN. Where §1–§14 conflict with §15, §15 governs the proposal.

### 15.1 Session selection, CSRF, step-up

When multiple session cookies are presented, the route's admitted session type
selects exactly one; presentation of a wrong-type cookie for a route that
admits another type is 403 `session_type_mismatch`, never fallback. Cookie
paths: T0/T `/api/v1`, P/E `/api/v1/platform`, S `/api/v1` with distinct name;
S end route admits S only (P cookie ignored/rejected there). CSRF token is
issued in the session-establishing response body and rotated on context
switch, step-up success and privilege change; every browser write requires
`X-CSRF-Token` matching the session-bound value plus Origin check.
`POST /platform/auth/step-up` (P) and `POST /auth/step-up` (T, where tenant
MFA exists) create a step_up challenge; completion stamps
session.mfa_verified_at. Sensitive actions declare required freshness
(proposed 15 minutes); stale → 403 `step_up_required` with no state change.
MFA reset requires step-up, not password alone.

### 15.2 Identity route corrections

Invitation accept with existing identity requires `{token, password}` or an
existing session for that identity; token-only accept for an existing identity
→ 401. Bootstrap has no HTTP route (removed from matrix; operator command
only). Tenant MFA routes: enrol/confirm under E-equivalent tenant enrolment
session when policy requires, recovery-code acceptance at challenge forcing
re-enrolment, and `POST /memberships/{id}/mfa-reset` (tenant-admin definition,
step-up where available, target notified, sessions revoked). Platform
re-enable returns account to mfa_enrolment_pending with factor/codes revoked.
Platform permission assignment routes: `GET/PUT /platform/admins/{id}/permissions`
(`platform.admin.manage`, step-up, reason, no self-grant; PUT body is the full
code set, version-checked, audited before/after).

### 15.3 Deterministic errors, pagination, scope filtering

Download foreign binding is always 404. Export download state errors require
`export.download`; `export.read` governs metadata only; a holder of download
without read may redeem a token issued to them but may not list exports.
Cursors are HMAC-signed, bound to session+route+filter hash, expiry proposed
1 hour; sort always appends id tie-breaker. List routes (`/companies`,
`/memberships`, `/branches`, files, exports) filter to membership scope;
tenant-scope artefact creation/read requires all-companies scope or tenant
admin (Spec §13.6), else 403 `permission_denied` without existence disclosure
of sibling data. Per-route status and audit-event columns are generated from
the route register; a route without status/audit classification fails CI.

### 15.4 Support/deletion/download amendments

Default S set excludes settings/file metadata (Spec §13.5). Grant request
expiry field and proposed 72h; re-accept cannot change operator; end requires
version; S logout ends grant. Deletion approve body:
`{version, preparation_version, content_hash, manifest_hash, reason}`;
re-presentation route `POST /platform/tenants/{id}/deletion-approvals/refresh`
for expired approval on unchanged hash. Cancel repeat with same idempotency
key returns recorded terminal state. Download retry after failed stream
requires newly issued token; no range/resume in 1A. Upload requires
Idempotency-Key and quota check; HTML/SVG rejected in 1A.

### 15.5 Export contents (closed)

| Scope | Included | Excluded always |
|---|---|---|
| Tenant | tenant profile/status history, companies, branches, memberships+scopes, roles+permissions, tenant/company settings, entitlements/limits, support grant metadata, tenant audit, attachments metadata+objects, export history | passwords, session/token/MFA secrets, recovery codes, login attempts, idempotency payloads, outbox payloads, platform audit, other tenants |
| Company | company, its branches/settings, memberships scoped to it, its attachments, company export history | sibling companies, tenant audit, tenant settings, support grants unless explicitly tenant-admin export |

Manifest lists every file with SHA-256 and row counts per table; manifest is
hash-chained to the export request id and scope; verification recomputes both.

### 15.6 Ops retry contract

`platform.ops.job_retry` requires `{reason, version}` and idempotency key,
re-checks job state/context/entitlement/status before requeue, and is denied
for `tenant.deletion_prepare` unless the deletion record is still in
preparing with unchanged version. Retry never creates a second export or
preparation; it resumes the same record.

### 15.7 Decision register mapping

API O-01…O-10 are aliases of OD D18–D27 respectively and carry no separate
status; OD is the single register. Gate placement follows OD B-code/B-pilot/
B-delete/B-sale everywhere.
