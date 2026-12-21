## Why

Kamaru needs a reproducible, workstation-isolated development environment and an executable vertical slice of its restricted DSL before ontology, reasoning, persistence, and API integrations are added. This establishes the safety and execution semantics that later changes must build on without installing project dependencies on contributor machines.

## What Changes

- Add Dockerfiles and Docker Compose configuration for the Elixir development environment, PostgreSQL, KM, and test-only Konclude tooling, with pinned dependencies and containerized build/test commands.
- Create a minimal Elixir OTP application scaffold with supervision, configuration, formatting, and test conventions.
- Introduce the initial textual DSL grammar and Kamaru-controlled AST for literals, named values, expressions, `if`, bounded `foreach`, and `return`.
- Add static validation for unsupported syntax, unknown variables and operations, invalid scopes, and iteration-limit violations.
- Add a native Elixir interpreter for pure DSL programs with structured results and errors, evaluation budgets, bounded iteration, and cooperative cancellation.
- Add executable tests for parsing, validation, evaluation, failure behavior, resource limits, and cancellation.
- Defer RDF storage, ontology operations, KM invocation, durable memory, semantic retrieval, authentication, HTTP APIs, and dashboard functionality to subsequent changes.

## Capabilities

### New Capabilities

- `containerized-development`: Reproducible Docker-based development and test environments that isolate project toolchains and services from the host workstation.
- `dsl-programs`: Parsing and static validation of the initial restricted textual DSL into a versioned, Kamaru-controlled AST.
- `bounded-dsl-execution`: Native Elixir evaluation of validated pure DSL programs with named values, bounded control flow, structured outcomes, execution limits, and cancellation.

### Modified Capabilities

None. This change introduces the first capability specifications.

## Impact

- Adds the initial Mix project, Dockerfile and Compose configuration, container tooling configuration, DSL modules, and tests.
- Introduces pinned Elixir/Erlang, PostgreSQL, KM, Konclude, and Elixir library dependencies inside containers only.
- Establishes the AST, validation, interpreter, error, and execution-context boundaries used by later ontology and API changes.
- Does not expose a production API, persist ontology data, invoke external reasoners, or implement dashboard behavior in this change.
