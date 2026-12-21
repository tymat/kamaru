## ADDED Requirements

### Requirement: Versioned restricted program representation
The DSL parser SHALL convert supported UTF-8 source into a Kamaru-controlled, data-only AST with version `1` and source-location metadata for program constructs.

#### Scenario: Representative program is parsed
- **WHEN** the parser receives a valid program containing `let`, lazy `if`, bounded `foreach`, pure calls, and final `return`
- **THEN** it produces a version `1` AST containing the corresponding data-only nodes and source locations

#### Scenario: AST is inspected for executable host content
- **WHEN** a parsed AST is examined by the validator
- **THEN** it contains no anonymous functions, host PIDs, references, ports, or executable host terms

### Requirement: Initial value and expression grammar
The DSL SHALL support `null`, booleans, signed 64-bit integers, UTF-8 strings, lists, string-keyed maps, variable references, pure `length` and `empty` calls, lazy `if`, bounded `foreach`, and the operators defined by the design.

#### Scenario: Conditional comprehension program is parsed
- **WHEN** the parser receives the representative program from the design that doubles each integer in a list
- **THEN** the complete source parses without producing host code or unsupported nodes

#### Scenario: Operator precedence is parsed
- **WHEN** an expression contains boolean, equality, comparison, additive, multiplicative, and unary operators
- **THEN** the AST follows the documented precedence and parentheses override that precedence

#### Scenario: Unsupported value syntax is parsed
- **WHEN** source contains floating-point literals, function definitions, imports, mutation, `while`, recursion, or host-evaluation forms
- **THEN** parsing or validation rejects the program with a stable unsupported-syntax error

### Requirement: Mandatory program structure
A DSL program SHALL contain zero or more semicolon-terminated `let` statements followed by exactly one semicolon-terminated final `return` expression, with no statements after that return. Newlines and comments SHALL be whitespace and SHALL NOT terminate statements.

#### Scenario: Expression-only program is accepted
- **WHEN** source contains only `return` followed by a valid expression and semicolon
- **THEN** parsing and validation accept the program

#### Scenario: Return is missing
- **WHEN** source contains one or more `let` statements without a final `return`
- **THEN** validation rejects the program with a stable missing-return error

#### Scenario: Return is not final
- **WHEN** source contains a `return` followed by another statement or another top-level return
- **THEN** parsing or validation rejects the program with a stable invalid-return error

### Requirement: Lexical names and scopes
The validator SHALL resolve variables lexically and SHALL reject unknown names, duplicate definitions, shadowing, and invalid pure-call arity before execution.

#### Scenario: Loop variable is in scope
- **WHEN** a `foreach` body references only its loop variable and previously defined outer names without shadowing
- **THEN** validation accepts those references

#### Scenario: Variable is unknown
- **WHEN** an expression references a name that has not been defined in its lexical scope
- **THEN** validation rejects the program with an unknown-variable error and the reference location

#### Scenario: Name is shadowed
- **WHEN** a `let` or loop variable redefines a name already visible in its scope
- **THEN** validation rejects the program with a stable shadowing error

#### Scenario: Pure call has invalid arity
- **WHEN** source calls `length` or `empty` with any arity other than one
- **THEN** validation rejects the program with a stable arity error

### Requirement: No general-purpose escape hatches
The parser and validator SHALL expose only the documented DSL forms and SHALL NOT evaluate source through Elixir dynamic evaluation, unsafe deserialization, JavaScript, Lua, shell commands, filesystem access, network access, or arbitrary host calls.

#### Scenario: Host access is attempted
- **WHEN** source attempts to invoke a host module, shell command, file operation, network operation, or unknown function
- **THEN** parsing or validation rejects it and no host operation executes

### Requirement: Source and nesting limits
Parsing and validation SHALL independently enforce the caller-supplied maximum source-byte and nesting-depth limits over the complete AST before evaluation, including nested lists, maps, calls, parentheses, operators, conditionals, and comprehensions.

#### Scenario: Source is too large
- **WHEN** UTF-8 source exceeds `max_source_bytes`
- **THEN** parsing stops before AST construction and returns a stable source-limit error

#### Scenario: Program nesting is too deep
- **WHEN** a program exceeds `max_nesting_depth` in any complete-AST construct
- **THEN** the parser rejects it during parsing or the validator independently rejects it before invoking the executor

### Requirement: Structured language errors
Parse and validation failures SHALL return `Kamaru.DSL.Error` values with phase, stable code, safe message, source location when available, and structured details without raw stacktraces or host environment data.

#### Scenario: Invalid token is encountered
- **WHEN** the parser encounters an invalid token
- **THEN** it returns a parse-phase error with a stable code and the token's available line and column

#### Scenario: Validation fails
- **WHEN** the validator rejects a construct
- **THEN** it returns a validation-phase error with a stable code and relevant source location without exposing a raw exception or stacktrace

### Requirement: Signed integer boundary syntax
Integer tokens SHALL be unsigned magnitudes, and the magnitude `9223372036854775808` SHALL be accepted only as the direct operand of unary minus to represent the minimum signed 64-bit value.

#### Scenario: Minimum signed integer is parsed
- **WHEN** source directly negates the unsigned magnitude `9223372036854775808`
- **THEN** parsing produces the minimum signed 64-bit integer without intermediate arbitrary-precision allocation

#### Scenario: Minimum magnitude is not directly negated
- **WHEN** that magnitude occurs as a positive literal or in any context other than the direct unary-minus operand
- **THEN** parsing or validation returns a stable integer-overflow error
