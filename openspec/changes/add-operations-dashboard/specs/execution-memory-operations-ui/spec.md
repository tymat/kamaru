## ADDED Requirements

### Requirement: Bounded execution inspection
Execution screens SHALL require `executions.read` and source-ontology authorization and SHALL provide bounded filters/pages with state, session/snapshot, timestamps, safe errors, effective limits, resources, and authorized result/references.

#### Scenario: Running execution is inspected
- **WHEN** an authorized user opens a running execution
- **THEN** the UI shows persisted status and resource metadata without execution-local bindings, raw source secrets, or stacktraces

#### Scenario: Execution becomes terminal
- **WHEN** polling observes success, failure, cancellation, or timeout
- **THEN** the UI stops polling and displays the actual terminal outcome and safe audit link only if audit-authorized

### Requirement: Authorized asynchronous cancellation
Cancellation controls SHALL require `executions.cancel`, invoke the execution service, and report the observed then persisted terminal state rather than assuming immediate cancellation.

#### Scenario: Cancellation races with completion
- **WHEN** a user requests cancellation as execution completes
- **THEN** the UI displays the service's single actual terminal state without forcing `cancelled` over `succeeded`

### Requirement: Explicit session close and deletion
Session controls SHALL call the existing lifecycle service with central ownership, expected lifecycle version, and explicit confirmation. Close SHALL require `executions.cancel`; delete SHALL additionally require `memory.delete`; cross-account use SHALL additionally require `accounts.manage`, all with current source policy. Close SHALL prevent/cancel work and prohibit new executions; deletion SHALL also tombstone the session and schedule bounded cascading cleanup without rewriting audit evidence. Exact last-action replay/same-state current-version behavior SHALL follow the execution contract, with 409 for every other stale version.

#### Scenario: Session is closed
- **WHEN** an authorized owner confirms close using the current lifecycle version
- **THEN** queued/running work follows the cancellation contract, new submissions are denied, and the actual lifecycle state is displayed

#### Scenario: Session deletion cascades
- **WHEN** deletion is confirmed with the current lifecycle version
- **THEN** artifacts, overlays, vectors, staged files, and queued work enter their bounded cleanup lifecycle, tombstone inspection retains only authorized metadata, and audit bytes remain unchanged

#### Scenario: Optional expiry or stale confirmation occurs
- **WHEN** configured TTL/idle expiry invokes the lifecycle service or another operation changes the lifecycle version before confirmation
- **THEN** expiry follows the same close/delete behavior, while stale submissions return a conflict and require refreshed review; no surprise quota-driven eviction occurs

### Requirement: Session and artifact metadata inspection
Session/artifact screens SHALL enforce tenant, owning session/account, memory, and source authorization and show exact snapshot, schema/kind, digest/size, provenance, trust, lineage, and lifecycle metadata.

#### Scenario: Artifact is stale
- **WHEN** an authorized user inspects a stale derived artifact
- **THEN** the UI shows its stale reason and exact historical lineage without presenting it as a current active conclusion

#### Scenario: Deleted artifact is inspected
- **WHEN** an authorized operational view shows a deleted tombstone
- **THEN** no payload download, restore, graph exploration, or arbitrary code-execution action is offered

### Requirement: Confirmed optimistic artifact deletion
Artifact deletion SHALL require `memory.delete`, current source authorization, expected lifecycle version, explicit impact confirmation, and audit evidence.

#### Scenario: Deletion succeeds
- **WHEN** an authorized user confirms the displayed artifact and current lifecycle version
- **THEN** payload/search availability is removed and a tombstone remains without erasing original audit evidence

#### Scenario: Deletion uses a stale version
- **WHEN** another operation changes lifecycle before confirmation
- **THEN** the service returns a conflict and the UI requires refreshed review rather than forcing deletion

### Requirement: Capability-aware operational errors
Operational screens SHALL show only safe stable error details and SHALL independently enforce execution, memory, and audit permissions for related links/actions.

#### Scenario: Executor lacks audit access
- **WHEN** a user can inspect execution status but lacks `audit.read`
- **THEN** execution errors remain visible in safe form while audit details/export controls are denied
