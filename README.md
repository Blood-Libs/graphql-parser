# graphql-parser

A complete, pure-Blood (`v0.0.26`) lexer, recursive-descent parser, typed AST, static
query validator, O(V + E) depth/complexity analyzer, canonical pretty-printer, and compact
minifier for the **GraphQL October 2021 Specification** (Executable Queries + Schema
Definition Language + Extensions), inspired by
[`graphql-rust/graphql-parser`](https://github.com/graphql-rust/graphql-parser).

- **Pure & sandbox-safe (`caps: []`, `0 unsafe`, zero dependencies, zero I/O):** runs
  identically on native targets, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown`.
- **Byte-oriented lexer:** scans raw UTF-8 `[u8]` slices with a 256-byte classification
  table, zero per-character string allocations, full `(line, col, start, end)` spans,
  UTF-8 BOM handling, `\uXXXX` + UTF-16 surrogate pairs + `\u{...}` Unicode escapes, and
  the official `BlockStringValue` common-indentation stripping algorithm.
- **Full October 2021 Grammar:** Executable Queries (`parse_query`), Schema SDL
  (`parse_schema`), Unified Documents (`parse_document`), and embedded single-definition
  consumption (`consume_executable_definition`), with configurable anti-DoS recursion
  depth (`MAX_DEPTH = 128`) and token limits (`ParseOptions`).
- **Lossless Round-Trip Formatter & Minifier:** built on `std.text.Builder` with both
  AST-level (`format_document`, `format_document_with`, `minify_document`) and zero-AST
  token-stream (`minify_source` / `minify_query`) APIs — ideal for persisted queries and
  GraphQL gateway caches.
- **Static Validator & DoS-Proof Analyzer:** detects fragment cycles, undefined/unused
  fragments, duplicate operation/fragment/variable/argument/object-field names, lone
  anonymous operation violations, and undeclared/unused variables (transitively across
  fragments), using `std.SecureMap` against HashDoS. Computes exact `query_depth`,
  expanded `field_count`, depth-weighted `selection_complexity`, `alias_count`, and
  `directive_count` in **O(V + E)** time via DAG memoization (immune to exponential
  fragment-spread bombs).

## Installation

Add `graphql_parser` to your Blood package:

```sh
blood pkg add github:Blood-Libs/graphql-parser@v0.1.0 --name graphql_parser
```

Or declare it directly in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "graphql_parser"
            source: .Git { url: "https://github.com/Blood-Libs/graphql-parser.git", tag: "v0.1.0" }
        }
    ]
}
```

## Quick Start

### Parse, Format, and Minify an Executable Query

```blood
let src: str = "query GetUser($$id: ID!) { user(id: $$id) { id name } }"
let doc: graphql_parser.Document = graphql_parser.parse_query(src)?

let pretty: str = graphql_parser.format_document(doc)
// query GetUser($id: ID!) {
//   user(id: $id) {
//     id
//     name
//   }
// }

let compact: str = graphql_parser.minify_document(doc)
// query GetUser($id:ID!){user(id:$id){id name}}

// Fast zero-AST token-stream minification directly from source:
let fast_min: str = graphql_parser.minify_source(src)?
```

### Parse a Schema Definition Language (SDL) Document

```blood
let sdl: str = "
\"\"\"
User account record.
\"\"\"
type User implements Node {
  id: ID!
  email: String!
}

extend schema @link(url: \"https://specs.apollo.dev/federation/v2.0\")
"
let schema: graphql_parser.Document = graphql_parser.parse_schema(sdl)?
let canonical: str = schema.format()
```

### Static Query Validation and Gateway DoS Protection

```blood
let doc: graphql_parser.Document = graphql_parser.parse_query(untrusted_query)?

// Static checks: fragment cycles, undefined/unused fragments & variables, duplicates
let report: graphql_parser.ValidationReport = graphql_parser.validate_query(doc)
if !report.is_valid() {
    for err in report.errors {
        // err.kind, err.span, err.name, err.format()
    }
}

// O(V + E) depth & complexity metrics (safe even on exponential fragment DAG bombs)
let metrics: graphql_parser.QueryAnalysis = graphql_parser.analyze_query(doc)
// metrics.query_depth, metrics.field_count, metrics.selection_complexity,
// metrics.alias_count, metrics.directive_count, metrics.has_fragment_cycle

// Combined static validation + DoS admission budgets:
let limits: graphql_parser.QueryLimits = graphql_parser.QueryLimits {
    max_depth: 10,
    max_fields: 200,
    max_complexity: 1_000,
    max_aliases: 30,
    max_directives: 20,
}
let gated: graphql_parser.ValidationReport = graphql_parser.validate_query_with_limits(doc, limits)
```

### Custom Parser Limits (`ParseOptions`)

```blood
let opts: graphql_parser.ParseOptions = graphql_parser.ParseOptions {
    max_depth: 64,
    max_tokens: 10_000,
}
let doc: graphql_parser.Document = graphql_parser.parse_document_with(input, opts)?
```

## Feature & Parity Matrix

| Area | `graphql-rust/graphql-parser` (`1340772`) | `graphql_parser` (Blood `v0.1.0`) | Notes |
|---|---|---|---|
| **Lexer & Punctuators** | 14 punctuators, BOM, `#` comments, commas | Full October 2021 Spec | Byte-sliced `[u8]` scanner with 256-byte LUT and `(line, col, start, end)` spans |
| **Numbers (`Int` / `Float`)** | Rejects `0e0` / `1e9` without sign | Full October 2021 Spec | Accepts `0e0`, `1e9`, enforces negative lookahead, safe `i64`/`f64` overflow rejection |
| **Strings & Escapes** | `\uXXXX` only; `\b` decoded as `U+0010` | `\uXXXX`, UTF-16 surrogate pairs, `\u{...}`, spec `\b` (`U+0008`) | Fixes upstream `\b` bug and supports supplementary Unicode scalars |
| **Block Strings (`"""`)** | `BlockStringValue` | Official `BlockStringValue` (Sec. 2.9.4) | Zero per-line allocations; handles `\r\n`, `\r`, tabs, `\"""`, lossless round-trip |
| **Executable Queries** | Operations, shorthand, fragments, inline fragments | Full October 2021 Spec + variable directives | Also fixes upstream nameless subscription variable formatting |
| **Schema SDL & Extensions** | Types, directives, 6 type extensions (no `extend schema`, no schema description) | Full October 2021 Spec including `schema` description, `extend schema`, `extend interface ... implements ...`, all 19 `DirectiveLocation`s | `VariableDefinition` properly classified as executable |
| **Unified Document Parsing** | Separate `query::Document` and `schema::Document` only | `parse_query`, `parse_schema`, and unified `parse_document` | All three share a typed `Document` AST + strict mode enforcement |
| **Formatter & Minifier** | Pretty-printer (`Style`) + `minify_query` (floats like `1.23e4` print as `12300` -> `Int`) | `format_document`, `format_document_with`, `minify_document`, `minify_source` | Always preserves float/int distinction and safe block-string round-tripping |
| **Static Validator** | Not included | `validate_query`, `validate_query_with_limits` | Cycles, undefined/unused fragments & variables, duplicates, lone anonymous op |
| **Depth & Complexity Analyzer** | Not included | `analyze_query`, `query_depth`, `field_count`, `selection_complexity` | O(V + E) DAG memoization with saturating arithmetic against fragment bombs |
| **Anti-DoS Limits** | Hardcoded recursion limit `50` | Configurable `MAX_DEPTH = 128`, `max_tokens`, `QueryLimits` | HashDoS-safe `std.SecureMap` in validation and analysis |

## Limitations

- **Schema-independent validation only:** `validate_query` checks all structural and
  scope rules that do not require a compiled GraphQL schema (fragment cycles,
  undefined/unused fragments and variables, duplicate names, lone anonymous operations,
  and DoS budgets). Type-checking fields, arguments, and fragment type conditions against
  a concrete SDL schema is intentionally out of scope for the parser package.
- **Comments are not preserved in the AST:** `#` comments are treated as ignored tokens
  per the GraphQL specification and are stripped during formatting and minification.
- **64-bit signed integers:** `Value.Int` stores `i64` (wider than GraphQL's 32-bit `Int`
  scalar, matching `graphql-rust/graphql-parser`); literals outside `i64::MIN..=i64::MAX`
  return `ParseErrorKind.InvalidInt`.

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream
attribution to `graphql-rust/graphql-parser` and the GraphQL Specification.
