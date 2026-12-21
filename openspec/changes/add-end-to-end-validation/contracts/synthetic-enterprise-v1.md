# Synthetic Enterprise Contract, Version 1

**Status:** Normative supporting contract for `synthetic-enterprise-validation` and `scale-and-release-validation`; pre-implementation

Kamaru consumes this contract from a separate project/OCI artifact. This document does not implement that project or copy its systems/datasets into Kamaru.

## 1. Artifact and filesystem layout

The artifact reference must include an immutable OCI digest or an equivalently pinned source release with a verified source-archive SHA-256. A moving `latest`, branch, or mutable tag is insufficient.

The packaged contract root contains:

```text
contract/manifest.json
contract/policy/*.json
contract/programs/*.kamaru
contract/expected/*.json
datasets/**/*.ttl
datasets/**/*.nt
datasets/**/*.rdf
```

`manifest.json` validates against `synthetic-enterprise-v1.schema.json`. Every path is a normalized relative POSIX path beneath the contract root. Absolute paths, drive letters, `..`, symlinks escaping the root, duplicate normalized paths, and unlisted external references are rejected. Before parsing any RDF, the harness checks normalized source paths, declared media types, exact source-byte size, and source-byte SHA-256. Canonical triple count and canonical N-Quads digest are checked only after successful parsing and the recorded canonicalization; no pre-parse canonical claim is made.

Service images are digest pinned. Credentials are synthetic and supplied through the test secret store; the manifest carries only `credential_ref` names, never passwords, tokens, provider credentials, or private data.

## 2. Dataset scale identities

A full release artifact contains at least:

- One `baseline` dataset whose canonical RDF graph contains exactly **1,000,000** triples.
- One `stress` dataset whose canonical RDF graph contains exactly **5,000,000** triples.
- Small `fixture` datasets for routine correctness/adversarial runs.

`source_bytes` and `source_sha256` describe the exact packaged source bytes and are verified before parsing. `triple_count` records canonical triple count, not source-line count or pre-canonicalization parser estimates. `sha256` is the lowercase hex digest of exact canonical N-Quads bytes produced by Kamaru's recorded canonicalization version and is verified only afterward. Source RDF may be Turtle, N-Triples, or RDF/XML. Import tests compare the actual canonical digest/count with the manifest.

The `seed` makes synthetic entity/relationship generation and expected answers reproducible. Changing content, seed, generator semantics, or expected answers requires a new `enterprise_version` and matching artifact digest.

## 3. Expected-answer files

Each manifest case references a program fixture and an expected JSON fixture. Expected files use:

```text
{
  "schema_version": 1,
  "kind": "query" | "traversal" | "reasoning" | "inconsistency" | "memory" | "semantic" | "security" | "lifecycle",
  "execution_outcome": "succeeded" | "failed" | "cancelled" | "timed_out",
  "result": versioned_dsl_json_value_or_null,
  "candidate_ids": [expected_entity_or_artifact_id, ...],
  "forbidden_ids": [id_that_must_not_appear, ...],
  "reasoning_outcome": "complete" | "incomplete" | "inconsistent" | null,
  "complete": boolean_or_null,
  "trust": "base" | "model_asserted" | "derived" | "mixed" | null,
  "required_event_types": [audit_event_type, ...],
  "http_error": {"status": http_status_integer, "code": stable_error_code} | null,
  "base_digest_unchanged": boolean
}
```

The expected file's `kind` is required and must exactly match its manifest case. `schema_version` and `kind` are always required; every other expectation is conditional on kind. `http_error` is null unless a security case expects an HTTP rejection instead of an execution outcome. The harness performs this cross-file kind check and validates expected files against the schema's conditional requirements:

| Case kind | Additional required expectations |
| --- | --- |
| `query` / `traversal` | `execution_outcome`, exact `result`, `base_digest_unchanged` |
| `reasoning` / `inconsistency` | `execution_outcome`, `result`, `reasoning_outcome`, `complete`, `trust`, `required_event_types`, `base_digest_unchanged` |
| `memory` | `execution_outcome`, `result`, required exact reference/digest/lineage assertions in the case `input` |
| `semantic` | `execution_outcome`, `candidate_ids`, `forbidden_ids`; scores are checked for format/ranking, not assumed truth |
| `security` | `forbidden_ids` and required denial event, plus either `execution_outcome` or an exact expected `http_error` object; the input documents the request but is not a substitute for that expected outcome |
| `lifecycle` | Expected terminal state in `execution_outcome`, required no-partial-commit assertions in `input`, required terminal event |

