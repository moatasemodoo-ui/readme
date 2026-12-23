# Phase 1A Security and Operations v2.5.2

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


> **DRAFT NOT APPROVED** — companion to the Phase 1A engineering specification v2.5.2 (`PHASE_1A_ENGINEERING_SPECIFICATION_v2.5.2.md`), whose section numbers are used below. The API contracts companion is harmonized to specification §0.1 in this draft as a proposal; founder approval remains OPEN. Numeric values are proposed design values, not promises or SLAs. No absolute security claim is made; the RLS protection boundary and residual risks in specification §5.6 and §12 govern this document. OPEN founder decisions are listed in specification §11 and are not decided here.

## 1. Secrets, configuration, keys

- Phase 1A secret inventory: database credential per role, session signing/encryption key if needed, MFA-secret encryption key, file-storage credential, mail credential, backup encryption key, CI/deploy secrets. Bootstrap tokens, invitation/recovery tokens, download tokens, TOTP secrets, and recovery codes are secrets of the same class: hashed or encrypted at rest as specified, shown once where specified, and never present in Git, images, logs, audit, exports, notifications (except a single-use expiring token link where the specification allows one), or exercise reports.
- Secrets come from a secret manager or protected deployment variables per environment; non-secret configuration is separate and classified. Rotation without downtime where possible; immediate revocation on suspicion, with session/token revocation where the rotated secret protected them. Encryption-key owners, recovery path, approval, recording, and a loss test are required before production (OPEN blocking decision).
- TLS with modern configuration and HSTS in production; encryption at rest for database, storage, and backups with documented provider/platform keys. Additional field encryption only for MFA secrets and recoverable tokens; passwords are hashed, never encrypted. Loss of the MFA-secret key means every factor must be re-enrolled through specification §4.4 paths — it must never trigger an MFA bypass.

## 2. Browser, session, limits

- Session types per specification §4.3 (T0/T/P/S/E plus MFA challenge) are distinct records with distinct cookie names and path scopes; a cookie of one type never authenticates another surface, and an E session or MFA challenge reaches only its enrolment/challenge surface. Cookies: `HttpOnly; Secure; SameSite=Lax` (Strict if it does not break mail links), random value of at least 256 bits, hash only in the database. Lifetimes are the proposed design values in specification §4.3, including the short E-session lifetime. E is distinct from P (own record/cookie, no permissions/context); confirmation revokes E and issues no P — fresh password+MFA login is required, and E never rotates/upgrades into P.
- CSRF: SameSite plus a session-bound CSRF token on every browser write, with Origin/Referer verification — including support-session, enrolment, download-token-issue, and deletion-approval writes. CORS: known UI origin only, never `*` with credentials, allow-listed methods and headers.
- Headers: restrictive CSP, `X-Content-Type-Options: nosniff`, restrictive `Referrer-Policy`, framing denied. No free-form user HTML in Phase 1A. Download responses use `Content-Disposition: attachment` with a safe content type (specification §8.2).
- Proposed rate-limit design values: progressive login-failure delay and temporary lockout, stricter recovery/invitation/bootstrap-redemption/MFA-confirmation limits, general API limit per session + IP, stricter upload/export/download-token limits. Values are fixed by measurement and abuse testing before the pilot; 429 responses reveal nothing about account existence. Rate limiting never locks out the §4.4 recovery paths permanently: lockouts are temporary, alerted, and distinguishable in audit from credential failure.
- Proposed JSON request size 1 MB; proposed file upload 20 MB with a type allow-list matched to Phase 1A need, extension and magic-content checks, generated storage names, no execution. Virus scanning only if a provider is chosen by cost decision; without it, none is claimed.

## 3. Platform Admin bootstrap, enrolment, and recovery operations

Operational companion to specification §4.4. The mechanism is specified there; this section fixes the runbook properties that must exist before production. Custodian identities and authority remain OPEN (specification §11) — a runbook with unnamed custodians is not production-ready.

