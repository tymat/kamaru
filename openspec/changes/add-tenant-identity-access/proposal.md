## Why

Every Kamaru operation needs a common delegated-authority and default-deny policy model. Defining accounts, custom roles, scoped tokens, and whole-ontology rules now gives runtime and dashboard contributors one enforceable security contract.

## What Changes

- Add tenant-scoped accounts and user-defined roles with usable baseline role templates.
- Add hashed, scoped, expiring, revocable API tokens and a token-authentication contract.
- Add delegated execution principals with no independent orchestrator identity or model override.
- Add versioned whole-ontology explicit allow and deny policies with deterministic precedence.
- Define administrative capabilities separately from query, traversal, reasoning, memory, and audit permissions.

## Capabilities

### New Capabilities

- `tenant-identity`: Tenant-scoped accounts, custom roles, and scoped API-token authentication.
- `delegated-authorization`: Delegated principals and deterministic whole-ontology capability authorization.

### Modified Capabilities

None. This change defines new shared security capabilities.

## Impact

Adds identity and policy schemas, token and role services, authorization decision APIs, migrations, and security tests. Depends on `add-postgresql-foundation`; dashboard and API changes consume rather than redefine these contracts.
