## ADDED Requirements

### Requirement: Safe versioned artifact serialization
Artifact payloads SHALL use an explicit versioned canonical format for supported DSL/RDF/reference values and SHALL NOT deserialize arbitrary Elixir terms or executable host content.

#### Scenario: Signed 64-bit value round-trips
- **WHEN** an artifact containing minimum and maximum signed 64-bit integers is serialized and decoded
- **THEN** both values round-trip exactly through tagged decimal representations without JSON precision loss

#### Scenario: Payload contains a host term or unknown tag
- **WHEN** serialization or decoding encounters a PID, function, port, unsupported struct, arbitrary object, or unknown `$kamaru` tag
- **THEN** it returns a stable codec error and creates no executable value or artifact

### Requirement: Opaque scoped artifact references
Every artifact SHALL have an opaque UUID and immutable tenant, owner-account, session, kind, schema, content-digest, provenance, trust, authorization, and creation metadata.

#### Scenario: Reference is used by its owner in the same session
- **WHEN** the owning account presents a typed reference with current memory and ontology authorization
- **THEN** Kamaru resolves it to that exact artifact and recorded schema

#### Scenario: Reference is used in another session or tenant
- **WHEN** a caller presents a valid artifact UUID outside its owning session/account or tenant
- **THEN** retrieval is denied or not found without revealing artifact metadata or payload

### Requirement: Immutable content and explicit lifecycle state
Artifact payloads and identities SHALL be immutable, while separate versioned lifecycle projections SHALL represent provisional, active, stale, expired, and deleted states.

#### Scenario: Artifact becomes stale
- **WHEN** a dependency retraction or deletion marks an active derived artifact stale
- **THEN** its original payload/digest remain reproducible for retained evidence but normal execution loading and discovery exclude it

#### Scenario: Artifact is deleted
- **WHEN** authorized deletion commits
- **THEN** the payload becomes unavailable, search visibility is removed, and a bounded digest/provenance tombstone remains for audit

### Requirement: Atomic fenced memory publication
`store` SHALL stage artifacts using unique random attempt/staging identities and deterministic `(execution, attempt, side_effect_ordinal)` bookkeeping, and artifacts SHALL become active only with one fenced successful terminal commit that rechecks current execution eligibility.

#### Scenario: Execution succeeds after storing values
- **WHEN** a program stores values and completes successfully
- **THEN** its staged artifacts become active exactly once and the result contains their typed references

#### Scenario: Execution fails or is cancelled
- **WHEN** a program stores a value and later fails, times out, or is cancelled
- **THEN** no provisional artifact becomes active or visible to later executions

#### Scenario: Worker retries a store call
- **WHEN** a crashed worker retries the same execution under a new attempt after interruption
- **THEN** the attempt receives fresh random staging identities, only one fenced terminal commit activates artifacts, and stale-attempt duplicates remain invisible until orphan cleanup

#### Scenario: Provisional writes consume storage
- **WHEN** an attempt stages artifact bytes that later fail, are cancelled, or are abandoned
- **THEN** bounded reservations enforce attempt/session/tenant/overall staging ceilings before writing and release on commit or bounded cleanup

### Requirement: Runtime-controlled provenance and trust
Kamaru SHALL assign artifact source, account, session, execution, snapshot, lineage, authorization, and trust metadata; model input SHALL NOT override them.

#### Scenario: Model claims trusted provenance
- **WHEN** store options or values claim a trusted source, another account, or elevated trust
- **THEN** the runtime rejects unsupported options or treats them only as inert caller metadata while retaining actual provenance

#### Scenario: Untrusted input produces a derived artifact
- **WHEN** an artifact derives from a model assertion overlay
- **THEN** its trust is `model_asserted` or `mixed` and cannot be upgraded by a later `store` operation

### Requirement: Authorized bounded exact loading
`load` SHALL require a typed artifact reference, current `memory.read`, owning session/account scope, all source-ontology permissions, active lifecycle, and bounded decoding resources.

#### Scenario: Source ontology permission is revoked
- **WHEN** a caller lacks any source-ontology grant required by a derived artifact
- **THEN** loading and snippet retrieval are denied even if `memory.read` is present

#### Scenario: Artifact is too large for execution loading
- **WHEN** decoding would exceed effective payload or result-byte limits
- **THEN** loading returns a resource-limit error without exposing a partial value

#### Scenario: Expiration projection lags
- **WHEN** an artifact's `expires_at` has passed but its asynchronous lifecycle projection still says active
- **THEN** load, discovery, reasoning selection, and terminal commit still treat it as expired

### Requirement: Authorized managed-evidence resolution
Service-produced evidence artifacts SHALL use the exact evidence-reference envelope, and authorized evidence export SHALL verify target digest/size and enforce ownership or the defined operations exception plus every source policy.

#### Scenario: Reasoner evidence is inspected
- **WHEN** an authorized operator exports retained raw/checker/certificate evidence
- **THEN** the service streams the exact target as an attachment without accepting a caller path or exposing expired/deleted evidence

#### Scenario: Model attempts to select a managed evidence target
- **WHEN** ordinary `store` supplies an evidence kind, target locator, path, or URL
- **THEN** validation rejects it without resolving or creating managed evidence

### Requirement: Durable cross-turn and restart retrieval
Active artifact metadata and canonical payloads SHALL survive server restarts and remain available to later authorized executions in the same session.

#### Scenario: Later turn loads an earlier result
- **WHEN** a new execution in the same session loads an active artifact created before an application restart
- **THEN** it receives the exact versioned value with original lineage and digest verification

### Requirement: Conservative transitive artifact trust
Trust SHALL be artifact-level and derived transitively: direct base data is `base`, base-only derivation is `derived`, model-only ancestry is `model_asserted`, mixed ancestry is `mixed`, and untrusted direct stores without trusted ancestry are conservatively `model_asserted`.

#### Scenario: Base and model inputs are combined
- **WHEN** an artifact derives from both base-only and model-asserted ancestry
- **THEN** its immutable trust is `mixed` and no later producer upgrades it

#### Scenario: Derived artifact uses only base inputs
- **WHEN** an artifact is computed entirely from trusted base ancestry
- **THEN** its trust is `derived`, while unmodified direct base extraction remains `base`
