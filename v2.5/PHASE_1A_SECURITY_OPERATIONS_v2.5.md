# Phase 1A Security and Operations v2.5 (Corrected)

> **DRAFT NOT APPROVED** — companion to the Phase 1A engineering specification v2.5. Numeric values are proposed design values, not promises. No absolute security claim is made; the RLS protection boundary and residual risk are stated in specification §5.6 and govern this document.

## 1. Secrets, configuration, keys

- Phase 1A secret inventory: database credential per role, session signing/encryption key if needed, MFA-secret encryption key, file-storage credential, mail credential, backup encryption key, CI/deploy secrets. No secret in Git, images, logs, audit, exports, or exercise reports.
- Secrets come from a secret manager or protected deployment variables per environment; non-secret configuration is separate and classified. Rotation without downtime where possible; immediate revocation on suspicion. Encryption-key owners, recovery path, approval, recording, and a loss test are required before production (blocking decision).
- TLS with modern configuration and HSTS in production; encryption at rest for database, storage, and backups with documented provider/platform keys. Additional field encryption only for MFA secrets and recoverable tokens; passwords are hashed, never encrypted.

## 2. Browser, session, limits

- Session cookies per specification §4.3–4.4: tenant, platform, and support sessions are distinct records with distinct cookie names and path scopes; a cookie of one type never authenticates another surface.
- CSRF: SameSite plus a session-bound CSRF token on every browser write, with Origin/Referer verification. CORS: known UI origin only, never `*` with credentials, allow-listed methods and headers.
- Headers: restrictive CSP, `X-Content-Type-Options: nosniff`, restrictive `Referrer-Policy`, framing denied. No free-form user HTML in Phase 1A.
- Proposed rate-limit design values: progressive login-failure delay and temporary lockout, stricter recovery/invitation limits, general API limit per session + IP, stricter upload/export limits. Values are fixed by measurement and abuse testing before the pilot; 429 responses reveal nothing about account existence.
- Proposed JSON request size 1 MB; proposed file upload 20 MB with a type allow-list matched to Phase 1A need, extension and magic-content checks, generated storage names, no execution, download as `Content-Disposition: attachment` with a safe type. Virus scanning only if a provider is chosen by cost decision; without it, none is claimed.

## 3. Environments

| Environment | Data | Secrets | Access |
|---|---|---|---|
| Development | locally generated | local dummy | developer |
| Testing/CI | generated multi-tenant, ephemeral real database | restricted CI secrets | automated |
| Staging | production-like generated data, never a copy of customer data | separate | founders/reviewer |
| Production | real | secret manager, roles per specification §5.3 | audited deployment, emergency maintenance only |

No production data in development/testing, no production secret outside production. One release is promoted across environments with expand/contract migrations and a documented rollback boundary.

## 4. Audit, monitoring, incidents

- Audit event: `id, occurred_at, scope_type, tenant_id, company_id?, actor_type, actor_id, membership_id?, action, resource_type, resource_id, result, request_id, ip_hash?, masked before/after, corrects_event_id?`. No password, token, secret, TOTP secret, or file content ever enters audit.
- Append-only enforcement and compensating-event corrections per specification §7.1: insert-only grants plus update/delete-rejecting trigger for application and worker roles; corrections reference the original event with reason and actor; there is no audit edit/delete route or permission. An audited operation that cannot write its audit event fails closed.
- Minimum signals: API/worker/database health, error rate and latency, queue and dead jobs, aggregated isolation/permission denials, aggregated login failures, failed/stale backups, disk/connections, support-grant start/end, out-of-pattern database context setting and anomalous bulk reads (specification §5.6 detection). Alerts go to a founder channel with no business content; log retention is set by an operations/legal decision.
- Confirmed leakage incident: stop the exposed gate/scope, preserve evidence, root-cause, fix, re-run the isolation matrix, independent review, and assess legal/operational notification. Severity governance applies: Critical/High/Medium/Low are defined with gate effects; severity is proposed by the finder, confirmed by a reviewer other than the implementer, and residual risk is approved in writing by the founders; developers may not unilaterally downgrade findings affecting tenant isolation, financial integrity, or customer data; closure requires reproduction evidence on the fixed release candidate.

## 5. Jobs, outbox, files, cache/search

- Outbox rows are written in the business transaction; a worker claims a job with locking/skip-locked, delivery is at-least-once, and consumers are idempotent by event key. Retries use exponential backoff with jitter, a proposed maximum of 5 attempts, then dead-letter with alert, status view, and audited manual retry (`platform.ops.job_retry`). Job timeout and heartbeat; a stuck job is recovered without double effect.
- Every tenant job carries explicit context and re-checks status/membership/entitlement before effect; `platform_jobs` alone have no tenant and carry no customer data. Mail carries no secret except a single-use expiring token link, and no business content.
- Files: key `tenants/{tenant_id}/companies/{company_id|tenant}/files/{uuid}`, T* metadata, SHA-256 hash, temporary/committed/archived states. Download through a service performing a live check, or a proposed 5-minute single-purpose signed link. Deletion archives first; the object is removed by a job after announced retention; orphaned uploads are cleaned.
- Cache/search: **absent in Phase 1A.** No business-value cache and no index. Any later introduction requires tenant+company+permission-aware keys, invalidation on membership/permission/suspension change, per-tenant indexing with server-side filtering, and matrix cells before build.

## 6. Backup, restore, export, failure behaviour

- Platform backup: automated, encrypted, off-server; `backup_catalog` records hash, timestamp, schema/application version, and location; failure/staleness alerts. Restore exercise per specification §8 in an isolated environment, never overwriting production, verifying database, files, configuration, key recovery, version compatibility, integrity, isolation, audit, and jobs. Restored sessions and old links are revoked.
- Tenant export: context-bound job, declared consistent snapshot, manifest with hashes and row counts, no secrets, expiring link, failure announced with no partial download. Export is available to suspended/cancelled tenants per the status table.
- Tenant-specific PITR is not built and not promised. Unavailable key: fail closed and alert; never open isolation or bypass encryption. Corrupted backup: refuse restore, use an alternate backup. Database down: readiness fails, writes are refused, jobs retry safely. Missing context or failed permission: audited refusal with no existence disclosure. Job retry never duplicates effect (idempotent consumers).

## 7. Dependencies and supply chain

An initial dependency list with pinned versions, licences, purpose, and exit alternative is approved before code; vulnerability, secret, and licence scanning run in CI with a scheduled update cadence. No invented cryptography, no Odoo Enterprise code, no dependency with an unclear licence. Parameterised queries only and a ban on dynamic SQL are enforced in review and by automated check (specification §5.6).

> **DRAFT NOT APPROVED**
