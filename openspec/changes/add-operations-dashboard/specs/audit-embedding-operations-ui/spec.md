## ADDED Requirements

### Requirement: Authorized structured audit inspection
Audit screens SHALL require `audit.read` and provide tenant-scoped filters, bounded keyset pages, and escaped versioned JSON event details with actor, policy, context, lineage, resource, and outcome evidence.

#### Scenario: Auditor filters denial events
- **WHEN** an authorized auditor selects `authorization.denied` and a time range
- **THEN** results include only matching tenant events with matched policy/rule evidence and stable pagination

#### Scenario: Audit detail contains markup-like text
- **WHEN** an event contains user/model/provider text
- **THEN** the UI renders it as escaped data without executing it or modifying evidence

### Requirement: Integrity verification and controlled export
Audit tools SHALL report bounded contiguous-range chain-verification results accurately and SHALL require `audit.export` for NDJSON/manifest downloads. Export selection filters SHALL be distinct from the contiguous verification range, and filtered NDJSON alone SHALL NOT be displayed as chain proof.

#### Scenario: Chain mismatch is found
- **WHEN** verification detects a digest or sequence mismatch
- **THEN** the UI identifies the failed range/first mismatch and does not display the evidence as verified

#### Scenario: Reader attempts export
- **WHEN** a principal has `audit.read` but not `audit.export`
- **THEN** event inspection remains available but download actions and direct export events are denied

### Requirement: Audit archive and retention status
Audit operations SHALL expose read-only chain-head summaries, verified archive/checkpoint identities and ranges, configured retention, and capacity alerts without treating checkpoints as external anchors or deleting evidence automatically to admit work.

#### Scenario: Retention or archive status is inspected
- **WHEN** an authorized auditor opens audit operations status
- **THEN** archive/checkpoint verification, retention, and capacity state come from the audit service, with no evidence-edit, automatic-eviction, or LLM-interpretation control

### Requirement: No audit mutation or LLM interpretation feature
The dashboard SHALL NOT edit original audit evidence or provide LLM-assisted audit interpretation in the initial release.

#### Scenario: Audit detail is displayed
- **WHEN** a user opens any event or derived reference
- **THEN** no edit/endorse/LLM-interpret control is available and original evidence remains immutable

### Requirement: Set-once embedding configuration UI
Embedding display SHALL require `embedding.read`; setup/rotation screens SHALL require both `embedding.read` and `embedding.configure`, validate exact provider/model identity before activation, and make provider/model/revision/preprocessing/dimensions/normalization/metric read-only afterward.

#### Scenario: Local benchmark candidate is reviewed
- **WHEN** an authorized administrator selects the local benchmark candidate
- **THEN** the review may show `BAAI/bge-small-en-v1.5`, 384 dimensions, L2 normalization, and cosine distance, clearly labelled as a candidate until benchmark acceptance selects the pinned default, together with the one-time activation constraint

#### Scenario: Active model change is attempted
- **WHEN** a user submits altered model/provider fields through a hidden input or direct event
- **THEN** the provider service returns `embedding_configuration_locked` and existing indexes remain unchanged

### Requirement: Explicit external corpus and query egress confirmation
OpenRouter and generic external activation SHALL require separate explicit confirmation that selected artifact text projections/chunks and semantic query text will leave the deployment, controlled egress policy, and normal sensitive-action confirmation. Existing-corpus activation SHALL additionally require `memory.read` and every current source authorization; an empty-corpus known-input probe requires no corpus access. Activation grants later eligible indexing consent, not payload-reading authority.

#### Scenario: External activation lacks either confirmation
- **WHEN** an administrator omits or falsifies corpus or query egress confirmation through the form or a forged event
- **THEN** no external provider call or activation occurs and the existing configuration remains intact

### Requirement: Write-only credential rotation
Credential rotation SHALL preserve embedding identity, validate replacement credentials, expose neither old nor new plaintext after submission, and show safe validation results.

#### Scenario: Rotation succeeds
- **WHEN** a valid same-model credential is submitted
- **THEN** the UI reports success and audit reference without displaying the secret or triggering reindexing

#### Scenario: Rotation changes model identity
- **WHEN** the replacement credential resolves to another model/dimension
- **THEN** the existing credential/configuration remains active and the UI reports a safe identity mismatch

### Requirement: Honest provider and indexing status
Embedding status SHALL distinguish pending/active/failed configuration, indexing progress, provider errors, and unavailable states without offering migration or claiming semantic completeness prematurely.

#### Scenario: External provider is retired
- **WHEN** the configured external provider/model becomes unavailable or is retired
- **THEN** semantic operations alone become unavailable/degraded, exact/metadata/text retrieval continues, and no fallback, migration, or model substitution is offered

#### Scenario: Existing artifacts are still indexing
- **WHEN** configuration is active but backfill is incomplete
- **THEN** the UI displays pending counts/status from actual work and no migration/reindex or false-complete indicator
