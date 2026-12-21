## Why

Kamaru needs a stable orchestrator-facing boundary for explicit sessions, idempotent program submission, asynchronous execution, polling, and cancellation. This change turns the bounded DSL into a governed service without yet adding ontology operations or durable memory.

## What Changes

- Add versioned HTTP/JSON routes for sessions, executions, status polling, and cancellation.
- Pin each session to one tenant, account, and immutable ontology snapshot.
- Add durable idempotent submissions and persisted queued/running/terminal execution states.
- Add bounded per-tenant queues, concurrency, request rates, deadlines, and system-governed limits.
- Connect authentication, delegated authorization, DSL validation, audit events, worker recovery, and cancellation cleanup.

## Capabilities

### New Capabilities

- `orchestrator-http-api`: Versioned HTTP/JSON session and execution contracts with structured errors and non-disclosing authorization.
- `asynchronous-executions`: Durable idempotent execution lifecycle, tenant quotas, polling, cancellation, and recovery.

### Modified Capabilities

None. This change consumes the active DSL, identity, snapshot, persistence, and audit capabilities.

## Impact

Adds Phoenix HTTP dependencies, controllers, JSON schemas, execution/session tables, queue workers, limit configuration, and integration tests. Depends on `bootstrap-core-runtime`, `add-postgresql-foundation`, `add-tenant-identity-access`, `add-ontology-snapshots`, and `add-structured-audit`. Programs remain pure until later ontology and memory changes register operations.
