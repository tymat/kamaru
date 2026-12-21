## Context

The DSL executor currently has an internal bounded context but no network or durable lifecycle. The API must make asynchronous work explicit and reproducible while keeping orchestrators outside the trust boundary. Phoenix is introduced for HTTP only in this change; LiveView belongs to the dashboard foundation.

## Goals / Non-Goals

**Goals:**

- Specify concrete version `1` HTTP/JSON routes, payloads, errors, and execution states.
- Make session snapshot pinning and idempotent submission durable.
- Enforce per-tenant admission, queue, execution, and request limits.
- Coordinate worker recovery, cancellation, and audit evidence.

**Non-Goals:**

- Streaming responses/events, webhooks, WebSockets, or synchronous long-running reasoning.
- Ontology operation implementations, durable artifacts, or semantic memory.
- Public snapshot/identity administration endpoints.
- Production numeric defaults without benchmarks.

## Decisions

### 1. Establish the version `1` JSON envelope

Mount endpoints beneath `/api/v1`. Require bearer API-token authentication and `application/json` request bodies with declared UTF-8 encoding. Response identifiers and timestamps are JSON strings; timestamps use UTC RFC 3339 with fractional seconds when needed. Additional response fields may be added compatibly, but clients can rely on the normative `contracts/openapi-v1.json` OpenAPI 3.1 schema and its executable JSON fixtures.

Errors have one shape:

```json
{
  "error": {
    "code": "dsl_validation_error",
    "message": "The program is invalid.",
    "details": {"phase": "validation", "location": {"line": 2, "column": 5}},
    "request_id": "req_...",
    "audit_id": "018f..."
  }
}
```

`audit_id` is present when a tenant-scoped audit event was recorded. Public messages never contain stacktraces, secrets, host paths, or arbitrary Elixir terms. Use 400 for malformed JSON/envelopes, 401 for invalid credentials, 403 for authenticated denial, 404 for unavailable tenant resources, 409 for idempotency/state conflicts, 413 for request-body limits, 415 for unsupported media, 422 for semantic/DSL validation failures, 429 for admission/rate quotas, and 500 for safe internal failure. Cross-tenant or nonexistent resource lookup uses 404 after authentication.

### 2. Create and resume explicit snapshot-pinned sessions

`POST /api/v1/sessions` requires `executions.create` for the selected ontology and accepts:

```json
{"ontology_id": "uuid", "snapshot_id": "optional uuid"}
```

Omitting `snapshot_id` resolves the ontology default once. Supplying it selects that exact ready snapshot. Success is 201 with `id`, `tenant_id`, `ontology_id`, `snapshot_id`, `account_id`, `created_at`, and `last_activity_at`; no policy secret or internal queue data is returned. The session stores the account and immutable snapshot. `tenant_id` is informational and derived by the server, never accepted from the caller.

`GET /api/v1/sessions/:id` requires `executions.read` and matching ontology policy. It returns session metadata, execution IDs in bounded keyset pages, and exact snapshot identity. Resuming means submitting another execution to the same session; it never changes the snapshot. Sessions and executions are immutably owned by the delegated account, and token/account/role scope is rechecked at each new HTTP entry point. Submission is owning-account-only. Cross-account read, cancellation, close/delete, artifact, and evidence operations additionally require `accounts.manage` under the identity contract, without replacing domain capabilities or source policies. Close requires `executions.cancel`; delete additionally requires `memory.delete`.

### 3. Make submission atomic and idempotent

`POST /api/v1/executions` requires a nonempty `Idempotency-Key` header of bounded ASCII length and a body containing `session_id`, `source`, and optional `requested_limits`. The optional object may contain lower positive values for `wall_time_ms`, `max_source_bytes`, `max_nesting_depth`, `max_steps`, `max_iterations`, `max_result_rows`, and `max_response_bytes`; unknown keys are rejected.

The server derives the session's tenant/account/snapshot and authenticates `executions.create` and required statically discovered operation capabilities before queueing. It parses and statically validates source before accepting work. Syntactically or semantically invalid programs return 422 with a structured DSL error and an audit reference; they are not queued executions.

The idempotency scope is `(tenant_id, account_id, session_id, key)`; token identity is audit metadata, not part of the key scope. Its version `1` fingerprint includes exact source bytes and canonical requested limits; session/snapshot identity is already immutable in the key's session scope. In one transaction, insert the key, execution, queue item, and `execution.accepted` audit record through the narrow persistence-role boundary. An identical retry returns the original execution ID and state, normally 202, without adding work. Within that same scope, only changed source or canonical requested limits produce 409 `idempotency_conflict`; equal keys in another session are independent. Concurrent identical submissions resolve to one execution.

Successful acceptance is 202:

```json
{
  "id": "uuid",
  "session_id": "uuid",
  "snapshot_id": "uuid",
  "status": "queued",
  "submitted_at": "2026-01-01T00:00:00Z",
  "audit_id": "uuid"
}
```

### 4. Use durable states and fenced workers

Persist exactly `queued`, `running`, `succeeded`, `failed`, `cancelled`, and `timed_out`. The normal path is `queued -> running -> terminal`; cancellation may move `queued` directly to `cancelled`. Crash recovery has one explicit additional persisted transition: an expired interrupted `running` attempt atomically becomes `queued` with a new fencing generation and unique attempt/staging identity, then follows ordinary `queued -> running`. No direct `running -> running` reset or terminal-state rewrite exists. An already terminal execution does not change. `timed_out` is distinct from `failed` and `cancelled`.

