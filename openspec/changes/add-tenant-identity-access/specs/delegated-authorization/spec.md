## ADDED Requirements

### Requirement: Delegated user authority only
Every orchestrator-originated principal SHALL identify an enabled user account, and its effective authority SHALL be bounded by the account role, token scope, ontology policy, and session restrictions.

#### Scenario: Model requests elevated authority
- **WHEN** submitted source or request metadata claims an administrator identity, different tenant, or additional capability
- **THEN** the claimed authority is ignored or rejected and the verified delegated principal remains unchanged

#### Scenario: Asynchronous work uses delegated context
- **WHEN** accepted work runs without the original HTTP process
- **THEN** it uses the recorded delegated authorization snapshot and retains the account and token references

### Requirement: Explicit deny over allow
Whole-ontology policy evaluation SHALL deny whenever any matching explicit deny exists, regardless of matching allows or rule storage order.

#### Scenario: Allow and deny both match
- **WHEN** matching rules include both an explicit allow and explicit deny for the requested capability and ontology
- **THEN** the decision is deny and includes both matched rule identifiers and the policy version

#### Scenario: Rule insertion order changes
- **WHEN** equivalent policy rules are evaluated in different storage or insertion orders
- **THEN** the authorization decision and matched rule set remain identical

### Requirement: Explicit allow and default denial
Absent a matching deny, access SHALL require both a matching explicit ontology allow and the requested capability within the principal's effective account and token scope; otherwise access SHALL be denied.

#### Scenario: Explicit allow is present
- **WHEN** the principal has the capability and a matching ontology allow and no matching deny
- **THEN** authorization allows the requested operation and returns its policy evidence

#### Scenario: No rule matches
- **WHEN** no explicit rule matches the capability and ontology
- **THEN** authorization denies with a stable default-deny reason

#### Scenario: Ontology allow exceeds token scope
- **WHEN** an ontology allow matches but the token lacks the capability or excludes the ontology
- **THEN** authorization denies because policy cannot broaden the delegated principal

### Requirement: Initial ontology creation authority
Initial ontology creation, including its initial RDF import, SHALL require `ontologies.import` without requiring a logically impossible preexisting ontology policy and SHALL NOT create an allow rule or grant read, definition-publication, default-selection, or subsequent import authority.

#### Scenario: Publisher creates the first ontology
- **WHEN** a principal with tenant-scoped `ontologies.import` creates a new ontology and imports its initial RDF
- **THEN** Kamaru permits that creation operation but creates no implicit ontology allow and requires normal capability-plus-policy authorization for later operations

#### Scenario: Creator reads without an allow
- **WHEN** the creator attempts to query the new ontology without `ontologies.read` and a matching explicit allow
- **THEN** Kamaru denies the read despite the creator's initial-import authority

### Requirement: Versioned unordered policy definitions
Policy updates SHALL create immutable policy versions, and rules SHALL have no first-match behavior or numeric priority.

#### Scenario: Policy is changed
- **WHEN** an authorized administrator adds, removes, or changes a rule
- **THEN** a new policy version is created while earlier versions remain addressable for execution evidence

#### Scenario: Priority is supplied
- **WHEN** a policy definition supplies rule priority, first-match semantics, or unsupported resource granularity
- **THEN** validation rejects it rather than silently assigning precedence

### Requirement: Whole-ontology resource scope
Initial policy SHALL grant or deny capabilities for a stable ontology UUID across its snapshots, and SHALL NOT support entity-, relationship-, triple-, or property-level rules.

#### Scenario: New snapshot is published
- **WHEN** an ontology with an existing allow receives a new ready snapshot
- **THEN** the ontology-level grant applies to explicitly authorized access to that snapshot without a new per-snapshot rule

#### Scenario: Fine-grained policy is supplied
- **WHEN** a rule attempts to restrict one entity, property, relationship, or triple
- **THEN** validation rejects the unsupported granularity

### Requirement: Structured reproducible decisions
Every authorization decision SHALL return a structured allow or denial with stable reason, exact policy version, and matched rule identifiers for audit recording.

#### Scenario: Access is denied
- **WHEN** a principal requests an unauthorized operation
- **THEN** no protected operation executes and the decision evidence is available for a denial audit event

#### Scenario: Resource belongs to another tenant
- **WHEN** a principal supplies another tenant's ontology identifier
- **THEN** authorization does not reveal that resource's existence and produces a tenant-scoped denial

### Requirement: Delegated authorization snapshots
Accepted asynchronous executions SHALL record a versioned immutable authorization snapshot sufficient to reproduce effective capabilities, role, policy, scope, and originating token/web-session decisions. Lease acquisition, bounded heartbeats, and fenced terminal commit SHALL apply one current-eligibility predicate requiring enabled tenant/account, unchanged eligible assigned role version, an eligible exact originating credential, current effective scope, an active session, and all current source policies.

#### Scenario: Administration changes after acceptance
- **WHEN** a role or policy is edited after an execution is accepted
- **THEN** that execution retains its recorded authorization snapshot for reproducibility while new requests and all current-eligibility checks resolve current authority

#### Scenario: Role assignment or web session changes after acceptance
- **WHEN** the account is assigned another role version, its scope narrows, or the originating web session is revoked after acceptance
- **THEN** lease, heartbeat, and fenced-commit eligibility deny continuation even though the original token/reference and authorization evidence remain unchanged

#### Scenario: Source policy is lost before commit
- **WHEN** a current source-ontology allow is removed or a matching deny is added before terminal commit
- **THEN** no staged result becomes active and the affected work is safely cancelled with new audit evidence

#### Scenario: Token is revoked after acceptance
- **WHEN** a token is revoked or its account, tenant, role, or assigned role version is disabled while accepted work is queued or running
- **THEN** lease acquisition and bounded heartbeat eligibility checks deny continuation, Kamaru safely cancels affected work with audit evidence, and the original authorization snapshot remains unchanged historical evidence

### Requirement: Central ownership and non-escalating administration
Session and execution ownership SHALL be immutable and account bound. Submission SHALL be owning-account-only, and cross-account operational actions SHALL require `accounts.manage` in addition to the domain capability and every source policy. Role/account/token administration SHALL NOT grant authority outside the actor's current delegable boundary or the target account's eligible role.

#### Scenario: Operator cancels another account's execution
- **WHEN** an operator has `executions.cancel` and current source policy but lacks `accounts.manage`
- **THEN** the cross-account cancellation is denied without changing the execution

#### Scenario: Role administrator attempts to create a broader role
- **WHEN** a role version contains a capability outside the actor's current effective delegable set
- **THEN** validation rejects it and no assignable role version is published

#### Scenario: Token administrator targets another account
- **WHEN** a caller creates a token for another account without `accounts.manage`, or requests scopes outside either the target role or the actor's delegable boundary
- **THEN** no credential is issued

#### Scenario: Session lifecycle authority is evaluated
- **WHEN** a session close or delete is requested
- **THEN** close requires `executions.cancel`, delete additionally requires `memory.delete`, and any cross-account action additionally requires `accounts.manage`, all with current source authorization
