## Why

Kamaru must support class/property inheritance, relationship inference, DL-safe custom rules, and OWL 2 DL reasoning with reproducible evidence. This change integrates KM as a restricted external native process and validates it against conformance and differential tests.

## What Changes

- Add immutable administrator-published DL-safe rule definitions and validation.
- Construct one immutable reasoning context from exact snapshot, overlay versions, rules, semantics, and configuration.
- Invoke pinned KM in an isolated unprivileged subprocess with bounded input/output and resource limits.
- Return explicit complete, incomplete, inconsistent, failed, cancelled, or timed-out outcomes and durable derived artifacts.
- Add W3C, KM certificate, Konclude differential, cancellation, isolation, and regression tests without a JVM.

## Capabilities

### New Capabilities

- `dl-safe-rule-definitions`: Administrator-published, immutable, statically validated DL-safe custom reasoning rules.
- `km-reasoning`: Bounded single-invocation KM reasoning, explicit outcomes, provenance, and derived graph artifacts.

### Modified Capabilities

None. Konclude remains test-only and no recursive cross-engine composition is introduced.

## Impact

Adds rule schemas, KM adapter/process sandbox, reasoning-context serialization, derived-artifact producers, conformance/differential harnesses, migrations, and tests. Depends on `add-assertion-overlays`, `add-artifact-memory`, `add-ontology-access`, `add-execution-api`, and `add-structured-audit`. Production adoption remains conditional on passing these requirements.
