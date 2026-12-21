# Kamaru Core DSL Contract, Version 1

**Status:** Normative supporting contract for `dsl-programs` and `bounded-dsl-execution`; pre-implementation

This document fixes lexical, grammar, precedence, and core JSON-value behavior left intentionally small in the bootstrap design. Operation-specific contracts extend the call registry without changing these rules.

## 1. Source and lexical rules

- Source is UTF-8. Invalid encoding is rejected before parsing.
- Source bytes are counted before parsing and must not exceed `max_source_bytes`.
- Source is case-sensitive. Names are ASCII; string values may contain valid Unicode.
- Horizontal whitespace, newlines, and comments are whitespace; none terminates a statement. Every top-level `let` and `return` requires a semicolon.
- A comment begins with `#` outside a string and continues to, but does not include, the next newline.
- Identifiers match `[a-z][a-z0-9_]*`. Reserved words cannot be identifiers.
- Reserved words are `let`, `return`, `if`, `then`, `else`, `foreach`, `in`, `do`, `end`, `true`, `false`, `null`, `and`, `or`, `not`, and `rule`, `when` for the separate definition grammar.
- String literals use double quotes and JSON escapes. Unescaped control characters, invalid escapes, unpaired UTF-16 surrogate escapes, and invalid resulting Unicode are rejected.
- Integer tokens are unsigned magnitudes matching `0|[1-9][0-9]*`. Unary minus is syntax, not part of an integer token. Magnitudes through `9223372036854775807` are accepted; `9223372036854775808` is accepted only as the direct operand of unary minus and evaluates to the minimum signed 64-bit integer. Every other use of that magnitude and all larger magnitudes are rejected. A leading `+`, leading zeroes, decimal points, exponents, hexadecimal forms, and arbitrary-precision values are rejected.
- List and map separators require commas. Trailing commas are rejected.
- Map keys are string literals. Duplicate keys are rejected by validation. The key `$kamaru` is reserved for server-produced tagged values and is rejected in source maps and caller-provided data maps.

## 2. Grammar

EBNF uses quoted terminals, `[ optional ]`, `{ repetition }`, and `( grouping )`. Lexical whitespace/comments may appear between tokens and never substitute for a required semicolon.

```ebnf
program          = { let_statement }, return_statement, EOF ;

let_statement    = "let", identifier, "=", expression, ";" ;
return_statement = "return", expression, ";" ;

expression       = or_expression ;
or_expression    = and_expression, { "or", and_expression } ;
and_expression   = equality_expression, { "and", equality_expression } ;
equality_expression
                 = comparison_expression,
                   { ("==" | "!="), comparison_expression } ;
comparison_expression
                 = additive_expression,
                   { ("<" | "<=" | ">" | ">="), additive_expression } ;
additive_expression
                 = multiplicative_expression,
                   { ("+" | "-"), multiplicative_expression } ;
multiplicative_expression
                 = unary_expression, { "*", unary_expression } ;
unary_expression = [ "not" | "-" ], primary_expression ;
primary_expression
                 = literal | variable | call | conditional | comprehension
                 | "(", expression, ")" ;
literal          = "null" | "true" | "false" | integer | string | list | map ;
integer          = integer_magnitude ;
integer_magnitude = "0" | nonzero_digit, { digit } ;
nonzero_digit    = "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
digit            = "0" | nonzero_digit ;
variable         = identifier ;
call             = identifier, "(", [ expression, { ",", expression } ], ")" ;
list             = "[", [ expression, { ",", expression } ], "]" ;
map              = "{", [ string, ":", expression,
                   { ",", string, ":", expression } ], "}" ;
conditional      = "if", expression, "then", expression,
                   "else", expression, "end" ;
comprehension    = "foreach", identifier, "in", expression,
                   "do", expression, "end" ;
```

A program has zero or more `let` statements and exactly one final `return`. There are no other statements. Newlines and comments within or after an expression do not terminate a top-level statement. Both `let x = 1 return x;` and `return 1` without its semicolon are invalid.

Examples:

```text
let values = [1, 2, 3];
let result = if empty(values) then
  []
else
  foreach value in values do value * 2 end
end;
return result;
```

```text
let threshold = 2;
let rows = [1, 3, 5];
let doubled = foreach value in rows do value * threshold end;
return {"selected": doubled, "count": length(rows)};
```

## 3. Binding and validation

- `let` names are visible from the following statement through the end of the program.
- A `foreach` variable is visible only in its body. It is not visible in the input expression or after `end`.
- A name cannot be redefined or shadowed in any nested scope. `params` is additionally reserved in definition-time access-pattern programs.
- The validator resolves every variable and registered call before execution. Unknown names, wrong arity, invalid literal option keys, unsupported AST nodes, and invalid final structure produce validation errors.
- Both parser and validator independently traverse the complete AST, including lists, maps, parentheses, call arguments, both conditional branches, and the `foreach` input and body. Both reject nesting beyond `max_nesting_depth` before evaluation; validation cannot rely on the parser having enforced the limit.
- Validation rejects map literals with duplicate or `$kamaru` keys, non-string map keys in data, invalid UTF-8, unknown tags, signed-integer overflow, and nesting beyond `max_nesting_depth`.
- Validation and execution never dynamically create atoms, evaluate Elixir source, invoke a shell, access ambient files/network, or deserialize executable host content.

