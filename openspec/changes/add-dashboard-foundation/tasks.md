## 1. Local credentials and sessions

- [ ] 1.1 Add versioned Argon2id account credential schemas, bounded password policy, temporary credential generation, and mandatory-change integration with initial/admin provisioning.
- [ ] 1.2 Implement generic rate-limited tenant/email/password login with dummy-hash behavior and no self-registration/reset flow.
- [ ] 1.3 Implement revocable web sessions with versioned keyed HMAC-SHA-256 verifiers, rotating deployment-managed keys, constant-time comparison, idle/absolute expiry, secure cookie rotation, logout, current account/assigned-role-version checks, and delegated web principals.
- [ ] 1.4 Implement own-password change requiring current credentials, clearing mandatory change, and revoking other web sessions.

## 2. Secure tenant-aware shell

- [ ] 2.1 Add Phoenix/LiveView shell, `/t/:tenant_slug` routes, tenant-bound authentication plugs/`on_mount` hooks, and capability-filtered navigation.
- [ ] 2.2 Enforce per-feature mount/event authorization and current account/role/session status with shared tenant-safe services.
- [ ] 2.3 Add CSRF/origin checks, secure headers/CSP, escaped untrusted rendering, self-hosted pinned assets, and browser-secret exclusion.
- [ ] 2.4 Build accessible shared layouts, keyset lists, filters, status/version badges, safe errors, confirmations, and duplicate-submit behavior.

## 3. Verification and handoff

- [ ] 3.1 Add containerized browser/security tests for login timing/errors, rate limits, fixation, cookies, HMAC key rotation/unknown-key rejection, CSRF, expiry/revocation, password change, disabled accounts/role versions, cross-tenant routes, forged events, and XSS.
- [ ] 3.2 Add keyboard/focus/label/contrast/accessibility smoke checks and verify all asset/test commands run in Docker.
- [ ] 3.3 Document route-registration, capability-declaration, form, pagination, error, and audit-link contracts for admin and operations contributors.
- [ ] 3.4 Run all checks in Docker, audit every scenario, and strictly validate this change without adding feature screens or visual builders.