Expected IDs use symbolic fixture IDs/IRIs from the manifest/data, not production/customer identifiers or guessed server UUIDs. Setup resolves them through ordinary ontology/DSL/API operations and records the returned UUID/artifact/overlay mappings in the run environment. Expected-answer comparison resolves symbols through those captured mappings. There is no privileged fixture-only read, mutation, reasoning, or memory path. Reviewers independently verify expected answers against ontology semantics. A failing case cannot be fixed by editing the expectation without recording why the prior expectation was wrong.

## 4. Service and account fixtures

Services must include representative CRM and messaging systems and any supporting synthetic dependencies. Each declares its image/digest, private port, HTTP health path, and finite startup health timings. No test requires their public exposure or a live external business service.

Principals declare tenant slugs and synthetic account emails, baseline role-template names, credential references, and optional token scope restrictions. The harness uses these to test delegated authority, custom role copies, explicit allow/deny/default deny, token revocation/expiry, and cross-tenant attempts. It does not reuse production identity or secrets.

Policy fixture files contain explicit whole-ontology allow/deny definitions with stable fixture IDs. They have no priorities, entity/property restrictions, autonomous service identities, or hidden wildcard authority.

## 5. Harness invocation and results

The intended offline command after implementation is:

```sh
KAMARU_SYNTHETIC_ENTERPRISE_IMAGE=<repository>@sha256:<digest> \
  docker compose --profile e2e run --rm e2e
```

The runner accepts explicit suite selections for routine, security, lifecycle, dashboard, baseline, and stress work. Host-side CI may control the real Compose lifecycle for restart/down/up evidence; application and workload containers receive no Docker socket or host Docker-control capability. It never defaults to an unpinned external image. Optional live-provider tests require separate explicit configuration and are not part of the offline result.

Results are written beneath the workspace in `artifacts/e2e/<run_id>/`:

```text
summary.json
junit.xml
environment.json
redacted-diagnostics.log
benchmarks/<suite>/samples.json
benchmarks/<suite>/summary.json
audit/export.ndjson
audit/manifest.json
```

`summary.json` includes contract/run IDs, UTC start/end, overall `passed`/`failed`, and each required suite's actual `passed`/`failed`/`not_run` status. `environment.json` includes hardware, OS/Docker information, all image/tool/model/reasoner versions/digests, dataset/canonical identities, effective limits, and external artifact identity. Logs/results exclude passwords, API tokens, provider credentials, and private data.

The lifecycle suite includes session close/delete/cascades, non-rewriting account erasure, audit archive/retention/capacity behavior, retention of every ready base snapshot and graph index even with only historical audit references, coordinated database/blob backup/restore, health/metrics/log checks, current-authority heartbeat cancellation, and KM-pin upgrades only after published-rule revalidation. The semantic suite includes exact authorized scans, materialized cursor insertion/deletion/revocation/expiry with member-specific non-disclosure and only the accepted aggregate stale/not-stale signal, deterministic chunking/dead letters, supported/unsupported dimensions, explicit external egress, OpenRouter substitution rejection, and provider retirement without fallback. Reasoning evidence includes active/ready/complete graph gating, equal-candidate base-plus-delta versus full merged equivalence/performance selection, and fresh/reuse/incremental comparisons.

A required suite that is `failed` or `not_run` prevents an overall release pass. Stress resource exhaustion is recorded as stress behavior, not silently converted into baseline failure or a successful 5-million-triple claim. Production KM acceptance remains separately gated on all required reasoning checks.

## 6. Benchmark samples

Each raw sample includes suite/case ID, dataset/content identity, snapshot/reasoning/embedding identity where applicable, cold/warm classification, repetition number, concurrency, effective limits, start/end/duration, success/outcome/error, rows/bytes/triples, CPU/memory measurements when available, and cancellation/process-cleanup outcome.

Summary reports include sample count, warm-up count, concurrency, median/p95/p99 where meaningful, min/max, error count, and incomplete/not-run status. Interactive query/traversal and long-running reasoning are separate suites. Numeric production defaults are proposed only after reviewing these results; no predetermined latency or 5-million-triple support claim is implied by the contract.