Workers lease queued jobs with an owner and finite heartbeat/lease and use a fencing generation for state transitions and later artifact commits. Only one active worker generation may commit. A crashed worker's job becomes eligible for retry according to system policy; retry retains execution ID and idempotency identity and receives a unique random attempt/staging identity under a new fencing generation. Deterministic `(execution_id, attempt_id, side_effect_ordinal)` records support bookkeeping only; content digests are integrity checks, not operation identities. Side effects introduced later must be idempotent or fenced. A terminal state is immutable.

Mutation acceptance/cancellation responses use `ExecutionState`, which contains only identity, state, timestamps, and the audit reference—not result, artifact, terminal error, or resource detail. `GET /api/v1/executions/:id` separately requires `executions.read`, ownership or cross-account `accounts.manage`, and matching ontology policy before returning `ExecutionDetail`. Nonterminal detail includes status, session/snapshot IDs, timestamps, and safe available metadata. A succeeded GET requires `result`, `artifacts`, `ended_at`, and resource metadata; a failed/cancelled/timed-out GET requires safe `error`, `ended_at`, and resource metadata. The pure-runtime result is a DSL JSON value; later changes register versioned artifact references. Poll responses never contain execution-local bindings.

### 5. Implement cooperative cancellation across boundaries

`POST /api/v1/executions/:id/cancel` requires `executions.cancel`, matching ontology policy, and owning-account scope or additional cross-account `accounts.manage`. A queued job is marked cancelled without evaluation. A running job records a cancellation request, signals the DSL context, cancels PostgreSQL work, and later aborts provider calls or KM processes through their registered cleanup callbacks. The endpoint returns 202 `ExecutionState` without terminal result/error detail; terminal cancellation and its detail are confirmed by authorized polling. Repeated cancellation is harmless and returns the current state.

A cancellation request is not license to report cancellation before execution stops. A terminal event records actual end time, consumed resources, and any cleanup failure. Partial results or memory mutations do not commit. A terminal `succeeded` execution cannot subsequently become cancelled; a racing worker/cancel transaction resolves one terminal state under the fencing rules.

### 6. Govern queues, limits, and deadlines centrally

System policy defines maximum source bytes, nesting, steps, iterations, wall time, result rows, response bytes, queued/running executions per tenant, and API request/token rates. Callers may only lower supported per-execution values. Unknown limits, zero/negative values, values above ceilings, and attempts to grant additional capabilities are rejected before queueing.

Use atomic tenant-scoped admission counters/leases for queued and running jobs. A full queue or exceeded request rate returns 429 with `Retry-After` when a retry interval is known. Queue scheduling uses bounded per-tenant concurrency and deterministic deficit round-robin over tenants ordered by UUID, with per-tenant FIFO by `(accepted_at, execution_id)`. Each tenant has a bounded deficit counter, one job costs one unit, an empty tenant is skipped without accumulating unbounded credit, and the scan resumes after the last selected tenant UUID. Ties and recovery reconstruct state from persisted scheduling fields; no random or arrival-order-dependent tie-break is permitted. Limits and numeric defaults are configuration validated at startup, with benchmark records required before production values are published.

Each execution stores its effective wall-time limit and an optional queue-expiration deadline measured from acceptance. The run wall-time deadline starts at actual run start, not submission. The coordinator enforces run deadlines and external-operation deadlines; optional queue expiry is measured separately from acceptance and reported distinctly in details. Long-running reasoning remains asynchronous and uses the same terminal status contract.

### 7. Audit the full lifecycle

Record accepted, started, succeeded/failed/cancelled/timed-out events, authorization denials, requested/effective limits, source and snapshot identities, reasoner/provider calls when later present, artifact references, and resource usage. Initial execution acceptance commits atomically with its audit event. Terminal response metadata includes the execution's audit reference. Streaming events are not introduced.

## Risks / Trade-offs

- **Durable workers can execute side effects twice after a crash** → Use fencing generations and idempotent commit contracts for every later side effect.
- **Idempotency records consume storage** → Define bounded retention at least through execution terminal retention and reject key reuse while retained.
- **Cancellation can race with success** → Serialize terminal transitions and report actual persisted state.
- **A single database queue has throughput limits** → Measure it; preserve the API if a future queue backend is introduced.
- **Queue fairness and global limits are configuration-sensitive** → Test overload and starvation scenarios before publishing defaults.

## Migration Plan

Add Phoenix endpoint configuration, sessions/executions/idempotency/queue schemas, and version `1` OpenAPI fixtures. Later operation changes extend static capability discovery and worker cleanup without changing the lifecycle.

### 8. Close and delete sessions explicitly

`POST /api/v1/sessions` is idempotent under `(tenant, account, ontology, Idempotency-Key)` with an exact snapshot/fingerprint. Close/delete uses the central ownership rules and `expected_lifecycle_version`. Close requires `executions.cancel`; delete additionally requires `memory.delete`; cross-account use additionally requires `accounts.manage`. Close cancels/prevents queued and running work and prohibits new executions; deletion also closes the session, tombstones it, and schedules bounded cascading cleanup of artifacts, overlays, vectors, staged files, and queued work without rewriting audit events.

The service records each successful lifecycle action and its previous version. An exact retry of that last action with the recorded previous version is a no-op returning current state. A close/delete naming the same already reached state at the current version is also a no-op. Closed-to-delete with the current version performs deletion and advances the version; deleted-to-close at the current version is a no-op and never resurrects the session. Every other stale expected version returns 409 without action. Optional administrator-configured TTL/idle expiry invokes the same lifecycle services; there is no surprise quota-driven eviction. Operational inspection can inspect tombstones without exposing deleted payloads.

## Open Questions

No behavioral questions remain. Exact Phoenix/Oban or equivalent queue dependencies, lease timings, retention, rate settings, and production limits require implementation and benchmarking.
