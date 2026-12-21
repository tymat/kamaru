## ADDED Requirements

### Requirement: Bounded asynchronous RDF import UI
Authorized snapshot screens SHALL stream bounded Turtle, N-Triples, or RDF/XML uploads into the ingestion service and display processing/ready/failed status and safe diagnostics. Existing-ontology lists/status SHALL require `ontologies.read` plus applicable policy; only new-ontology creation/initial import uses the `ontologies.import` no-preexisting-policy exception, and subsequent imports require import authority plus policy.

#### Scenario: Valid import is submitted
- **WHEN** an authorized user selects an ontology and valid RDF file within displayed limits
- **THEN** the UI returns a snapshot reference and shows asynchronous status, digest, triple count, and ready state from actual service data

#### Scenario: Import-only principal requests existing status
- **WHEN** a principal with `ontologies.import` but without `ontologies.read` or matching policy opens an existing snapshot status route
- **THEN** access is denied or non-disclosed and no import-account exception is applied

#### Scenario: Malicious RDF is uploaded
- **WHEN** a file contains external entities, excessive input, or malformed RDF
- **THEN** the ingestion service rejects or fails it safely and the UI displays no raw stacktrace, host path, or partial ready snapshot

### Requirement: Immutable snapshot version and default controls
Snapshot screens SHALL list immutable versions/export canonical ready snapshots and SHALL delegate default selection to the central snapshot service, which requires `ontologies.default.manage`, matching policy, authorized ready versions, and expected-version confirmation.

#### Scenario: Default snapshot changes
- **WHEN** an authorized administrator confirms a new default with the current expected ontology version
- **THEN** the UI explains that existing sessions remain pinned and only new sessions resolve the new default

#### Scenario: Read-only principal attempts default selection
- **WHEN** a caller with `ontologies.read` but without `ontologies.default.manage` submits the event directly
- **THEN** the central service denies it and the selected default remains unchanged

#### Scenario: Failed snapshot default is attempted
- **WHEN** a forged event selects a processing, failed, or cross-tenant snapshot
- **THEN** the service rejects it and no ontology default changes

### Requirement: Plain-source access-pattern publication
Access-pattern screens SHALL provide metadata, parameter-schema, and plain DSL source fields with server-side static validation and immutable publication under `definitions.publish`.

#### Scenario: Invalid pattern is validated
- **WHEN** source has an unknown operation, invalid `params`, or unsafe nesting
- **THEN** the UI displays phase, stable code, safe message, line/column, and does not offer publication as valid

#### Scenario: Pattern is published
- **WHEN** a new valid ontology/name/version passes review with an unexpired exact-content-bound server validation ticket
- **THEN** its exact source digest, required capabilities, and audit reference are recorded and the published version becomes read-only

### Requirement: Revalidation of changed or expired definitions
Access-pattern and rule publication SHALL require a server-issued validation ticket bound to exact normalized metadata/source, validator versions, tenant/ontology, and server ticket identity, and SHALL reject changed or expired tickets until authoritative validation is run again.

#### Scenario: Source changes after validation
- **WHEN** a user edits validated source or its ticket expires before confirmation
- **THEN** publication is unavailable until fresh validation succeeds; the UI never substitutes another ticket

### Requirement: Conservative DL-safe rule publication
Rule screens SHALL use the KM rule validator/compiler and SHALL publish only new immutable versions that pass grammar, DL-safety, and supported compilation checks.

#### Scenario: Unsafe rule is submitted
- **WHEN** source contains an unbound head variable or unsupported logical construct
- **THEN** publication is unavailable and the validation location/reason is displayed without an override control

#### Scenario: Rule is revised
- **WHEN** an administrator starts from an existing rule's source
- **THEN** publication requires a new positive version and never edits the prior AST or digest

### Requirement: No visual ontology or general execution console
The administration dashboard SHALL NOT include visual ontology editing, graph exploration, a visual DSL builder, raw SPARQL console, or execute-as-publisher action.

#### Scenario: Publisher views definition source
- **WHEN** a definition publisher opens an access-pattern or rule version
- **THEN** the UI offers inspection/new-version authoring only and no elevated arbitrary execution or base-data mutation action

### Requirement: Authorized snapshot export
Canonical snapshot download SHALL use the snapshot service's authorization and stream exact ready N-Quads with its recorded digest, not a browser-generated or partial file.

#### Scenario: Authorized export completes
- **WHEN** a user downloads a ready snapshot
- **THEN** the bytes hash to the listed content digest and the action retains its audit reference
