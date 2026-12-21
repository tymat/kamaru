## 1. Repository and migration foundation

- [ ] 1.1 Confirm `bootstrap-core-runtime` is complete and add pinned compatible Ecto SQL and PostgreSQL dependencies through the application container.
- [ ] 1.2 Add `Kamaru.Repo`, runtime and migration database configuration, supervision, health checks, and separate runtime/migration credentials.
- [ ] 1.3 Implement tenant records, opaque UUID helpers, `Kamaru.Context`, and tenant-aware domain-store conventions.
- [ ] 1.4 Add migration and schema-registry helpers that require ownership keys, foreign keys, indexes, RLS, and grants together.

## 2. Tenant isolation

- [ ] 2.1 Implement `Kamaru.Repo.with_tenant/2` with Elixir-validated UUIDs before `set_config`, parameterized transaction-local tenant settings, a regex-guarded/safe SQL parser returning NULL for malformed values, and rollback behavior.
- [ ] 2.2 Enable and force tenant RLS policies, same-tenant composite foreign keys, and runtime permissions without bypass privileges; separate narrowly granted non-RLS scheduler tables/roles while retaining validated non-null tenant references and normal tenant context for domain access.
- [ ] 2.3 Add explicit tenant propagation for internal work without a general unscoped or bypass API.
- [ ] 2.4 Test missing/NULL/empty/malformed/mixed-case tenant settings, cross-tenant reads/writes/references, connection-pool reuse, single-tenant behavior, scheduler/domain role separation, and runtime privilege boundaries.

## 3. Timeouts, cancellation, and vector support

- [ ] 3.1 Add configurable finite statement/lock timeouts and PostgreSQL query cancellation mapped to structured errors.
- [ ] 3.2 Add controlled pgvector migration verification and prove runtime roles cannot install extensions.
- [ ] 3.3 Add integration tests for rollback, timeout, cancellation, and vector availability against containerized PostgreSQL.

## 4. Handoff

- [ ] 4.1 Document tenant-aware store, migration, RLS, transaction, and cancellation contracts for dependent contributors.
- [ ] 4.2 Run formatting, warnings-as-errors compilation, unit and PostgreSQL integration checks through Docker and resolve failures.
- [ ] 4.3 Audit all capability scenarios against evidence and strictly validate this change without implementing dependent domains.
