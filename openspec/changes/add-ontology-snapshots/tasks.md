## 1. RDF and canonical snapshot model

- [ ] 1.1 Before dependent ingestion implementation, run the pinned RDF.ex/RDF-XML.ex acceptance spike covering applicable W3C suites, documented limitations, XML entity/XXE and adversarial canonicalization behavior, security/resource ceilings, and 1M/5M-scale evidence; record pass/fail/not-run results without a preemptive parser fork.
- [ ] 1.2 Implement bounded Turtle, N-Triples, and RDF/XML ingestion with external resolution and unsafe parser behavior disabled.
- [ ] 1.3 Implement deterministic RDF dataset canonicalization, canonical N-Quads serialization, and SHA-256 content identities with recorded algorithm versions.
- [ ] 1.4 Implement ontology, immutable snapshot-version, status, digest, and diagnostic schemas and services.

## 2. Immutable payload storage

- [ ] 2.1 Implement the local snapshot-store adapter with staged writes, validated tenant/digest paths, restrictive permissions, checksum verification, and atomic publication.
- [ ] 2.2 Coordinate ingestion status, graph-index completion, payload publication, cancellation, and bounded orphan sweeping of unreferenced staging/crash-orphaned blobs without partial ready snapshots.
- [ ] 2.3 Implement exact streamed canonical export and tests proving every ready base-snapshot record, payload reference, and graph index survives cleanup even when only historical audit references remain; distinguish active pins for separately owned derived/memory payloads from audit-only references and archive-backed reproducibility.
- [ ] 2.4 Test malformed/adversarial RDF, all resource limits, equivalent graph identities, distinct content, traversal paths, checksums, cancellation, and export integrity.

## 3. PostgreSQL graph indexes

- [ ] 3.1 Implement versioned deterministic RDF-term encoding, tenant-local term records, snapshot-local blank nodes, and explicit-triple records.
- [ ] 3.2 Add benchmarked subject-, predicate-, and object-led indexes and transactional completeness checks before ready publication.
- [ ] 3.3 Implement bounded internal graph-reader patterns, deterministic ordering, and tenant/snapshot/pattern-bound keyset cursors.
- [ ] 3.4 Add graph correctness, literal fidelity, inference exclusion, row/time limits, cursor, interruption, and triple-count tests.

## 4. Selection contracts and handoff

- [ ] 4.1 Implement explicit/default snapshot resolution, immutable session-pinning value contracts, and centralized default mutation with `ontologies.default.manage`, matching policy, expected ontology version, ready-state validation, new-session-only effects, and read-only denial tests.
- [ ] 4.2 Document snapshot, graph reader, storage, retention, and selection contracts for execution, ontology-access, memory, reasoning, and dashboard contributors.
- [ ] 4.3 Add 1-million-triple indexing/query-plan measurements and a documented stress path toward 5 million without asserting untested performance.
- [ ] 4.4 Run all checks in Docker, audit every scenario, and strictly validate the change without adding public APIs or reasoning.