- **Bootstrap runbook:** bootstrap is disabled by default in production; enabling it is an explicit operator action recorded outside the application (who, when, for which named email, under whose authorization). It runs only while no Platform Admin has ever been activated, issues one hashed single-use short-expiry token bound to the named account/email, and the plaintext is delivered out of band, never by application email. After activation, the runbook verifies bootstrap refusal and records that verification. The full path is exercised in a disposable environment before production and after any identity change (specification §9 item 4).
- **Invited admins:** invitation, acceptance, expiry, and revocation notify other active admins; admin-management actions require step-up MFA. A periodic review (proposed: monthly once operating) lists Platform Admin accounts, their status, last login, and MFA state; dormant or unrecognised accounts are disabled by another admin, never by self-service.
- **MFA reset / lost factor:** with another active admin, reset follows specification §4.4.5 (second admin, step-up, reason, revocation of factor/recovery codes/sessions/support grants, notification, re-enrolment via E session). Recovery codes are single-use, force fresh factor enrolment, and notify other admins.
- **Sole-admin break-glass:** no in-application self-service. The documented operator procedure requires out-of-band identity verification and custodian authorization (OPEN decisions), is time-boxed, returns the account to enrolment-pending with all sessions revoked, and is recorded both in platform audit and in the external operator record. Break-glass is tabletop-exercised before production; an unexercised break-glass is treated as unavailable, and the resulting lockout risk is stated to the founders (specification §12).
- **Password recovery** for Platform Admins is a separate surface with stricter limits, uniform response, revocation of all the account's sessions, and notification to other admins; it never resets MFA.
- Alerts fire on: bootstrap enable/issue/redemption/refusal, admin invite/activation/disable, MFA enrolment confirmation failure bursts, MFA reset, recovery-code use, break-glass use, and platform password-recovery completion. Alerts carry no secret material.

## 4. Support-access operations

Operational companion to specification §4.8.

- Support access requires two-sided consent in order — platform acceptance naming the operator before tenant approval of that named operator, exact scope, read-only permission subset, reason/ticket, and capped duration — and only the named operator may start S, once, from a P session with step-up MFA when stale. Request/accept/approve/reject/revoke/start/continue/end are control-plane acts while suspended and while cancelled within its window; none is permitted in provisioning/retention/deleted. There is no standing support access, no re-entry after end, and no emergency bypass until founders decide one in writing (OPEN). S can neither mint nor redeem download tokens in Phase 1A. Expiry/revocation/termination is enforced per request, with the expiry job as housekeeping only.
- Backend read-only enforcement (allow-list, permission intersection, per-request revalidation, read-only database transaction, audit-before-read) is a release-gate property, tested including a deliberately misdeclared write route (specification §9 item 5). UI read-only presentation is not evidence.
- Lifecycle by tenant status follows specification §4.8.3 exactly: no grants in `provisioning`, full control-plane lifecycle in `active`/`suspended`/`cancelled` (within window), termination on entry to `retention`, none in `deleted`. Retention legal verification is not a support session.
- Operations review: support grants are listed and reviewed periodically (proposed: weekly once operating) for reason quality, duration, sensitive reads, and any download attempt (S download is denied in Phase 1A); anomalies alert founders. Tenant-visible trace is never edited; corrections are compensating audit events (specification §7.1).

## 5. Environments

| Environment | Data | Secrets | Access |
|---|---|---|---|
| Development | locally generated | local dummy | developer |
| Testing/CI | generated multi-tenant, ephemeral real database | restricted CI secrets | automated |
| Staging | production-like generated data, never a copy of customer data | separate | founders/reviewer |
| Production | real | secret manager, roles per specification §5.3 | audited deployment, emergency maintenance only |

No production data in development/testing, no production secret outside production, and no test-only authentication/MFA/bootstrap bypass flag in production configuration. Bootstrap/enrolment is exercised with generated data in disposable environments through the real path. One release is promoted across environments with expand/contract migrations and a documented rollback boundary.

## 6. Audit, monitoring, incidents

