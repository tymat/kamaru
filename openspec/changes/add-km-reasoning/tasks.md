## 1. DL-safe rule definitions

- [ ] 1.1 Implement the exact pinned `rule`/`when`/`then`/`fact`/`named` grammar, data-only AST, source locations, named-individual/O-guard and ground-literal rules, and immutable envelopes.
- [ ] 1.2 Implement conservative DL-safety validation, constant predicate/RDF checks, unsupported-construct rejection, and publication authorization/audit.
- [ ] 1.3 Add fixtures for valid rules, missing O-guards, unbound/literal variables, ground data-property literals, KM-native recursion/fixpoint and explicit-plus-derived matching, unsupported constructs, and host escapes; reject all omitted/approximated atoms.

## 2. Immutable reasoning contexts and adapter

- [ ] 2.1 Implement exact snapshot/overlay/rule/semantics selection and canonical versioned reasoning manifests with configuration/resource identities and digests.
- [ ] 2.2 Pin a KM release, document its actual interchange/certificate/profile support, and implement validated deterministic translation without dropping unsupported constructs.
- [ ] 2.3 Implement `Kamaru.Reasoner` and the KM adapter with bounded input/output, strict result/context/schema/certificate validation, per-call complete/incomplete/inconsistent outcomes, and execution failure/cancellation/timeout mapping.
- [ ] 2.4 Implement `reason(options)` with `reasoning.execute`, source authorization, cumulative limits, and audit/provider lifecycle integration.

## 3. Process isolation and derived artifacts

- [ ] 3.1 Implement the unprivileged KM worker/process runner with private assigned paths, read-only base, no external route/secrets/Docker socket, and OS/container CPU/memory/process/file/time ceilings.
- [ ] 3.2 Coordinate cancellation/timeout with whole-process-group termination, child reaping, private-file cleanup, and stale-fence rejection.
- [ ] 3.3 Implement normalized finite derived-RDF materialization, separate raw/checker evidence, derived graph/index readiness, deterministic deduplicated logical reads, retention/invalidation/GC, and active-ready-complete-only selection.
- [ ] 3.4 Test process/file/network escape attempts, malformed/oversized output, wrong contexts, unsupported input, inconsistency, incompleteness, and no base-graph mutation.

## 4. Conformance and release gate

- [ ] 4.1 Add applicable W3C class/property/relationship/OWL tests and KM certificate checks with recorded versions and actual results.
- [ ] 4.2 Add normalized test-only KM/Konclude differential comparisons, disagreement investigation fixtures, and minimized regression ontologies without a JVM.
- [ ] 4.3 Integrate synthetic-enterprise expected-answer reasoning fixtures and document any unsupported required-scope behavior as a release blocker.
- [ ] 4.4 Run all checks in Docker, audit every scenario, strictly validate the change, and enable production KM only when the required acceptance evidence passes.

## 5. Acceptance spikes and materialization benchmarks

- [ ] 5.1 Before dependent implementation, pin and build exact KM/checker source/releases and run real O-guarded rules, literals/datatypes, recursion, certificate, round-trip, concurrency, sandbox, cancellation, W3C, distribution-compliance, and 1M/5M acceptance tests.
- [ ] 5.2 Benchmark fresh reasoning, exact complete-context reuse, and retained/incremental sessions separately; prove equivalence and create only new authorized session-local artifacts on reuse.
- [ ] 5.3 Benchmark base-plus-delta versus full merged materialization at representative closure sizes for unified query/traversal correctness, latency, memory, and storage.
- [ ] 5.4 Keep Konclude test-only for mutually supported OWL comparisons, use expected answers/a bounded independent oracle for rules, and optionally spike OxidOWL only as non-authoritative test tooling; record licenses/notices/corresponding-source materials and do not fork preemptively.
