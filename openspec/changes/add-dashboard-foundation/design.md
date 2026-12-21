## Context

Phoenix already supplies the versioned API endpoint. The dashboard needs browser authentication and shared UI security without weakening API policy or introducing a second identity system. Local email/password is the minimal self-hosted initial mechanism.

## Goals / Non-Goals

**Goals:**

- Add Argon2id account credentials and revocable server-backed web sessions.
- Establish a tenant-bound Phoenix/LiveView shell and secure forms.
- Reuse account roles, capabilities, and whole-ontology authorization.
- Define accessible UI, error, pagination, and audit conventions.

**Non-Goals:**

- Self-registration, SSO/OAuth, password-reset email, or autonomous orchestrator identities.
- Feature-specific administration or operations pages.
- A visual ontology editor, graph explorer, or DSL builder.
- Host Node installation or a client-side application trust boundary.

## Decisions

### 1. Add local credentials to existing accounts

Store password credentials separately from account profile data: tenant/account UUID, Argon2id hash/parameters/version, `must_change_password`, timestamps, and optional password-history metadata needed by policy. Passwords are bounded in bytes, checked against a documented breached/common-password policy, and never logged or returned. Hash verification uses Argon2id with benchmarked memory/time parameters and constant-time comparison behavior.

Initial tenant provisioning creates a password credential alongside the initial administrator. Administrators can create later account credentials with a one-time random temporary password and `must_change_password: true`. The dashboard provides an own-password change form requiring the current password; successful change invalidates other web sessions for that account and clears the flag. Password-reset email and self-registration are not included.

Login requires tenant slug, email, and password. Use one generic failure response for unknown tenant/account, wrong password, disabled account, or malformed input, with bounded normalized inputs and dummy hashing for absent credentials to reduce timing differences. Apply IP and tenant/account rate limits and exponential backoff without permanent account lockout.

### 2. Use opaque revocable server-side sessions

On successful login, rotate the session identifier and create a random high-entropy web-session secret. Store only its versioned keyed HMAC-SHA-256 verifier and key identifier using deployment-managed rotating keys outside the database compromise boundary, with public UUID reference, tenant/account, creation, absolute/idle expiration, revocation, and optional safe request metadata. Verify with constant-time comparison and support bounded old-key verification during rotation. Argon2id remains the password KDF; it is not used as an online verifier for high-entropy web-session secrets. The browser receives the opaque token in an `HttpOnly`, `SameSite=Lax` cookie with `Secure` enabled outside explicit local development. Cookie scope is host-only and path `/`; no tenant/account authority is taken from cookie fields outside the verified token reference.

Every request loads current account, tenant, explicitly assigned role-version eligibility, and web-session state. Disabled accounts, changed credential requirements, expired/revoked sessions, or disabled tenants deny access and remove the cookie. Logout revokes the server record and clears the browser cookie. Password change revokes other sessions. Web sessions construct a normal delegated principal with `web_session_id` instead of an API token UUID.

### 3. Establish tenant-bound routes and authorization hooks

Serve the shell at `/t/:tenant_slug` with feature routes below it. Authentication derives the tenant/account from the web session; the route slug must match that tenant. No universal tenant-switcher or cross-tenant impersonation exists. Links preserve tenant context without putting IDs in hidden fields as authority. Exact browser routes, capability mappings, LiveView event names/fields, and shared responses are fixed in `contracts/dashboard-routes-v1.md`.

Use an `on_mount` hook to authenticate, derive the current principal, attach tenant context, and refresh role/account status. Each feature LiveView declares required capabilities and resource ontology when relevant; mount and every mutating `handle_event` reauthorize. Navigation hides unavailable destinations as a usability measure but never substitutes for server checks. API bearer tokens and web sessions share the authorizer and audit actor envelope.

### 4. Apply browser and LiveView protections by default

Enable CSRF tokens and origin checks on all browser mutations and LiveView sockets. Validate all form fields at service boundaries, escape user/RDF/artifact text, and avoid raw HTML rendering. Set a restrictive content-security policy with self-hosted assets, frame ancestors denied, and no unreviewed third-party scripts. Add secure headers including nosniff, referrer policy, and transport security in TLS deployments.

Use server-rendered Phoenix components and minimal self-hosted assets; asset build tools run only inside Docker. Upload/download size and content-type controls belong to feature changes. Do not place tokens, provider credentials, DSL secrets, or sensitive result data in browser storage, URLs, or data attributes.

### 5. Define usable shared interaction conventions

The initial shell contains a page title, tenant/account indicator, capability-filtered navigation, main content, flash/status region, and login/logout. Use semantic landmarks, keyboard-operable controls, associated labels, visible focus, accessible error summaries, and sufficient contrast. LiveView updates preserve focus where practical and announce asynchronous status without excessive polling.

Shared components include bounded keyset lists, filter forms, immutable version badges, lifecycle/status badges, safe structured-error details, confirmation dialogs, and audit-reference links when authorized. Destructive or security-sensitive forms require explicit confirmation and expected versions where the underlying service provides them. Forms disable duplicate submission and rely on service idempotency/version checks rather than UI disabling alone.

### 6. Test the actual browser security boundary

Containerized tests cover successful/failed login, tenant ambiguity, generic timing/error behavior, fixation, cookie flags, web-session HMAC verification/key rotation, CSRF/origin failures, idle/absolute expiry, logout, password change, disabled accounts, assigned role-version eligibility changes, cross-tenant routes, mount/event authorization, escaped untrusted content, and keyboard/accessibility smoke checks. No feature dashboard is needed to test the shell's denied-route behavior.

## Risks / Trade-offs

- **Local credential management adds security responsibility** → Use reviewed Argon2id, generic failures, rate limits, revocation, and no reset/self-registration scope expansion.
- **LiveView hooks can be mistaken for complete authorization** → Recheck in each mutation service and event.
- **Tenant slugs in routes can leak identifiers** → They select navigation only after session binding; no unauthenticated tenant details are exposed.
- **Initial password provisioning needs careful handling** → One-time temporary secrets and mandatory own-password change avoid persistent shared passwords.

## Migration Plan

Add credential/web-session tables and web-shell routes after Phoenix and identity are available. Admin and operations changes register feature routes using the same hooks without altering authentication semantics.

## Open Questions

No behavioral questions remain. Argon2id parameters, session durations, rate limits, and accessible component details are measured and verified during implementation.
