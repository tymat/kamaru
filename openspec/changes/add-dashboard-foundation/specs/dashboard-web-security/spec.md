## ADDED Requirements

### Requirement: Local Argon2id account credentials
Kamaru SHALL authenticate dashboard accounts using bounded tenant slug/email/password inputs and versioned Argon2id password hashes, with no self-registration or unauthenticated password reset.

#### Scenario: Valid account logs in
- **WHEN** an enabled account supplies its correct tenant, normalized email, and password
- **THEN** Kamaru verifies the credential and creates a new delegated web session

#### Scenario: Credential is unknown or wrong
- **WHEN** tenant, account, password, or enabled status is invalid
- **THEN** the login returns one generic failure with comparable dummy-hash work for absent credentials and reveals no account existence

#### Scenario: Login is abused
- **WHEN** repeated failed attempts exceed IP or tenant/account rate limits
- **THEN** bounded backoff/rate limiting applies without permanent account lockout or secret-bearing logs

### Requirement: Revocable server-backed web sessions
Web sessions SHALL use random opaque browser tokens, versioned keyed HMAC-SHA-256 verifiers with rotating deployment-managed keys and constant-time comparison, tenant/account binding, idle/absolute expiry, and revocation, with secure cookie attributes.

#### Scenario: Login creates a session cookie
- **WHEN** authentication succeeds
- **THEN** Kamaru rotates the session, stores only its versioned HMAC verifier/key identifier, and sets host-only `HttpOnly`, `SameSite=Lax`, path-scoped cookie with `Secure` outside explicit local development

#### Scenario: Verification keys rotate
- **WHEN** a deployment rotates the active web-session HMAC key
- **THEN** previously issued sessions verify only through the documented bounded old-key window, revoked/unknown keys fail closed, and no plaintext token is stored

#### Scenario: Session expires or is revoked
- **WHEN** an expired, revoked, disabled-account, or malformed session cookie is presented
- **THEN** access is denied, the cookie is cleared, and no protected LiveView mounts

#### Scenario: User logs out
- **WHEN** an authenticated user submits a valid CSRF-protected logout
- **THEN** the server revokes the session record and clears the browser cookie

### Requirement: Mandatory initial password change
Administrator-issued temporary passwords SHALL be random, shown only once, and marked `must_change_password`; the account owner SHALL change password using the current credential before ordinary dashboard access.

#### Scenario: Temporary credential is used
- **WHEN** a new account logs in with its valid temporary password
- **THEN** it can access only the own-password change flow until a new valid password is set

#### Scenario: Password changes successfully
- **WHEN** the owner supplies the current password and an accepted new password
- **THEN** Kamaru updates its Argon2id record, clears the mandatory-change flag, and revokes other web sessions for that account

### Requirement: Browser mutation protections
Dashboard browser and LiveView mutations SHALL require valid CSRF tokens and origin checks and SHALL validate all form inputs on the server.

#### Scenario: Cross-origin mutation is attempted
- **WHEN** a state-changing form or LiveView event lacks a valid CSRF/origin check
- **THEN** it is rejected before the domain service executes

### Requirement: Secure rendering and browser storage
Dashboard pages SHALL use secure headers, self-hosted reviewed assets, escaped untrusted content, and SHALL NOT store credentials, tokens, or sensitive results in browser storage or URLs.

#### Scenario: Artifact text contains markup or script
- **WHEN** untrusted RDF, source, artifact, provider, or audit text is displayed
- **THEN** the page escapes it and does not execute markup, script, DSL, or instructions

#### Scenario: Security headers are inspected
- **WHEN** a dashboard response is received in a production-like test
- **THEN** it includes the configured content-security policy, frame-ancestor denial, nosniff, referrer policy, and transport security appropriate to TLS deployment
