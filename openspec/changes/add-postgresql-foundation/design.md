## Context

The initial OTP application has no persistence. Later changes need a common transaction boundary, tenant key, migration style, and database-enforced isolation rather than separate persistence conventions. PostgreSQL runs only through the containerized development workflow.

## Goals / Non-Goals

**Goals:**

- Establish a supervised Ecto repository and reproducible migrations.
- Define tenant-owned data, tenant contexts, transaction behavior, and RLS enforcement.
- Provide safe cancellation and test helpers shared by later database-backed features.
- Confirm a pinned PostgreSQL image with a compatible pgvector extension.

**Non-Goals:**

- Account, role, token, ontology, audit, execution, memory, or embedding schemas.
- Public HTTP endpoints or dashboard behavior.
- Automatic cross-tenant administration or background jobs without explicit tenant context.
- Production deployment manifests and numeric capacity defaults.

## Decisions

### 1. Use one repository with explicit database contexts

Add `Kamaru.Repo` under application supervision and domain modules named `Kamaru.<Domain>.Store`. Use Ecto SQL and PostgreSQL, with compatible dependency versions locked in `mix.lock`. Do not scatter SQL through controllers or interpreters. Every public store function accepts a `%Kamaru.Context{tenant_id: tenant_id}` or derives one from a verified principal. Internal callers cannot select another tenant through ordinary arguments.

A context carries a validated tenant identifier and an optional request identifier. It is data, not authority: authorization belongs to the identity change. Store functions reject missing or malformed tenant identifiers before opening a transaction.

### 2. Establish tenant identity before account identity

Create a `tenants` table with an opaque UUID primary key, unique display slug, timestamps, and lifecycle status. Tenant creation is an explicitly privileged bootstrap operation. The initial tenant-provisioning contract allows deployment setup and later account provisioning without introducing self-service registration.

Every tenant-owned table includes non-null `tenant_id`, indexed and foreign-keyed to `tenants`, with `ON DELETE RESTRICT`. Composite foreign keys include `tenant_id` whenever referencing tenant-owned records, preventing cross-tenant relationships even if application checks fail. Identifiers are opaque UUIDs; external content digests supplement rather than replace database identities.

### 3. Apply RLS inside every tenant transaction

Use `Kamaru.Repo.with_tenant(context, fun)` to open a transaction and execute `SELECT set_config('kamaru.tenant_id', $1, true)` with a validated UUID parameter. RLS policies use a reviewed SQL helper that returns a tenant UUID only for a canonical valid UUID and NULL otherwise. A `CASE`/regular-expression guard or equivalent safe parser validates before casting; `NULLIF(current_setting(...), '')::uuid` alone is forbidden because malformed text would raise. NULL, empty, malformed, and mixed-case-invalid settings deny access rather than bypassing policies.

Enable and force row-level security on tenant-owned tables. Runtime database roles must not have `BYPASSRLS` or table ownership that bypasses RLS. Migrations use a separate privileged role, not the application runtime role. The generic context must not offer a flag to disable RLS. Later narrowly scoped bootstrap operations must use explicit reviewed code, not a general bypass API. Scheduler queue/lease/fencing tables live in a separate non-RLS schema accessible only to a narrowly granted scheduler role, never ordinary tenant runtime roles. Each scheduler row retains a validated non-null tenant reference, and references to tenant-owned records use composite tenant keys. A leased job opens the ordinary tenant context before any domain access.

The initial logical database-role/callable boundary is fixed even though physical role names are implementation details:

| Operation | Tenant-domain role | Narrow callable/role boundary |
| --- | --- | --- |
| Acceptance | Reads/writes RLS session/execution/idempotency records | Calls tenant-validated scheduler acceptance and audit append functions in the same transaction; no general scheduler/audit table grant |
| Cancellation | Reads the authorized execution through RLS and records domain state | Calls a tenant/execution-specific cancellation function; cannot update arbitrary queue/lease rows |
| Lease and crash recovery | No direct use by the scheduler | Scheduler-only lease/recovery functions validate tenant references and allocate fencing/attempt identities; domain reads reopen ordinary RLS context |
| Fenced terminal commit | Writes only authorized RLS domain artifacts/overlays | Calls a fence/state-checking terminal function and audit append in the same transaction; stale generation or lost eligibility rolls everything back |
| Audit chain/event append | No direct audit table access | Audit-writer-only append function validates context and updates the per-tenant chain head; it cannot read, update, or delete events |

Security-definer or equivalent privileged callables, if used, must have a fixed owner/search path, validated arguments, and only the enumerated operation grant. No callable accepts a caller-selected tenant, fence, role, or audit actor as authority. Acceptance, cancellation, recovery, and terminal commit tests execute as the actual non-superuser roles, not only as a migration owner.

### 4. Keep transactions and side effects explicit

A `with_tenant` callback is a single database transaction. It must not invoke network providers or external reasoners while holding a database connection. If the callback raises or returns the domain error convention, the transaction rolls back. Immutable-file writes and external calls need owning-feature orchestration and cleanup; this change supplies only database atomicity.

Queries use finite statement and lock timeouts supplied by system configuration. Contexts support a cancellation callback checked before queries; after starting a query, cancellation uses PostgreSQL's cancellation mechanism and returns a stable internal cancellation error. Connection-pool and statement-time numeric settings remain environment-specific until benchmarked.

### 5. Use forward-only, reviewed migrations

Migrations are ordinary versioned Ecto migrations with indexes, constraints, RLS enablement, policies, and grants reviewed together. Migration code must be compatible with the pinned database image and must not dynamically evaluate tenant data. Reversible `change` migrations are preferred; explicit `up`/`down` is used where necessary. Restoring deleted application data is not promised by a reversible schema migration.

Each domain owns its later migrations. A helper creates the standard tenant RLS policy and prevents silently omitting RLS from a tenant-owned table. Tests maintain a registry of tenant-owned tables and fail if any lacks forced RLS and the expected policy.

### 6. Verify vector support without semantic behavior

The bootstrap PostgreSQL image includes pgvector and migration test support proves `CREATE EXTENSION IF NOT EXISTS vector` for a controlled migration role. The application runtime role cannot install extensions. No embedding table or index is created until `add-semantic-memory` establishes index identity and isolation.

### 7. Make tests prove isolation, not only application filtering

Containerized integration tests use the SQL sandbox where appropriate and direct RLS verification with non-superuser runtime roles. Tests cover same-tenant reads and writes, cross-tenant primary-key guesses, cross-tenant foreign keys, missing context, transaction rollback, statement cancellation, and runtime denial of extension installation.

## Risks / Trade-offs

- **RLS can be bypassed accidentally by privileged roles** → Separate migration and runtime credentials and test actual runtime permissions.
- **Tenant settings can leak across pooled connections** → Set them transaction-locally and test sequential reuse of one connection with different tenants.
- **Composite keys increase schema verbosity** → Accept this to enforce tenant-safe relationships in the database.
- **A tenant transaction cannot atomically include files or providers** → Owning features must stage external side effects and commit only after success.
- **Strict timeouts require tuning** → Keep configurable ceilings and record benchmark evidence before choosing production defaults.

## Migration Plan

This is the first persistence migration. Later changes add their own forward migrations and tests; none edits an applied migration to introduce behavior silently.

## Open Questions

No architectural questions remain. Exact Ecto, PostgreSQL, and pgvector versions and resource settings are pinned or benchmarked during implementation.
