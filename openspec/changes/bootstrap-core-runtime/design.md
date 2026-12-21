## Context

Kamaru currently contains architecture and project documentation but no executable code. The first implementation must establish a reproducible Docker-only development environment and a narrow vertical slice of the native Elixir DSL runtime.

This change intentionally exercises pure computation only. It establishes language, validation, execution, error, limit, and cancellation contracts without introducing RDF storage, ontology adapters, external reasoning, durable memory, authentication, HTTP APIs, or dashboard behavior.

## Goals / Non-Goals

**Goals:**

- Run all project tools, dependencies, builds, and tests inside Docker containers.
- Provide repeatable Compose commands for development, tests, PostgreSQL, and OpenSpec.
- Create a minimal supervised Mix application at the repository root.
- Parse a small textual DSL into a versioned Kamaru AST.
- Separate parsing, static validation, and bounded evaluation.
- Support deterministic pure expressions, named values, lazy `if`, ordered bounded `foreach`, and final `return`.
- Return structured errors with stable codes and source locations where available.
- Enforce caller-supplied source, nesting, step, and iteration limits and cooperative cancellation.

**Non-Goals:**

- RDF parsing, PostgreSQL application schemas, Ecto integration, or ontology indexes
- KM or Konclude invocation by application code
- Durable artifacts, assertion overlays, or semantic memory
- Authentication, authorization, HTTP APIs, or asynchronous public jobs
- Phoenix, LiveView, dashboard, or frontend dependencies
- General-purpose functions, recursion, `while`, mutation, exceptions, imports, or host evaluation
- Production release packaging and deployment

## Decisions

### 1. Use one Mix OTP application at the repository root

Create a single supervised application named `kamaru`. An umbrella is unnecessary before independently deployable applications exist. Phoenix and Ecto are deferred until HTTP and persistence changes require them.

The initial supervision tree contains only runtime services needed by the scaffold. Parsing and evaluation remain plain functional modules so they can be tested without global state.

### 2. Make Docker the only supported development toolchain

Use a Dockerfile with explicit development/test targets and a `compose.yaml` with:

- An `app` service based on a pinned Elixir/Erlang image, with pinned KM and test-only Konclude tools installed for later integration and conformance work
- A `postgres` service based on a pinned PostgreSQL image that includes the vector extension, with health checks and a named development volume
- An `openspec` service based on pinned Node tooling and `@fission-ai/openspec@1.2.0`, matching the repository's generated integrations

Node is used only for OpenSpec tooling, never for Kamaru's DSL or runtime. Konclude is present only in development/test tooling and is not called by the application.

Base images, external tool versions, and Elixir dependencies are pinned. Downloaded binaries must have verified SHA-256 checksums. Dependency and build caches use container volumes rather than host package installations. PostgreSQL is private to the Compose network by default.

### 3. Use a small expression-based textual grammar

The initial DSL uses `let` statements and a mandatory final `return`. Conditionals and iterations are expressions:

```text
let values = [1, 2, 3];
let result = if empty(values) then
  []
else
  foreach value in values do value * 2 end
end;
return result;
```

This example returns `[2, 4, 6]`.

Initial values are `null`, booleans, signed 64-bit integers, UTF-8 strings, lists, and string-keyed maps. Floating-point numbers, arbitrary-precision integers, and custom object types are excluded. The map key `$kamaru` is reserved for server-produced versioned value tags and is rejected in source/caller data maps so typed references cannot be forged. Exact lexical, grammar, precedence, and external scalar-value rules are fixed in `contracts/dsl-core-v1.md`.

Initial expressions include:

- Literals and variable references
- `if condition then value else value end`
- `foreach name in list do expression end`
- Pure calls to `length` and `empty` for lists and string-keyed maps
- Unary `not` and signed 64-bit integer negation
- Boolean `and` and `or`, structural equality, integer comparisons, and integer `+`, `-`, and `*`

`and`, `or`, and `if` use lazy evaluation. There is no truthiness: conditions and boolean operators require booleans. `foreach` accepts only lists and preserves input order. It collects each iteration's expression result into a new list. Integer tokens are unsigned magnitudes and unary minus is syntax. The magnitude `9223372036854775808` is valid only as the direct operand of unary minus; all other literals and arithmetic results outside the signed 64-bit range are rejected rather than allocated as arbitrary-precision values. Every top-level `let` and `return` ends with a semicolon. Newlines and comments are whitespace and never terminate statements.

