## 1. Versioned HTTP boundary

- [ ] 1.1 Add pinned Phoenix HTTP dependencies and endpoint/router/plug configuration through Docker without adding LiveView or frontend features.
- [ ] 1.2 Implement the normative `contracts/openapi-v1.json` schemas and add executable JSON fixtures for common envelopes, errors, sessions, executions, polling, and cancellation.
- [ ] 1.3 Implement bearer-token authentication, JSON/media/body validation, delegated-principal propagation, request IDs, and safe HTTP error mapping.
- [ ] 1.4 Implement idempotent session creation/inspection plus expected-lifecycle-version close/delete, optional configured TTL/idle expiry, cascading cleanup/tombstones, explicit/default ready snapshot resolution, account binding, tenant isolation, and policy checks without audit rewriting.

## 2. Idempotent durable submission

- [ ] 2.1 Implement execution, idempotency, queue-item, authorization-snapshot, and effective-limit schemas and migrations.
- [ ] 2.2 Implement pre-queue DSL/static operation-capability validation and caller-lower-only requested-limit validation.
- [ ] 2.3 Implement atomic execution/idempotency/queue/audit acceptance and fingerprint-conflict handling, including concurrent retries.
- [ ] 2.4 Implement execution polling with terminal shaped DSL results, artifact-reference extension points, safe errors, and no intermediate bindings.

## 3. Workers, quotas, and cancellation

- [ ] 3.1 Implement durable workers with leases, bounded heartbeat/current-eligibility checks, revocation-triggered cancellation, unique attempt/staging identities, fencing generations, crash recovery, and immutable guarded terminal states.
- [ ] 3.2 Implement atomic per-tenant admission/rate/concurrency limits and deterministic deficit round-robin over tenant UUID with per-tenant FIFO, bounded deficits, persisted recovery state, and validated system configuration.
- [ ] 3.3 Start execution wall-time deadlines at actual run start, measure optional queue expiry from acceptance, and implement queued/running cancellation across DSL and PostgreSQL boundaries plus registered future cleanup callbacks.
- [ ] 3.4 Implement lifecycle/resource audit producers and consistent status/audit terminal transitions.
- [ ] 3.5 Add tests for duplicate/concurrent submission, overload/fairness, timeout, cancellation races, stale workers, crashes/restarts, and failed audit commits.

## 4. Verification and handoff

- [ ] 4.1 Add HTTP schema/conformance, authorization, tenant-isolation, and DSL rejection tests for every documented route and error class.
- [ ] 4.2 Document the operation-registration and side-effect fencing contracts consumed by ontology, memory, reasoning, and semantic changes.
- [ ] 4.3 Benchmark queue and lifecycle behavior sufficiently to propose numeric defaults without presenting provisional values as production-proven.
- [ ] 4.4 Run all checks in Docker, audit every scenario, and strictly validate this change without adding ontology operations or durable memory.
