## Context

Kamaru accepts RDF-compatible ontologies but owns its internal representation and snapshot lifecycle. The first storage backend is local immutable files plus PostgreSQL indexes. Authorization and public APIs are supplied by separate changes.

## Goals / Non-Goals

**Goals:**

- Define bounded RDF ingestion, canonical immutable payloads, and stable content digests.
- Provide versioned snapshot metadata and PostgreSQL graph indexes.
- Define explicit/default snapshot selection and immutable session pinning.
- Export exact snapshots and retain reproducible import diagnostics.

**Non-Goals:**

- Base-ontology mutation, external triplestore source of truth, or S3 storage.
- Inference materialization, which belongs to `add-km-reasoning`, SPARQL, or public ontology query endpoints.
- Authorization policy, dashboard UI, or reasoning.
- Arbitrarily large streaming imports without configured resource limits.

## Decisions

### 1. Separate ontologies, snapshots, and content blobs

An `ontologies` record has a tenant-scoped UUID, unique tenant-local name, lifecycle status, and selected default snapshot reference. An `ontology_snapshots` record has a distinct server-generated random UUID per import, tenant and ontology UUIDs, monotonically increasing per-ontology version, content-derived SHA-256, canonical media type `application/n-quads`, byte size, triple count, parser and canonicalization versions, import status, timestamps, and structured validation summary.

Every accepted import creates a new snapshot record and version, even if its content digest equals an earlier import. Content blobs are addressed by tenant and SHA-256 and may be deduplicated; snapshot records are never deduplicated or mutated into another version. Snapshot identity and content digest are both included in downstream provenance.

Only `ready` snapshots are selectable. Status transitions are `uploading -> processing -> ready` or `failed`; failed snapshots retain diagnostics but never become defaults. Cancellation during ingestion leaves no ready snapshot. Published ready snapshots cannot change payload, graph membership, digest, or version.

### 2. Support a bounded initial RDF interchange subset

Accept RDF input in Turtle (`.ttl`, `text/turtle`), N-Triples (`application/n-triples`), and RDF/XML (`application/rdf+xml`). Reject external entity expansion, external schema retrieval, network access, reader macros that execute code, and unsafe object deserialization. Input byte size, parsed triple count, term size, IRI/blank-node/literal validity, parser CPU/memory, and processing wall time have system-governed limits.

Parse into a Kamaru RDF-term representation: IRIs, typed/language/plain literals with lexical value, and blank nodes. Do not coerce numeric literal values into DSL numbers or resolve IRIs using ambient network access. Unsupported or malformed RDF produces a stable structured import error.

Canonicalize as a deterministic RDF dataset using the pinned W3C RDF Dataset Canonicalization implementation, serialize as canonical N-Quads, and calculate SHA-256 over exact canonical UTF-8 bytes. The canonicalization identifier and implementation version are recorded. Equal semantic graphs receive equal content digests even when harmless serialization or blank-node labels differ; each import still receives a distinct snapshot UUID. The original uploaded bytes are not required for post-parse reproducibility and may be discarded after canonical success, subject to raw-upload preflight/audit policy.

### 3. Store immutable files through a narrow backend contract

`Kamaru.SnapshotStore` provides staged write, checksum verification, atomic publish, streamed read, size, and delete-if-unreferenced operations. The initial backend writes beneath a configured local root using opaque generated staging names, restrictive permissions, and a final tenant/digest path derived from validated identifiers. Callers cannot provide paths or traverse outside the root.

A file is published before its database snapshot can become ready. A failed database commit removes unreferenced staged or published blobs. Deleting a content blob requires a database check that no retained snapshot references it. No RDF string is passed to a shell or external reasoner by this change.

### 4. Index explicit graph data in PostgreSQL

Normalize RDF terms to versioned deterministic binary encodings and SHA-256 term identifiers. Store reusable term rows within a tenant and per-snapshot triple rows with tenant, snapshot, subject, predicate, and object identifiers. Composite keys include tenant and snapshot. Blank-node identifiers receive snapshot-local internal identifiers so they cannot accidentally join across snapshots.

