## ADDED Requirements

### Requirement: Versioned authenticated JSON interface
Kamaru SHALL expose the orchestrator contract beneath `/api/v1`, require bearer API-token authentication and UTF-8 JSON bodies, and publish checked-in OpenAPI 3.1 request/response schemas and fixtures.

#### Scenario: Valid session request is made
- **WHEN** a valid token sends `application/json` to a documented version `1` route
- **THEN** the endpoint validates the body against its schema and returns the documented JSON envelope and status

#### Scenario: Authentication fails
- **WHEN** a request lacks a token or presents an invalid, expired, revoked, or disabled credential
- **THEN** the endpoint returns 401 with the standard non-disclosing error and executes no session or program operation

#### Scenario: Contract is checked
- **WHEN** the containerized API conformance suite runs
- **THEN** every implemented route, required field, error envelope, and execution state matches the published version `1` schema

### Requirement: Explicit session creation and pinning
`POST /api/v1/sessions` SHALL accept `ontology_id` and optional `snapshot_id`, require `executions.create` authorization, resolve a ready snapshot once, and bind the session to its tenant, delegated account, and immutable snapshot.

#### Scenario: Default snapshot is selected
- **WHEN** a valid request omits `snapshot_id` and the ontology has a ready default
- **THEN** the 201 response identifies the session and the exact resolved default snapshot

#### Scenario: Exact snapshot is selected
- **WHEN** a valid request supplies an authorized ready `snapshot_id`
- **THEN** the session pins that snapshot even if the ontology default differs or later changes

#### Scenario: Snapshot selection fails
- **WHEN** the requested snapshot is unavailable, not ready, cross-tenant, or unauthorized
- **THEN** no session is created and the response does not substitute another snapshot or reveal cross-tenant existence

### Requirement: Non-disclosing session inspection
`GET /api/v1/sessions/:id` SHALL require `executions.read`, matching ontology authorization, and owning-account scope or cross-account `accounts.manage`, and SHALL return session metadata, exact snapshot, and bounded execution-reference pages.

#### Scenario: Authorized user resumes a session
- **WHEN** a principal with current session access retrieves its metadata
- **THEN** the response contains the original account, ontology, snapshot, timestamps, and execution references with no execution-local bindings

#### Scenario: Another tenant names the session
- **WHEN** a principal supplies another tenant's session UUID
- **THEN** the response is 404 and no session metadata is revealed

### Requirement: Idempotent execution-submission contract
`POST /api/v1/executions` SHALL require a bounded `Idempotency-Key`, `session_id`, DSL `source`, and only supported optional lower `requested_limits`.

#### Scenario: Valid pure program is submitted
- **WHEN** an authorized request supplies a valid program and idempotency key
- **THEN** Kamaru returns 202 with execution ID, session, snapshot, `queued` status, submission timestamp, and audit reference

#### Scenario: Invalid program is submitted
- **WHEN** DSL parsing, static validation, or operation-capability validation fails
- **THEN** the request returns 422 with a safe structured DSL error and audit reference and no execution is queued

#### Scenario: Caller requests an excessive limit
- **WHEN** `requested_limits` includes an unknown, nonpositive, or above-ceiling value
- **THEN** validation rejects it before queueing and does not silently clamp it

### Requirement: Execution status retrieval
`GET /api/v1/executions/:id` SHALL require `executions.read`, matching ontology policy, and owning-account scope or cross-account `accounts.manage`, and SHALL expose only status, shaped terminal results, registered artifact/audit references, safe errors, and execution metadata. Submission/cancellation SHALL use the separate `ExecutionState` response without result, artifact, safe terminal error, or resource detail. Succeeded GET detail SHALL require result, artifacts, end time, and resources; failed/cancelled/timed-out GET detail SHALL require safe error, end time, and resources.

#### Scenario: Execution is still active
- **WHEN** an authorized caller polls a queued or running execution
- **THEN** the response includes its current persisted state and timestamps but no intermediate bindings

#### Scenario: Execution succeeds
- **WHEN** an authorized caller polls a succeeded pure-DSL execution
- **THEN** the response includes its final DSL JSON value, audit reference, and resource metadata without raw stacktraces or host terms

### Requirement: Cancellation endpoint
`POST /api/v1/executions/:id/cancel` SHALL require `executions.cancel`, matching ontology authorization, and owning-account scope or cross-account `accounts.manage`, and SHALL initiate or confirm cancellation without changing an already terminal execution or returning read-protected terminal detail.

#### Scenario: Running execution is cancelled
- **WHEN** an authorized caller requests cancellation of a running execution
- **THEN** the endpoint returns 202 with the observed state and polling eventually reports `cancelled` after cleanup

#### Scenario: Succeeded execution is cancelled
- **WHEN** cancellation is requested after success has committed
- **THEN** the execution remains `succeeded` and the response reports its actual state

### Requirement: Safe structured HTTP failures
API failures SHALL use stable codes, safe messages, structured details, request IDs, and available audit IDs, with no stacktraces, secrets, host paths, or arbitrary internal terms.

#### Scenario: Resource or state conflicts occur
- **WHEN** idempotency payloads conflict, state transitions are invalid, request media is unsupported, or body size exceeds its limit
- **THEN** the endpoint uses the documented 409, 415, or 413 response and the same versioned error envelope

#### Scenario: Tenant resource is missing or hidden
- **WHEN** an authenticated caller requests a nonexistent or cross-tenant execution
- **THEN** the response is the same 404 shape without disclosing the other tenant's data

### Requirement: Idempotent session lifecycle controls
Session creation SHALL be idempotent under tenant/account/ontology/key. Close SHALL require `executions.cancel`; delete SHALL additionally require `memory.delete`; cross-account use SHALL additionally require `accounts.manage`, all with current source policy and expected lifecycle version. Close SHALL prevent/cancel work; deletion SHALL tombstone the session and schedule cascading artifact, overlay, vector, staged-file, and queued-work cleanup without rewriting audit history. Both routes SHALL document 413/415. The service SHALL record last action/previous version, accept exact last-action replay as a no-op, permit closed-to-delete at current version, make deleted-to-close a current-version no-op, and return 409 for every other stale request.

#### Scenario: Session is closed
- **WHEN** an authorized caller closes an active session
- **THEN** new submissions are rejected, affected work is cancelled, and exact last-action replay or same-state close at current version observes the closed session without extra effects

#### Scenario: Session expires under administrative policy
- **WHEN** an optional configured TTL or idle deadline is reached
- **THEN** the same close/deletion service applies rather than quota-driven silent eviction

#### Scenario: Session is deleted
- **WHEN** an authorized caller deletes a session
- **THEN** its lifecycle tombstone remains for authorized inspection and dependent payloads become unavailable through ordinary operations

#### Scenario: Deleted session receives close
- **WHEN** close names a deleted session with its current lifecycle version
- **THEN** the operation is a no-op that cannot resurrect the session, while a stale version other than an exact last-action replay returns 409

#### Scenario: Closed session is deleted
- **WHEN** delete names a closed session with its current lifecycle version
- **THEN** deletion advances the lifecycle exactly once and a replay with the recorded previous version returns the unchanged deleted state
