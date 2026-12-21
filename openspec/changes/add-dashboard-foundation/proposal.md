## Why

Administrative and operational contributors need a secure Phoenix/LiveView shell that uses the same delegated identity and policy model as the orchestrator API. This change establishes authentication, tenant-aware navigation, and shared web-security behavior without adding feature screens.

## What Changes

- Add Phoenix/LiveView server-rendered application shell and tenant-aware navigation.
- Add local email/password account credentials using Argon2id and database-backed web sessions.
- Add login, logout, own-password change, secure cookies, CSRF protection, rate limits, and session revocation.
- Derive web principals from existing accounts/roles and enforce capabilities on every mount and mutation.
- Define shared form, error, audit, pagination, and accessibility conventions for later dashboard changes.

## Capabilities

### New Capabilities

- `dashboard-web-security`: Local account authentication, secure server-side web sessions, and common browser protections.
- `dashboard-shell`: Tenant-aware LiveView shell, shared authorization, navigation, and UI conventions.

### Modified Capabilities

None. Feature-specific administration and operations screens remain separate changes.

## Impact

Adds LiveView assets, credential/session schemas, web authentication plugs, layouts, navigation, common components, migrations, and browser/security tests. Depends on `add-execution-api` for Phoenix infrastructure and `add-tenant-identity-access` for identity/policy. No self-registration, password-reset flow, visual ontology IDE, or visual DSL builder is added.