- Audit event: `id, occurred_at, scope_type, tenant_id, company_id?, actor_type, actor_id, membership_id?, action, resource_type, resource_id, result, request_id, ip_hash?, masked before/after, corrects_event_id?`. Actor types include tenant member, Platform Admin, support session, enrolment session, operator bootstrap, and system job. No password, token, secret, TOTP secret, recovery code, or file content ever enters audit.
- Append-only enforcement and compensating-event corrections per specification §7.1: insert-only grants plus update/delete-rejecting trigger for application and worker roles; corrections reference the original event with reason and actor; there is no audit edit/delete route or permission. An audited operation that cannot write its audit event fails closed, including support reads (audit append precedes data release). Append-only is not tamper-proof against a compromised application role or server; tamper-evident anchoring is OPEN and unclaimed until specified and tested.
- Mandatory audited operations are listed in specification §7.1, including bootstrap/admin/MFA lifecycle, support lifecycle and sensitive reads, download-token issue/redemption/denial, export, deletion preparation/approval/authorization/cancellation, status transitions, and backup/restore exercises.
- Minimum signals: API/worker/database health, error rate and latency, queue and dead jobs, aggregated isolation/permission denials, aggregated login/MFA failures, bootstrap/break-glass/support/deletion alerts (§3–§4, §8), failed/stale backups, disk/connections, out-of-pattern database context setting and anomalous bulk reads (specification §5.6 detection). Alerts go to a founder channel with no business content; log retention is set by an operations/legal decision (OPEN).
- Confirmed leakage incident: stop the exposed gate/scope, preserve evidence, root-cause, fix, re-run the isolation matrix, independent review, and assess legal/operational notification. Severity governance applies: Critical/High/Medium/Low are defined with gate effects; severity is proposed by the finder, confirmed by a reviewer other than the implementer, and residual risk is approved in writing by the founders; developers may not unilaterally downgrade findings affecting tenant isolation, financial integrity, or customer data; closure requires reproduction evidence on the fixed release candidate. Incident response includes revoking sessions, download tokens, support grants, and affected credentials, with the honest limit that already-delivered data cannot be recalled (specification §12).

## 7. Jobs, outbox, files and download, cache/search

- Outbox rows are written in the business transaction; a worker claims a job with locking/skip-locked, delivery is at-least-once, and consumers are idempotent by event key. Retries use exponential backoff with jitter, a proposed maximum of 5 attempts, then dead-letter with alert, status view, and audited manual retry (`platform.ops.job_retry`). Job timeout and heartbeat; a stuck job is recovered without double effect. Idempotency scope, payload hash, in-flight conflict, retention, and authorized-replay rules follow specification §5.5; concurrent sensitive transitions are version-checked to exactly one winner.
- Every tenant job carries explicit context and re-checks status/membership/entitlement before effect; `platform_jobs` alone have no tenant and carry no customer data. Mail carries no secret except a single-use expiring token link where specified, never a direct file/export download link, and no business content. Expiry/cleanup jobs (`session.cleanup`, `support_grant.expire`, `download_token.cleanup`, `export.expire`) are housekeeping: request-path checks enforce every expiry even if a job is delayed or dead-lettered, and dead-lettered cleanup alerts rather than silently accumulating live-looking state.
- Files: key `tenants/{tenant_id}/companies/{company_id|tenant}/files/{uuid}`, T* metadata, SHA-256 hash, temporary/committed/archived states. **Download is backend-mediated only** (specification §8.2): short-lived (proposed 5-minute) single-redemption download token bound to actor/session/scope/resource/purpose, live membership/permission/status re-check on every download request, backend streaming, audited issue/redemption/denial. The proposed 24-hour export value is only the token-issue window from ready, not a bearer/signed link and not a token lifetime. No direct object-storage signed URL is issued for tenant files or exports in Phase 1A; if a future decision introduces one, revocation/suspension effect must not be claimed beyond expiry unless provider revocation is proven by test, and the exposure window must be recorded as residual risk. Deletion archives first; the object is removed by a job after announced retention; orphaned uploads are cleaned.
- Cache/search: **absent in Phase 1A.** No business-value cache and no index. Any later introduction requires tenant+company+permission-aware keys, invalidation on membership/permission/suspension change, per-tenant indexing with server-side filtering, and matrix cells before build.

