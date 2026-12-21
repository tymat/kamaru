## 1. Elixir application foundation

- [ ] 1.1 Create the supervised `kamaru` Mix application at the repository root while preserving all existing documentation, OpenSpec files, and agent integrations; exclude Phoenix and Ecto.
- [ ] 1.2 Add the initial application configuration, formatter settings, test support, and pinned NimbleParsec dependency declaration.
- [ ] 1.3 Add focused smoke tests for application startup and supervision before introducing DSL modules.

## 2. Docker-only development environment

- [ ] 2.1 Add the pinned multi-target Dockerfile and `.dockerignore`, including Elixir/Erlang, KM, and test-only Konclude installations with recorded versions and SHA-256 verification.
- [ ] 2.2 Add Compose services for the application, PostgreSQL with vector support, and pinned OpenSpec 1.2.0 tooling, including health checks, named volumes, private PostgreSQL networking, and container dependency/build caches.
- [ ] 2.3 Resolve and lock Elixir dependencies through the application container and verify that no dependency resolution occurs on the host.
- [ ] 2.4 Verify matching and mismatching external-tool checksum behavior, supported container architectures, pinned tool versions, and the absence of host fallback installations.

## 3. DSL data model and shared contracts

- [ ] 3.1 Implement version `1` data-only AST structs with source locations for programs, literals, variables, calls, operators, `let`, `if`, `foreach`, and `return`.
- [ ] 3.2 Implement `Kamaru.DSL.Error` with phases, stable codes, safe messages, locations, structured details, and optional execution metadata.
- [ ] 3.3 Implement validated `Kamaru.DSL.Limits` and execution-context contracts for source bytes, nesting depth, steps, iterations, and cancellation checks.
- [ ] 3.4 Add contract tests proving AST values contain no executable host terms and errors contain no raw stacktraces or host environment data.

## 4. Textual DSL parser

- [ ] 4.1 Implement UTF-8 source handling, byte-limit enforcement, literals, identifiers, list and string-keyed-map syntax, punctuation, and source locations.
- [ ] 4.2 Implement expressions with documented precedence, parentheses, unary and binary operators, pure `length` and `empty` calls, lazy `if`, and `foreach` expressions.
- [ ] 4.3 Implement semicolon-terminated top-level `let` statements and exactly one final semicolon-terminated `return`, rejecting missing terminators, duplicate returns, or non-final returns; newlines/comments remain whitespace.
- [ ] 4.4 Add parser conformance fixtures for the representative program, precedence, invalid tokens and UTF-8, unsupported syntax, source/token/complete-AST nesting limits, directly negated INT64_MIN, and stable parse errors.

## 5. Static validation

- [ ] 5.1 Implement AST structure, version, pure-call arity, final-return, and independent complete-AST nesting-depth validation with stable validation errors.
- [ ] 5.2 Implement lexical scope resolution and reject unknown variables, duplicate definitions, shadowing, and invalid loop-variable references.
- [ ] 5.3 Reject signed 64-bit literal overflow, unsupported node types, arbitrary host calls, and any executable host content before evaluation.
- [ ] 5.4 Add validation tests for every rejection path, source location, nesting boundary, and the guarantee that rejected programs never reach the executor.

## 6. Pure deterministic executor

- [ ] 6.1 Evaluate final returns, named values, literals, variables, `length`, and `empty`, returning values with step and iteration metadata.
- [ ] 6.2 Implement strict unary and binary operators with structural equality, lazy `and` and `or`, integer comparisons, and checked signed 64-bit negation, addition, subtraction, and multiplication.
- [ ] 6.3 Implement lazy `if` and ordered `foreach` comprehensions with lexical loop scope and no partial result returned after failures.
- [ ] 6.4 Add execution tests for determinism, strict runtime types, laziness, short-circuiting, signed-integer boundaries and overflow, pure-call failures, and non-list iteration.

## 7. Execution budgets and cancellation

- [ ] 7.1 Enforce `max_steps` at every specified program construct and test exact-boundary success and over-budget failure without partial values.
- [ ] 7.2 Enforce `max_iterations` across all nested loops and test exact-boundary success, nested over-budget failure, and consumed iteration metadata.
- [ ] 7.3 Connect the cancellation context to every statement, expression, and loop-iteration checkpoint, including already-cancelled and cross-process cancellation tests.
- [ ] 7.4 Verify every execution outcome has a stable structured success or error shape with available location, details, and execution metadata and without partial committed values.

## 8. Container verification and handoff

- [ ] 8.1 Add and run container smoke tests for PostgreSQL health and named-volume persistence, KM and Konclude availability without application invocation, and OpenSpec status against the mounted project.
- [ ] 8.2 Update the development documentation with exact Docker-only setup, Compose lifecycle, formatting, compilation, test, tool-smoke, and cleanup commands.
- [ ] 8.3 Run `mix format --check-formatted`, `mix compile --warnings-as-errors`, and the complete `mix test` suite through Compose and resolve every failure.
- [ ] 8.4 Audit every capability requirement and scenario against implementation evidence and tests, then run pinned OpenSpec validation and confirm the change is apply-ready without expanding scope.
