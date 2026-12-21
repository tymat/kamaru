## Why

The complete runtime needs reproducible proof that independently implemented capabilities work together at realistic scale. A versioned contract with a separate Dockerized synthetic enterprise enables end-to-end, security, lifecycle, reasoning, and benchmark validation without putting customer data or that project inside Kamaru.

## What Changes

- Define the versioned interface to the separate synthetic-enterprise CRM, messaging, data, and expected-answer fixtures.
- Add Docker-based end-to-end workflows spanning administration, API execution, ontology access, reasoning, memory, semantic retrieval, audit, and restart recovery.
- Add adversarial tenant/authority, poisoning, cancellation, quota, failure, and cleanup verification.
- Add reproducible 1-million-triple baseline and 5-million-triple stress benchmark harnesses with documented measurements.
- Make KM acceptance and initial-release validation evidence explicit, without claiming unmeasured performance or compliance.

## Capabilities

### New Capabilities

- `synthetic-enterprise-validation`: Versioned external synthetic-system contract and complete Dockerized user/operator workflows.
- `scale-and-release-validation`: Reproducible scale benchmarks, security/lifecycle checks, and evidence-based release gates.

### Modified Capabilities

None. The synthetic enterprise remains a separate project and is not constructed as a Kamaru runtime feature.

## Impact

Adds Compose test profiles, harness code, small public fixtures, result schemas, benchmark reports, and CI/documentation integration. Depends on all runtime, dashboard, and administration CLI changes; consumes an externally versioned synthetic-enterprise artifact rather than introducing its implementation here.