## 8. Tenant lifecycle, deletion preparation, backup/restore, export, failure behaviour

- Tenant status behaviour, control-plane exceptions while suspended/cancelled, and transition permissions/notification/audit follow specification §4.7. Entry into `retention`/`deleted` revokes tenant/support sessions and download tokens and terminates support grants; reactivation resurrects none of them.
- Deletion preparation/approvals/authorization/cancellation follow specification §4.9: preparation only from `cancelled`/`retention` under its dedicated permission; two independent approvals, no self-approval, no duplicate counting, hash-bound and expiring; execution authorization separate, expiring, single-use in the future contract, and executing nothing in Phase 1A; cancellation under the proposed dedicated `platform.tenant.deletion_cancel` permission, invalidation audited and idempotent. **No deletion-execute route, permission, job, UI action, or operator procedure exists in Phase 1A.** Operations must never present a Phase 1A authorization as authority to delete later; final deletion execution is a future phase awaiting its legal gate and fresh authorization, and backups retain data until backup-retention expiry, stated on any future deletion certificate.
- Platform backup: automated, encrypted, off-server; `backup_catalog` records hash, timestamp, schema/application version, and location; failure/staleness alerts. Restore exercise per specification §8.1 in an isolated environment, never overwriting production, verifying database, files, configuration, key recovery, version compatibility, integrity, isolation, audit, and jobs. Restored sessions/challenges/tokens are revoked, restored support grants require fresh activation checks, and restored deletion approvals/authorizations are revalidated before counting.
- Tenant export: context-bound job, declared consistent snapshot, manifest with hashes and row counts, no secrets, download only via §7 backend-mediated tokens issued within the announced (proposed 24-hour) issue window and redeemed under live re-check, failure announced with no partial download. Export is available to suspended/cancelled tenants per the status table.
- Tenant-specific PITR is not built and not promised. Unavailable key: fail closed and alert; never open isolation or bypass encryption/MFA. Corrupted backup: refuse restore, use an alternate backup. Database down: readiness fails, writes are refused, jobs retry safely. Missing context, wrong session type, or failed permission: audited refusal with no existence disclosure. Job retry never duplicates effect (idempotent consumers). Audit-write failure fails the audited operation closed.

## 9. Database roles, RLS, and injection defence (operations view)

- Roles and per-table/per-operation grant inventory follow specification §5.3, verified in CI against the live catalogue: no owner/BYPASSRLS/SUPERUSER/transitive membership for application/worker roles, no PUBLIC grants, audit insert-only, token hashes reachable only through owning paths, PG tables (including `deletion_approvals`) never tenant-readable, bootstrap tokens reachable only through the identity bootstrap path.
- Parameterised queries only; dynamic/string-built SQL forbidden in review and by automated check; sorting/filtering allow-lists; injection tests on every input surface. RLS is defence against application errors and context leakage under an intact application/credential assumption — not protection against SQL injection or a compromised role (specification §5.6). That residual risk requires written founder acceptance or funded stronger isolation (OPEN); operations wording to customers must never exceed the §5.6 formulation.
- Connection-pool context and read-only-transaction state are verified on checkout/return and tested across tenant A → tenant B → no context, rollback, timeout, and cancellation. Database network accepts connections only from the application tier; maintenance access is emergency-only, read-first, time-boxed, approved, and recorded.

## 10. Dependencies and supply chain

An initial dependency list with pinned versions, licences, purpose, and exit alternative is approved before code; vulnerability, secret, and licence scanning run in CI with a scheduled update cadence. No invented cryptography, no Odoo Enterprise code, no dependency with an unclear licence. Go/PostgreSQL versions, libraries, hosting, mail, and storage selections remain OPEN until approved (specification §11).