Provide Kamaru-managed PostgreSQL B-tree indexes ordered for subject/predicate/object, predicate/object/subject, and object/predicate/subject lookup, plus ontology/default/status indexes. The implementation may use benchmarked composite indexes that cover those access paths, but must record actual plans at baseline scale. Do not materialize inferred triples in base snapshot tables.

`Kamaru.Graph.Reader` accepts tenant context, ready snapshot UUID, bounded pattern, optional cursor, and explicit row/depth/time limits. Its initial internal patterns are term lookup, bounded triple-pattern match with exact known terms, outgoing neighbors, incoming neighbors, and class/parent lookups. Results use stable deterministic ordering and opaque snapshot/version-bound keyset cursors; offset pagination is not used for deep traversal. Readers return structured data or artifact values, not executable DSL source.

### 5. Pin sessions at creation

A snapshot-selection function accepts a tenant and either an explicit ready snapshot UUID or an ontology UUID with `use_default: true`. Explicit selection never silently substitutes a default. Default selection resolves the ontology's current ready default once. The execution API stores the resolved snapshot UUID immutably on every new session; resuming a session cannot switch snapshots.

The snapshot service centrally authorizes every default change using `ontologies.default.manage`, matching whole-ontology policy, and an expected current ontology version; dashboard, administration API, and CLI must call this service rather than implement separate checks. `ontologies.read` alone is insufficient. Changing an ontology default affects only subsequently created sessions. Importing a new snapshot never automatically changes the default. A failed or non-ready snapshot cannot become a default. Cross-tenant selection fails with the same non-disclosing outcome as an unknown resource at the authorized entry point.

### 6. Export and retain exact evidence

Authorized callers can stream canonical N-Quads for an exact ready snapshot and verify the advertised digest and size. Export is read-only and cannot trigger re-reasoning. Version 1 retains every ready base-snapshot record, canonical payload reference, and PostgreSQL graph index; it has no automatic ready-snapshot retirement or manual deletion operation. Active sessions, reasoning contexts, and durable artifacts therefore continue to reference retained base snapshots, but historical audit references alone do not retain derived artifacts or memory payloads. Those derived/memory lifecycles and verified archives are owned separately. A bounded sweeper is limited to unreferenced staging and confirmed crash-orphaned published blobs; it never reclaims a ready snapshot or its indexes.

## Risks / Trade-offs

- **Canonicalization and indexing can be expensive** → Keep ingestion isolated and bounded, and benchmark at 1 million and 5 million triples.
- **PostgreSQL term storage may duplicate literals** → Tenant-local deduplication and measured indexes are preferable to premature distributed storage.
- **RDF/XML has parser attack surface** → Disable external entities and retrieval and use reviewed parser settings with adversarial tests.
- **Content deduplication complicates cleanup** → Separate immutable snapshot versions from reference-counted blobs without reclaiming any blob still referenced by a retained ready snapshot.
- **Ready-snapshot storage grows monotonically** → Accept this ratified version 1 tradeoff and include every retained ready payload/index in capacity, backup, and restore planning; retirement requires a later architecture change.
- **Default selection could cause non-reproducible work** → Resolve once and pin it on session creation.

## Migration Plan

New ontology, snapshot, term, graph, and default-selection migrations use the persistence foundation. Future storage backends must preserve the same immutable snapshot and digest contracts.

## Open Questions

Initial candidates are pinned `RDF.ex` and `RDF-XML.ex` releases, including their RDF Dataset Canonicalization support. An early acceptance spike runs applicable W3C RDF/XML and RDFC-1.0 suites, documented-limitation fixtures, XXE/entity-expansion and malformed-input security cases, cancellation/resource ceilings, and 1M/5M-scale imports. A Kamaru-native parser/canonicalizer or maintained fork is contingency only after a demonstrated required standards/security defect or unresolvable measured bottleneck; it is not an initial deliverable. Concrete index layout and ingestion limits require benchmark evidence.
