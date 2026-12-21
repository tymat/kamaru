## ADDED Requirements

### Requirement: Deterministic pure evaluation
The executor SHALL evaluate validated version `1` AST programs deterministically using lexical named values, lazy conditionals, ordered bounded comprehensions, and the final return value without host side effects.

#### Scenario: Representative program returns a transformed list
- **WHEN** the executor runs the design's representative program with sufficient limits
- **THEN** it returns the list `[2, 4, 6]` and execution metadata

#### Scenario: Empty input selects the conditional branch
- **WHEN** the same program receives an empty list as its literal input
- **THEN** lazy evaluation returns an empty list without evaluating the unused `foreach` branch

#### Scenario: Program is evaluated repeatedly
- **WHEN** the same validated program and inputs are evaluated repeatedly with no cancellation and identical limits
- **THEN** every successful evaluation returns the same value in the same order

### Requirement: Strict runtime types
The executor SHALL enforce DSL runtime types and SHALL NOT use truthiness, implicit string-to-number conversion, implicit collection conversion, or host-object coercion.

#### Scenario: Conditional condition is not boolean
- **WHEN** an `if` condition evaluates to a non-boolean value
- **THEN** execution stops with a stable type error identifying the condition location

#### Scenario: Foreach input is not a list
- **WHEN** a `foreach` input evaluates to a non-list value
- **THEN** execution stops with a stable type error and no partial result list is returned

#### Scenario: Arithmetic operand is not an integer
- **WHEN** integer arithmetic receives a non-integer operand
- **THEN** execution stops with a stable type error and no host arithmetic is attempted

#### Scenario: Signed integer arithmetic overflows
- **WHEN** negation, addition, subtraction, or multiplication produces a value outside the signed 64-bit range
- **THEN** execution stops with a stable integer-overflow error and does not allocate an arbitrary-precision result

#### Scenario: Pure collection call receives an unsupported value
- **WHEN** `length` or `empty` receives a value other than a list or string-keyed map
- **THEN** execution stops with a stable type error

### Requirement: Lazy boolean and conditional evaluation
The executor SHALL evaluate only the selected `if` branch and SHALL short-circuit `and` and `or` after their left operand determines the result.

#### Scenario: False condition skips the then branch
- **WHEN** an `if` condition evaluates to `false`
- **THEN** only the else branch is evaluated

#### Scenario: False left operand short-circuits and
- **WHEN** the left operand of `and` evaluates to `false`
- **THEN** the right operand is not evaluated

#### Scenario: True left operand short-circuits or
- **WHEN** the left operand of `or` evaluates to `true`
- **THEN** the right operand is not evaluated

### Requirement: Bounded evaluation steps
The executor SHALL consume evaluation steps for program constructs and SHALL stop with a stable step-limit error before exceeding the caller-supplied `max_steps` value.

#### Scenario: Program fits the step budget
- **WHEN** a program completes using no more than `max_steps`
- **THEN** execution succeeds and reports the consumed steps in metadata

#### Scenario: Program exceeds the step budget
- **WHEN** evaluation reaches a construct that would exceed `max_steps`
- **THEN** execution stops with a stable step-limit error and does not return a partial value

### Requirement: Bounded total iterations
The executor SHALL count every `foreach` iteration across all nesting levels and SHALL stop before exceeding the caller-supplied `max_iterations` value.

#### Scenario: Nested loops exceed the total iteration budget
- **WHEN** nested comprehensions attempt a combined iteration that would exceed `max_iterations`
- **THEN** execution stops with a stable iteration-limit error and does not return partial outer or inner lists

#### Scenario: Loop completes within the iteration budget
- **WHEN** all loop iterations complete using no more than `max_iterations`
- **THEN** execution succeeds and reports total iterations in metadata

### Requirement: Cooperative cancellation
The executor SHALL check its cancellation context at every statement, expression, and loop-iteration boundary and SHALL return a stable cancellation outcome when cancellation is observed.

#### Scenario: Cancellation occurs during a bounded loop
- **WHEN** another process requests cancellation while a bounded `foreach` is executing
- **THEN** the executor stops at a cancellation checkpoint and returns the cancelled outcome without a partial result list

#### Scenario: Cancellation is already requested
- **WHEN** execution starts with an already-cancelled context
- **THEN** no program construct is evaluated and the executor returns the cancelled outcome

### Requirement: Structured execution outcomes
Execution SHALL return either a successful value with execution metadata or a `Kamaru.DSL.Error` with available execution metadata, and SHALL NOT expose raw stacktraces, host environment data, or arbitrary internal terms as public error messages.

#### Scenario: Execution succeeds
- **WHEN** a validated program completes
- **THEN** the outcome contains its returned DSL value plus consumed step and iteration counts

#### Scenario: Execution fails
- **WHEN** evaluation produces a type, limit, or cancellation failure
- **THEN** the outcome contains a stable error code, phase, safe message, available location and details, and consumed execution metadata

### Requirement: Deterministic result-row and byte ceilings
Result-row accounting SHALL use the core contract's recursive materialized-value weights, and response-byte accounting SHALL independently cover final serialization before side-effect activation.

#### Scenario: Nested output approaches the row ceiling
- **WHEN** a graph page or shaped nested value is materialized
- **THEN** its root, list elements, and map member values contribute exactly once according to the core rule, and returning an already counted value does not double-charge it

#### Scenario: Final response exceeds a ceiling
- **WHEN** materialization or final serialization would exceed `max_result_rows` or `max_response_bytes`
- **THEN** execution fails with `result_too_large` before any staged side effect becomes active
