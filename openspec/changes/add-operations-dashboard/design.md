## Context

Execution, artifact, audit, and semantic-memory services expose operational contracts. The dashboard makes them usable without revealing intermediate bindings, secrets, deleted payloads, or unauthorized metadata. It uses bounded polling rather than introducing a public streaming API.

## Goals / Non-Goals

**Goals:**

- Inspect/cancel executions, explicitly close/delete sessions, and inspect session-scoped artifact metadata.
- Inspect/filter/export structured audit evidence with integrity results.
- Configure one embedding identity and rotate credentials safely.

**Non-Goals:**

- Visual graph exploration, model-prompt inspection, or LLM audit interpretation.
- Arbitrary artifact payload browsing beyond specified metadata, or restoration of deleted artifacts.
- Provider/model migration, reindexing, or configuration override.
- Public execution-event streaming or cross-tenant operations.

## Decisions

### 1. Provide bounded execution and session inspection

Under `/t/:tenant_slug/operations`, execution lists require `executions.read` and source-ontology authorization. Filters support execution/session/account, state, ontology/snapshot, and time range with keyset pages. Detail views show session/snapshot, state, submitted/start/end times, safe structured error, effective limits, resource metadata, shaped final result when authorized, artifact references, and audit link when `audit.read` is also present. Execution-local bindings, source secrets, stacktraces, and host paths are never shown.

Cancellation buttons require `executions.cancel`, show the execution's current state, and use the execution service directly. The UI returns to polling for the actual terminal state rather than displaying immediate success. Disable duplicate cancellation requests but rely on service state guards. Lists/details use bounded periodic refresh and stop polling for terminal/absent pages.

Session views show exact snapshot, owning account, creation/activity, lifecycle status/version, configured optional TTL/idle expiry, bounded execution references, and artifact counts. Close/delete controls call the existing lifecycle service with central ownership, expected lifecycle version, and explicit impact confirmation. Close requires `executions.cancel`; delete additionally requires `memory.delete`; any cross-account operation additionally requires `accounts.manage` and every source policy. Exact last-action replay and same-state current-version behavior follow the execution contract; other stale versions require refreshed review. Close prevents new work and requests cancellation; delete also tombstones the session and schedules bounded cascading cleanup of artifacts, overlays, vectors, staged files, and queued work. Tombstones remain inspectable without deleted payloads, audit history is not rewritten, and expiry uses the same service rather than surprise quota-driven eviction. Cross-session artifact expansion is not provided. Cancellation/revocation actions use the same delegated-authority audit events as API calls.

### 2. Expose artifact provenance and explicit deletion, not unrestricted memory browsing

Artifact lists require `memory.read` and authorized session/source scope. Filters support artifact kind, trust, state, source execution, snapshot, and time range. Detail views show opaque reference, schema/kind, digest/size, owner/session, creation/expiration, source snapshots, reasoning context, trust, lifecycle state/reason, and typed lineage. The UI does not offer graph visualization, arbitrary payload execution, or deleted/expired payload downloads.

Deletion requires `memory.delete`, current artifact authorization, expected lifecycle version, and a confirmation displaying artifact ID/kind/size/dependent impact. Success means a tombstone/lifecycle change, not erasure of original audit evidence. Subsequent views show deleted state without a payload action. Concurrent version conflicts refresh metadata and require deliberate review rather than automatic forced deletion.

### 3. Provide structured audit inspection and safe export

Audit pages require `audit.read`. Filters include event type, outcome, account, execution/session, ontology/snapshot, and inclusive UTC range. Event details render the versioned JSON envelope and typed details with collapsible fields, preserving digests, policy versions, reasoner/outcome, lineage, external-call metadata, and resource usage. Sensitive or unknown fields remain escaped text and are never executed as markup.

A chain-verification action invokes the audit verifier for a bounded tenant range and reports verified range/count or first mismatch without claiming external anchoring. Export requires `audit.export`; the form confirms filters/range and streams or downloads NDJSON plus its manifest through the existing export service. Generated downloads have bounded retention and tenant-authorized access. Read-only audit operations status includes current chain-head/verification summary, archive/checkpoint identities and verification state, configured retention, and capacity alerts; retention never automatically deletes evidence to admit work. No LLM interpretation button, archive-verification bypass, or editable evidence field is present.

### 4. Make embedding configuration explicitly one-time

Embedding display requires `embedding.read`; setup/rotation screens require both `embedding.read` and `embedding.configure` because they also display current identity/status. Before activation, a form selects local, OpenRouter, or generic HTTP, exact model/revision fields, dimensions/defaults, and write-only credential/endpoint fields. The local-model benchmark candidate may prefill `BAAI/bge-small-en-v1.5`, 384 dimensions, L2 normalization, and cosine distance, but the UI must label it a candidate until acceptance measurements select and pin the actual default. The review screen explains that provider/model cannot change after activation. OpenRouter and generic external activation additionally require separate explicit confirmation that selected artifact text projections/chunks and semantic query text will leave the deployment; no external call occurs before both confirmations and egress policy pass. With an existing corpus, the provider service also requires `memory.read` and every current source authorization before activation/indexing; an empty-corpus known-input probe needs no corpus access. Activation grants tenant-policy consent for later eligible indexing, never a payload-reading capability.

Activation runs the provider service's bounded probe and shows pending/active/failed plus indexing progress. After activation, identity fields are read-only and no migration/reindex button exists. Credential rotation exposes only a new write-only credential, preserves model identity, and reports validation outcome without revealing old/new secrets. Generic endpoint fields use the provider's HTTPS/egress validation; rejected redirects or identity mismatches leave the existing configuration intact.

### 5. Reuse authorization, errors, and evidence everywhere

Every LiveView declares required capabilities, every mutation rechecks them, and resource identifiers are resolved through tenant-safe services. Screens show only authorized audit links and downloads. Flash messages use safe stable errors; raw provider responses, RDF content, artifact strings, and audit details are escaped. Async operations have accessible status and cancellation feedback.

Tests cover direct event forgery, cross-tenant IDs, authorization changes while mounted, cancellation races, session close/delete conflicts and cascade/tombstone behavior, stale deletion, audit export permission, archive/checkpoint/retention/capacity status, chain mismatch display, candidate/default labeling, explicit external egress confirmation, one-time configuration locking, credential non-disclosure, provider failure/retirement, CSRF, and keyboard/accessibility behavior.

## Risks / Trade-offs

- **Operational metadata can expose sensitive activity** → Apply source/audit/memory permissions independently and avoid unrestricted payload browsing.
- **Polling increases load** → Bound page sizes/refresh, stop on terminal states, and do not add public streaming incidentally.
- **One-time provider setup can be irreversible operationally** → Review exact identity and validate before activation; do not offer deletion as a migration workaround.
- **Audit integrity may be overinterpreted** → Display the actual verification boundary and manifest result, not a compliance claim.

## Migration Plan

Register operational LiveViews after their services are implemented. No new operational source-of-truth tables are needed beyond existing export artifacts and transient web state.

## Open Questions

No behavioral questions remain. Refresh intervals, page sizes, download retention, and presentation details are bounded configuration and accessibility decisions.
