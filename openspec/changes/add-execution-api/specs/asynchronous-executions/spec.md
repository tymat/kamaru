## ADDED Requirements

### Requirement: Durable explicit execution states
Executions SHALL persist exactly `queued`, `running`, `succeeded`, `failed`, `cancelled`, and `timed_out`, with terminal states immutable and transitions guarded against stale workers.

#### Scenario: Execution follows the normal lifecycle
- **WHEN** an accepted execution is leased and completes successfully
- **THEN** its persisted history follows `queued`, `running`, `succeeded` with UTC timestamps and one terminal audit event

#### Scenario: Stale worker attempts completion
- **WHEN** a worker with an obsolete fencing generation tries to update an execution owned by a newer generation
- **THEN** the update is rejected and cannot replace the current state or commit its outputs

### Requirement: Atomic idempotency
Submission SHALL atomically persist an idempotency fingerprint, execution, queue item, and acceptance audit event under a tenant/account/session/key scope, retaining token identity only as audit metadata.

#### Scenario: Identical submission is retried
- **WHEN** the same scoped key and identical submission fingerprint are received once or concurrently
- **THEN** every accepted retry refers to one execution and no duplicate queue item is created

#### Scenario: Same key carries different content
- **WHEN** a retained scoped key is reused with different source or canonical requested limits; session/snapshot identity remains fixed by the key scope
- **THEN** Kamaru returns 409 `idempotency_conflict` and does not execute either a new or altered program

### Requirement: Bounded per-tenant admission and scheduling
Kamaru SHALL enforce system-governed API rates, queued/running execution counts, per-tenant worker concurrency, and deterministic deficit round-robin over tenant UUID with per-tenant FIFO `(accepted_at, execution_id)`, bounded deficit credit, and a persisted next-tenant position.

#### Scenario: Tenant queue is full
- **WHEN** a tenant has reached its queued-execution ceiling
- **THEN** a new submission returns 429 `quota_exceeded`, includes `Retry-After` when known, and creates no queued work

#### Scenario: One tenant is overloaded
- **WHEN** one tenant submits sustained work while another has queued executions
- **THEN** the scheduler preserves bounded capacity for the other tenant according to the documented fair-selection policy

### Requirement: System-governed execution ceilings
Kamaru SHALL enforce finite ceilings for source, nesting, steps, iterations, wall time, rows, response bytes, and queued/running work, allowing callers to request only lower supported values.

#### Scenario: Caller lowers a limit
- **WHEN** an execution requests a positive `max_steps` below the system ceiling
- **THEN** the lower value governs evaluation and is recorded as the effective limit

#### Scenario: Program exceeds wall time
- **WHEN** execution reaches its absolute wall-time deadline before successful completion
- **THEN** cleanup runs and the persisted terminal state is `timed_out` with no partial result commit

### Requirement: Coordinated cancellation and cleanup
Cancellation SHALL signal the DSL, active PostgreSQL work, and any registered reasoner/provider cleanup callback, and SHALL prevent partial memory or artifact commits.

#### Scenario: Queued execution is cancelled
- **WHEN** cancellation wins before a worker starts evaluation
- **THEN** the execution transitions directly from `queued` to `cancelled` and no program construct executes

#### Scenario: Cancellation races with worker completion
- **WHEN** cancellation and successful completion compete for the terminal transition
- **THEN** exactly one guarded terminal state commits and status/audit evidence agree

### Requirement: Crash recovery without duplicate visible effects
Workers SHALL use leases, heartbeats, and fencing generations so interrupted work can be recovered without stale or duplicate visible side effects.

#### Scenario: Worker crashes while running
- **WHEN** a worker stops renewing its lease before a terminal commit
- **THEN** recovery atomically persists `running -> queued` with a new fencing generation and unique attempt/staging identity, then leases the ordinary `queued -> running` transition without creating a second execution ID

#### Scenario: Process restarts with queued work
- **WHEN** the application restarts with durable queued executions
- **THEN** eligible jobs resume under their persisted tenant, delegated authority, snapshot, and effective limits

### Requirement: Separate mutation state and read-authorized execution detail
Submission and cancellation responses SHALL use the bounded `ExecutionState` projection without result, artifact, safe terminal error, or resource detail. `GET` execution detail SHALL require `executions.read`, current source policy, and ownership or cross-account `accounts.manage`, and SHALL require the documented terminal fields for its observed state.

#### Scenario: Cancellation observes an already failed execution
- **WHEN** a caller with cancellation authority but without execution-read authority receives the mutation response
- **THEN** it contains identity/state/timestamps/audit reference only, and no failure detail, result, artifact list, or resource detail

#### Scenario: Succeeded execution detail is polled
- **WHEN** an authorized read observes `succeeded`
- **THEN** the response contains required result, artifacts, end timestamp, and resource metadata in addition to common state

### Requirement: Immutable delegated execution context
Every queued and running execution SHALL retain its tenant, account, authorization snapshot, session, ontology snapshot, source digest, and effective limits.

#### Scenario: New default snapshot is selected
- **WHEN** queued work resumes after the ontology default changes
- **THEN** it still uses its original session and snapshot identities

### Requirement: Audited resource and terminal outcomes
Kamaru SHALL record acceptance, start, terminal state, actual resource use, effective limits, cancellation/timeout details, output references, and available safe errors for each execution.

#### Scenario: Execution fails in the interpreter
- **WHEN** evaluation returns a type or limit error
- **THEN** the execution becomes `failed` and its status and audit record contain the same stable error code and consumed-resource metadata

#### Scenario: Required audit append fails
- **WHEN** acceptance cannot commit its required audit event
- **THEN** no execution is accepted or queued and the caller receives a safe failure rather than an unaudited execution ID

### Requirement: Current execution eligibility
Accepted executions SHALL preserve their original authorization snapshot as evidence while lease acquisition, bounded heartbeats, and fenced terminal commit recheck the identity contract's complete current-eligibility predicate, including exact originating token/web-session credential, unchanged eligible assigned role version, current scope, active session, and every current source policy.

#### Scenario: Authority is revoked during execution
- **WHEN** current eligibility is lost after acceptance
- **THEN** the coordinator cancels affected work with audit evidence and no stale worker commits side effects

### Requirement: Run-start and queue deadlines
Execution wall time SHALL begin at actual run start, while any queue-expiration deadline SHALL begin at acceptance and remain separately reported.

#### Scenario: Queued execution starts later
- **WHEN** a job waits without queue expiry and then starts
- **THEN** its full effective run wall-time budget begins at that run start rather than being reduced by earlier queue wait
