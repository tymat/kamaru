## 1. Private versioned overlay model

- [ ] 1.1 Add tenant/account/session/snapshot-bound overlay, immutable version, assertion, current-projection, and lifecycle schemas.
- [ ] 1.2 Implement monotonically versioned append-only assertion/retraction changes, digests, projections, and historical lookup.
- [ ] 1.3 Enforce owner/session/privacy, memory capability, source policy, expiration, and no-sharing constraints in every service.

## 2. Assertion DSL and validation

- [ ] 2.1 Implement inert `rdf_iri`, `rdf_literal`, assertion references, `assert_fact`, `retract_fact`, and bounded `assertions` operations.
- [ ] 2.2 Implement bounded RDF syntax, absolute IRI, language/datatype, predicate-policy, server-scoped `mint_blank()` blank nodes, and conservative schema/structural validation without per-write OWL reasoning.
- [ ] 2.3 Assign runtime provenance and `model_asserted` trust, preserve inert caller source descriptions, and reject trust/ownership/lifecycle override attempts.
- [ ] 2.4 Add malformed RDF, known datatype incompatibility, open-world absence, prompt-like literal, base retraction, and cross-session adversarial tests.

## 3. Concurrency and dependency propagation

- [ ] 3.1 Serialize mutating executions per session while allowing compatible read-only concurrency, enforce exact expected versions and single-writer atomic updates, and return stable `overlay_conflict`/`overlay_cursor_stale` errors as applicable.
- [ ] 3.2 Integrate unique attempt/staging identities, same-attempt provisional overlay visibility for later reads/writes/reasoning, and one fenced terminal commit so versions commit only with current-eligible successful execution and not after failure/cancellation/stale attempts.
- [ ] 3.3 Implement exact overlay-version resolution for reasoning and dependency revision events that mark dependent artifacts stale.
- [ ] 3.4 Add concurrent writers, stale versions, stale workers, retries, crashes, cancellation, retraction history, and trust-lineage tests.

## 4. Verification and handoff

- [ ] 4.1 Document overlay reference/version, reasoning-selection, validation, trust, and invalidation contracts for reasoning and dashboard contributors.
- [ ] 4.2 Record bounded audit events for assertion, retraction, conflict, expiration, validation failure, and cross-scope denial without exposing unrestricted content.
- [ ] 4.3 Run all checks in Docker, audit every scenario, and strictly validate this change without adding shared overlays or base-ontology mutation.
