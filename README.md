# Kamaru

**Applets for ontology systems.**

Kamaru is an open-source, server-side Code Mode runtime for ontology-driven applications. A model orchestrator submits programs written in a purpose-built ontology DSL; Kamaru validates and executes them under explicit delegated authority, keeps intermediate work in server-side memory, and returns only shaped results and artifact references.

> **Project status:** Kamaru is in the pre-implementation design stage. This repository currently contains project and design documentation. The capabilities below describe initial release goals, not functionality that is already available.

## Why Kamaru?

- **Token-efficient orchestration:** Execute queries, bounded control flow, traversal, reasoning, filtering, and aggregation without returning every intermediate result to the model.
- **Ontology-native access:** Use customizable RDF-compatible ontologies, administrator-published access patterns, and versioned reasoning rules.
- **Enforceable security:** Run a restricted DSL rather than general-purpose JavaScript or Lua, with default-deny authorization and bounded execution.
- **Cross-turn memory:** Retain durable artifacts and session-private assertion overlays with provenance, metadata filters, and natural-language semantic retrieval.
- **Auditable reasoning:** Tie every result to an immutable ontology snapshot, reasoning context, policy version, and machine-readable audit record.
- **Model-agnostic self-hosting:** Connect any orchestrator through an open HTTP/JSON API, use local embedding models offline, or configure an external provider such as OpenRouter.

## Initial release goals

- Read-only ontology query, access-controlled retrieval, traversal, and reasoning
- Class inheritance, relationship inference, DL-safe custom rules, and OWL 2 DL reasoning
- Immutable, versioned ontology snapshots managed by Kamaru
- Durable cross-turn execution artifacts and session-private assertion overlays
- Whole-ontology authorization with explicit allow and deny rules
- User-defined roles, scoped API tokens, and delegated orchestrator authority
- Structured audit evidence suitable for later LLM-assisted investigation
- An administrative dashboard for access, snapshots, definitions, provider configuration, executions, artifacts, and audit records
- A scriptable CLI for validating, planning, applying, and resuming versioned ontology, policy, access-pattern, and reasoning-rule deployments

The base ontology remains read-only. Model-generated assertions are isolated in explicit session overlays and never silently become trusted ontology facts.

## Architecture overview

The ratified, frozen baseline is documented in the [architecture document](docs/ARCHITECTURE.md). The complete initial OpenSpec set and its dependency waves are indexed in the [implementation plan](openspec/IMPLEMENTATION_PLAN.md); all implementation tasks remain planned rather than completed.

```mermaid
flowchart TD
    Orchestrator["Model orchestrator"]
    Validation["Authentication, authorization,<br/>DSL parsing, and validation"]
    Runtime["Native Elixir interpreter and<br/>execution coordinator on the BEAM"]
    PostgreSQL["PostgreSQL indexes<br/>and metadata"]
    RDF["Immutable RDF files<br/>managed by Kamaru"]
    KM["KM reasoner process<br/>(external binary)"]
    Memory["Durable artifact memory<br/>and semantic retrieval"]
    Audit["Structured audit and<br/>provenance records"]

    Orchestrator -->|"Versioned HTTP/JSON API"| Validation
    Validation --> Runtime
    Runtime --> PostgreSQL
    Runtime --> RDF
    Runtime --> KM
    Runtime --> Memory
    PostgreSQL --> Audit
    RDF --> Audit
    KM --> Audit
    Memory --> Audit
```

### Initial technical decisions

| Area | Direction |
| --- | --- |
| Runtime | Native Elixir on the BEAM; no V8, JavaScript, or embedded Lua |
| DSL | Parsed AST with explicit capabilities, named values, `if`, and bounded `foreach`; no `while`, recursion, or model-defined functions initially |
| Ontology interchange | RDF-compatible import and export with a Kamaru-controlled internal representation |
| Snapshot storage | PostgreSQL metadata and indexes plus immutable local snapshot files; an S3-compatible backend may follow later |
| Reasoning | Kobayashi-MaRust (KM) as an external process; DL-safe custom rules and single-invocation reasoning composition |
| Reasoner validation | W3C conformance cases, synthetic-enterprise tests, and differential testing with Konclude outside production |
| API | Explicit sessions, asynchronous executions, polling, cancellation, and idempotent submission |
| Administration CLI | Containerized native Elixir CLI, versioned JSON deployment bundles, reviewed plans, stable JSON output/exit codes, and idempotent resume through `/api/v1/admin` |
| Memory | Versioned serializable artifacts, provenance, metadata retrieval, and tenant-scoped semantic indexes |
| Embedding configuration | Local or external providers selected per tenant; provider and model are fixed after initial configuration until migration support is added |
| Authorization | Delegated authority, explicit deny over allow, and default denial when no rule matches |
| Isolation | Tenant-scoped data access, PostgreSQL row-level security, bounded BEAM executions, and restricted reasoner subprocesses |

## Development

There is no runnable Kamaru release yet. Toolchain versions, setup instructions, and development commands will be added with the executable project scaffold.

All development, builds, services, and tests will run inside Docker containers. Contributors will not need to install Elixir, Erlang, PostgreSQL, reasoners, or other project dependencies directly on their workstation.

The initial benchmark target is a 1-million-triple ontology snapshot, with stress testing toward 5 million triples. Final performance targets will be established using a separate synthetic-enterprise environment and reported with their datasets, hardware, and test methodology.

## Contributing

Contributions are welcome. Read the [contributor guide](CONTRIBUTING.md) for the development workflow, architecture guardrails, review requirements, and rules for agentic coding.

Behavioral changes should go through the repository's configured OpenSpec workflow before implementation. Documentation fixes and other non-behavioral corrections may be submitted directly.

## Security

Kamaru is not yet production-hardened. Do not use the current design-stage repository with sensitive production data.

Report suspected vulnerabilities privately through the repository host's private vulnerability-reporting mechanism or directly to the maintainers. Please do not open a public issue containing an exploitable vulnerability.

## License

Kamaru is licensed under the [Apache License, Version 2.0](LICENSE).
