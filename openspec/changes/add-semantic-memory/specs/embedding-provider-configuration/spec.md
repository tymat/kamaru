## ADDED Requirements

### Requirement: Fully offline local provider
Kamaru SHALL provide a pinned local embedding provider selected by recorded benchmarks, with `BAAI/bge-small-en-v1.5`/384 dimensions as a candidate rather than a settled default, and with exact model/runtime/tokenizer artifacts, L2 normalization, cosine distance, checksums, and disabled runtime downloads.

#### Scenario: Local provider runs without external network
- **WHEN** external network access is unavailable and the pinned local artifacts are installed
- **THEN** the provider returns a valid embedding of the selected pinned model's dimensions without contacting an external service; a 384-dimensional BGE candidate fixture is used when that candidate is selected

#### Scenario: Model artifact checksum fails
- **WHEN** a preloaded model or tokenizer artifact does not match its recorded checksum
- **THEN** local-provider activation fails before inference and no fallback model is loaded

### Requirement: Set-once tenant embedding identity
Each tenant SHALL have at most one active provider/model configuration, and its provider, exact model/revision, tokenizer, preprocessing, per-kind text/chunk projections, dimensions, normalization, distance, vector storage type, and index schema SHALL be immutable after activation.

#### Scenario: First valid configuration is activated
- **WHEN** `embedding.configure` authorizes a configuration and its known-input probe validates model identity, finite dimensions, and normalization
- **THEN** the configuration becomes active with a canonical embedding identity and starts bounded indexing of eligible artifacts

#### Scenario: Active provider or model is changed
- **WHEN** a tenant with an active configuration attempts to change provider, model, revision, preprocessing, dimensions, normalization, or distance
- **THEN** Kamaru returns `embedding_configuration_locked` and retains the existing indexes without migration or reindexing

### Requirement: Local, OpenRouter, and generic adapters
Provider adapters SHALL support pinned local inference, OpenRouter embeddings, and a documented generic OpenAI-compatible HTTP embeddings contract under one validated provider interface.

#### Scenario: External provider returns an invalid vector
- **WHEN** an adapter receives a wrong returned model identity, wrong dimensions, non-finite values, an oversized response, or malformed JSON, including from OpenRouter; OpenRouter provider routing is separately enforced by the request allowlist because its embeddings response has no returned provider field
- **THEN** it rejects the response with a safe provider error and creates no vector index row

#### Scenario: Caller supplies a model override
- **WHEN** artifact text, DSL options, or request metadata attempts to select another provider/model or inject headers
- **THEN** the adapter ignores/rejects it and uses only the tenant's verified active configuration

### Requirement: Protected credential rotation
Credential rotation SHALL preserve exact embedding identity, validate replacement credentials against the same model/dimensions, store only encrypted versioned credential envelopes, and never expose secrets in logs, audit, or UI.

#### Scenario: Same-model credential is rotated
- **WHEN** an authorized administrator supplies a valid replacement credential
- **THEN** later requests use it without changing embedding identity or rebuilding vectors and prior plaintext is not retained

#### Scenario: Rotation targets another model
- **WHEN** replacement validation reveals a different model or dimension
- **THEN** rotation fails without changing the active credential or vector space

### Requirement: Controlled external egress and bounded calls
External embedding calls SHALL use HTTPS, disabled redirects, administrator-controlled egress policy, bounded request/response/rate/concurrency limits, and cancellable timeouts.

#### Scenario: Generic endpoint redirects
- **WHEN** an external provider responds with a redirect to another origin
- **THEN** the adapter does not follow it with credentials and returns a safe provider error

#### Scenario: Provider request is cancelled
- **WHEN** its execution is cancelled or reaches the provider deadline
- **THEN** the adapter aborts the active request and records cancellation without committing partial embeddings

### Requirement: No hidden provider or model fallback
Provider failure, timeout, or unsupported model behavior SHALL NOT cause silent use of another embedding provider, model, dimension, or preprocessing configuration.

#### Scenario: OpenRouter is unavailable
- **WHEN** an OpenRouter-backed tenant's provider request fails
- **THEN** semantic search returns a safe unavailable outcome while exact/metadata/text artifact retrieval remains available and no local-model substitution occurs

### Requirement: Explicit external corpus-egress confirmation
Activation of OpenRouter or generic external providers SHALL require separate explicit administrator confirmation that selected artifact text projections/chunks and semantic query text will leave the deployment, controlled network egress, and current `embedding.configure`. With an existing indexable corpus it SHALL additionally require `memory.read` and every current source-ontology authorization before activation/indexing. An empty-corpus known-input probe requires no corpus access. Activation grants tenant-policy consent for later eligible indexing but no payload-reading capability; revoked sources become ineligible. Version 1 need not provide per-artifact exclusions.

#### Scenario: External activation lacks confirmation
- **WHEN** an administrator attempts to activate an external provider without corpus/query egress confirmation
- **THEN** activation fails before any artifact or query text is transmitted; an existing corpus also fails before activation when memory/source authority is incomplete

### Requirement: OpenRouter identity and fallback controls
OpenRouter/generic adapters SHALL disable fallback routing, restrict routing to approved provider policy, and validate exact returned model identity and dimensions on every response. OpenRouter SHALL enforce an approved `provider.only` routing allowlist with fallbacks disabled and SHALL NOT require a returned provider-identity field absent from its documented embeddings response.

#### Scenario: OpenRouter returns a substitute model
- **WHEN** a response identifies a different model or dimension even if its vector is otherwise valid
- **THEN** the adapter fails closed and writes no vector

#### Scenario: Existing corpus is activated externally without source authority
- **WHEN** an administrator has configuration authority and both egress confirmations but lacks memory or any current source-ontology authorization
- **THEN** activation and corpus indexing fail closed without reading or transmitting artifact text; the known-input probe grants no payload-reading authority

### Requirement: Provider retirement is semantic-only
Retiring or disabling a provider SHALL disable semantic operations while preserving exact, metadata, and authorized text retrieval and non-semantic administration.

#### Scenario: Active provider is retired
- **WHEN** the selected provider no longer serves the pinned model
- **THEN** semantic search reports unavailable/degraded status and no model substitution, migration, or reindexing is triggered