## 4. Evaluation rules

- `let` evaluates its expression once and binds the resulting immutable value.
- `return` evaluates and returns its expression; no subsequent construct is evaluated.
- `if` requires a boolean condition and evaluates only the selected branch.
- `and` and `or` require boolean operands. They short-circuit after the left operand determines the answer; an unevaluated right operand cannot produce a type error.
- `foreach` accepts only a list, evaluates its input once, preserves input order, evaluates the body once per element, and collects a new list. The total across nested loops must not exceed `max_iterations`.
- `==` and `!=` perform structural equality on values valid within the same graph/source scope. There is no numeric/string coercion. Invalid cross-source references return a domain error rather than comparing equal or unequal by accident.
- Integer `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, and unary negation require signed 64-bit integers. Overflow is an error, never promotion to a big integer.
- `length` and `empty` accept lists and string-keyed maps, not strings or null.
- No general truthiness, implicit conversion, mutation, exceptions, imports, `while`, recursion, model-defined functions, or arbitrary callbacks exist.

## 5. Precedence and associativity

Highest to lowest:

| Precedence | Forms | Associativity |
| --- | --- | --- |
| 1 | literals, variables, calls, parentheses, `if`, `foreach` | Not applicable |
| 2 | unary `not`, unary `-` | Right |
| 3 | `*` | Left |
| 4 | `+`, binary `-` | Left |
| 5 | `<`, `<=`, `>`, `>=` | Non-associative in validated programs |
| 6 | `==`, `!=` | Non-associative in validated programs |
| 7 | `and` | Left, lazy |
| 8 | `or` | Left, lazy |

Although the grammar shows repetition for uniform parsing, comparison/equality chains such as `a < b < c` and `a == b == c` are rejected with `invalid_operator_chain`; use parentheses and boolean operators. This prevents ambiguous model-generated comparisons.

## 6. Core runtime and JSON values

Internal values are null, boolean, signed 64-bit integer, UTF-8 string, list, string-keyed map, and typed values added by owning operation contracts. At the external JSON boundary:

| Internal value | JSON representation |
| --- | --- |
| Null | `null` |
| Boolean | `true` or `false` |
| String | JSON string |
| List | JSON array of encoded values |
| String-keyed map | JSON object with recursively encoded values |
| Signed integer | `{"$kamaru":"int64","v":1,"value":"9223372036854775807"}` |
| Typed reference/value | Exact `$kamaru` tag and `v` defined by its owning contract |

All signed integers use the tagged decimal representation externally, avoiding precision loss in JSON clients. Typed tags are recognized by an explicit registry. Unknown tags and a source/caller map containing `$kamaru` are rejected rather than treated as executable or forged typed values. Schema integers such as `v`, counts, limits, and timestamps are protocol metadata, not DSL integer values.

## 7. Errors and accounting

Public language errors contain `phase`, `code`, safe `message`, optional `location` with one-based `line`/`column`, bounded `details`, and available execution metadata. Nested DSL errors appear in the API error's `details`; the outer HTTP code remains `dsl_parse_error` or `dsl_validation_error` for submission failures.

Initial stable core codes include:

- Parse: `source_too_large`, `invalid_utf8`, `unexpected_token`, `unexpected_end`, `invalid_literal`, `invalid_return`.
- Validation: `missing_return`, `invalid_return`, `unknown_variable`, `duplicate_definition`, `shadowing`, `unknown_operation`, `invalid_arity`, `invalid_operator_chain`, `reserved_key`, `unsupported_syntax`, `nesting_limit`, `integer_overflow`.
- Execution: `type_error`, `domain_error`, `integer_overflow`, `step_limit`, `iteration_limit`, `result_too_large`, `cancelled`.

Later operations add namespaced stable codes in their own contracts. Raw exception messages, stacktraces, host terms, environment values, and file paths are never public error fields.

A step is consumed once for each top-level statement and once for each evaluated expression node, including a call node in addition to its evaluated arguments. A `foreach` iteration is counted immediately before evaluating its body; nested loops share one counter. Limit checks occur before the corresponding construct/iteration is executed. Cancellation checks occur at the same boundaries. Exact-boundary success and one-over-boundary rejection are conformance fixtures.

`max_result_rows` is a cumulative materialized-value budget. A scalar or typed value has row weight one; a list has weight one plus the sum of its element weights; a map has weight one plus the sum of its member-value weights, with keys not counted separately. Nested page items, traversal paths, node/predicate lists, and map entries therefore contribute recursively and exactly once when materialized. Reusing an existing reference does not recount its target, while copying or rematerializing a value does. Graph operations and pure helpers charge newly materialized output before allocation; returning an already counted value does not charge it again. Examined-but-not-materialized input is separate resource metadata. `max_response_bytes` independently covers final canonical serialization, and either overflow is `result_too_large` before side-effect activation.