## 11. Residual risks and OPEN items (operations summary)

Residual risks are stated in full in specification §12 and apply here unchanged: injection/compromised-role exposure of all tenants; server/operator compromise bypassing bootstrap/break-glass/audit; audit forgery by insertion under a compromised role; already-delivered support reads/downloads/exports cannot be recalled; backups retain tenant data until retention expiry; sole-admin MFA lockout if break-glass authority is not established; two-sided support consent delaying urgent help; backend-proxied download cost; stale state after restore unless revocation/revalidation is exercised. OPEN founder decisions are listed in specification §11, including bootstrap/break-glass custodians, RLS residual-risk acceptance, retention/deletion legal framework and durations, key ownership/recovery, hosting/RPO/RTO, and approval/amendment of the harmonized proposed model. None is decided by this document, and no operation described here is authorized until the package is approved.

> **DRAFT NOT APPROVED**


## 12. v2.5.2 normative security/operations corrections

> **DRAFT NOT APPROVED — NO CODE — NO IMPLEMENTATION — FOUNDER APPROVAL REQUIRED.**

### 12.1 Audit event catalogue (closed classes)

Events: identity.login/logout/recovery/invitation/mfa_enrol/mfa_confirm/
mfa_reset/recovery_code_use/step_up; platform.bootstrap/admin_invite/
admin_activate/admin_disable/permission_assign; tenant.provision/status_change/
context_switch; rbac.role_change/assignment/scope_change; support.request/
accept/approve/reject/revoke/start/read/end/expire; file.upload/download_issue/
download_redeem/download_deny/delete; export.request/ready/failed/expire;
deletion.prepare/approve/refresh/authorize/cancel/invalidate; ops.backup/
restore/job_retry/dead_letter; security.denial_aggregate/isolation_denial.
Each event declares actor type, scope, masking class (none/identifier/hash/
never-store) in the register; unregistered event name fails CI. Tenant-visible
platform events (support lifecycle, status change, deletion notice) are
duplicated into tenant audit at write time. Tenant audit reads are themselves
audited in aggregate; denied-attempt audit is aggregated per actor+route+minute
with counts, preventing audit flooding while preserving detection.

### 12.2 Roles, capacity, monitoring ownership

DB roles per Spec §13.2 (`erp_tenant_app`, `erp_platform_app`, `erp_support_ro`,
`erp_worker`, `erp_identity_svc`, `erp_job_claimer`, migration owner separate).
Grant inventory is verified against the live catalogue in CI, including column
grants and SECURITY DEFINER inventory. Rate-limit counters are DB-backed and
shared across replicas; trusted proxies are explicit configuration, client IP
never taken from untrusted headers. Pool size, statement/idle-in-transaction
timeouts, export/download bandwidth caps and per-tenant job concurrency are
proposed values recorded for D9/D16 decision and load-tested against the
reference size before pilot. Every alert (backup stale, dead letter, isolation
denial spike, bootstrap/break-glass, support anomaly, deletion activity,
key unavailable) has a named owner and channel in the runbook before pilot;
unnamed owner blocks pilot gate.

### 12.3 Backup/restore/key operations

Backup creation is a scheduled platform job with catalogue verification;
WAL archiving is claimed only if the restore exercise proves the achieved
RPO. One immutable/offline copy before pilot. Restore actor is a named
operator under dual control, isolated environment only, with post-restore
invalidation checklist (sessions, challenges, tokens, grants, approvals)
executed and evidenced. MFA-secret and backup key rotation is dual-control,
re-encrypts under the new key, verifies, then retires the old key; loss test
proves fail-closed behaviour without MFA bypass.

### 12.4 Wording discipline

Customer-facing wording must not exceed Spec §5.6: RLS defends against
application errors and context leakage under intact code/credential; it does
not by itself prevent SQL injection or compromised-role cross-tenant access.
"Zero leakage", absolute revocation of delivered data, tenant PITR, and
Yemen/Saudi compliance claims are prohibited until separately proven/approved.