A program contains zero or more `let` statements followed by one final `return`. There are no block statements or assignments. Loop variables are lexically scoped to the loop body, and shadowing is rejected to keep model-generated programs unambiguous.

### 4. Separate parser, validator, and executor

Use these boundaries:

- `Kamaru.DSL.Parser`: UTF-8 source to a versioned AST with source locations
- `Kamaru.DSL.Validator`: AST structure, scopes, calls, duplicate names, and nesting validation
- `Kamaru.DSL.Executor`: deterministic evaluation with limits and cancellation
- `Kamaru.DSL.Error`: structured errors with phase, stable code, message, location, and details
- `Kamaru.DSL.Limits`: explicit positive resource limits

NimbleParsec is the initial parser dependency. Its compile-time grammar is easier to inspect and test than dynamic evaluation or hand-built executable forms. The AST contains data only and never anonymous functions or executable host terms.

### 5. Require explicit limits in the core API

The initial internal execution entry point requires a `Limits` value containing:

- `max_source_bytes`
- `max_nesting_depth`
- `max_steps`
- `max_iterations`

This avoids inventing production defaults before benchmarking. Tests supply small values to exercise failures. Later API and policy changes will provide system-governed defaults and may allow callers to request only lower values.

Source size is checked before parsing. Both parser and validator independently enforce nesting across the complete AST, including parentheses, lists, maps, calls, operators, conditionals, and comprehensions; a bracket pre-scan is insufficient. Steps are consumed by expression and statement evaluation, while iterations count every loop iteration across all nesting levels.

### 6. Use an explicit cancellation context

The executor accepts an internal execution context containing a cancellation check. It checks cancellation at every statement, expression, and loop-iteration boundary, alongside budget checks.

The initial context exposes no host operations. Tests control cancellation from another process. Later public execution APIs will connect the same context to their lifecycle and subprocess cleanup.

### 7. Return structured, non-sensitive outcomes

Successful execution returns the result value plus execution metadata such as consumed steps and iterations. Failures return a `Kamaru.DSL.Error` and available metadata.

Errors distinguish parse, validation, type, limit, and cancellation failures. Raw exception text, stacktraces, host environment data, and arbitrary internal terms are not exposed as public error messages.

### 8. Test the vertical slice entirely in containers

The containerized checks are:

```sh
mix format --check-formatted
mix compile --warnings-as-errors
mix test
```

Parser examples become conformance fixtures. Executor tests cover laziness, ordering, scoping, structured outcomes, every limit, nested loops, and cancellation. Tool-container smoke tests verify pinned KM, Konclude, and OpenSpec availability without integrating them into the DSL. A separate PostgreSQL-dependent container check verifies database health; pure bootstrap compilation and tests do not require application persistence.

## Risks / Trade-offs

- **External reasoner binaries may not support every development architecture** → Pin per-architecture artifacts or build them inside Docker; fail image construction with a clear error rather than installing host fallbacks.
- **Bind mounts can produce file ownership and cache problems** → Use named volumes for dependencies and build outputs and document the container user strategy with the scaffold.
- **A new grammar can create parser ambiguity and inconsistent errors** → Keep the grammar small, use precedence fixtures, attach source locations, and version the AST from the start.
- **Pure programs cannot demonstrate ontology value yet** → Treat this as a foundation only; ontology adapters must implement the same validation and execution contracts in later changes.
- **Cooperative cancellation cannot interrupt an unbounded primitive** → Keep initial primitives bounded and pure, check at every evaluator boundary, and require later external operations to provide their own cancellation behavior.
- **Explicit limits make the internal API more verbose** → This is preferable to unreviewed production defaults; later policy code can supply governed values.

## Migration Plan

There is no existing implementation or user data to migrate. Reverting this change removes the scaffold and its development containers without affecting production state.

## Open Questions

No behavioral questions remain for this change. Exact compatible base-image tags, external-tool releases, checksums, and library versions will be selected and recorded during implementation; they do not alter the specified behavior.
