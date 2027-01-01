# graphql-parser

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/graphql-parser/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/graphql-parser/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/graphql-parser@v0.1.0 --name graphql_parser`
> **Docs & Benchmarks:** [blood-libs.github.io/graphql-parser/](https://blood-libs.github.io/graphql-parser/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.814 ms | 2.470 ms | **Blood 3.03× faster** |
| WASM32 `Oz` gz | 55.1 KiB | 87.7 KiB | -37% |
| Native ELF / RSS | 293.8 KiB / 2124 KiB | 606.2 KiB / 2428 KiB | -52% ELF |
| LLVM Tests | 37/37 passed (1.24s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `graphql-rust/graphql-parser` 0.4.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`1987409161428466316`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse 120 GraphQL Executable Query documents (`query`/`mutation`/`subscription`/shorthand, fragments, directives, variables), minify and re-parse each query, plus parse and walk 36 Schema SDL documents (114 KiB total).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.814 ms/call | 2.470 ms/call | **Blood 3.03× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2124 KiB | 2428 KiB | -13% |
| **Native ELF binary** (stripped release) | 293.8 KiB | 606.2 KiB | -52% |
| **Release build time** (cold) | 2.1s | 9.1s | 4.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.352 ms/call | 3.427 ms/call | **Blood 2.54× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 185.2 KiB / **65.8 KiB** | 284.0 KiB / 102.6 KiB | -36% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 122.6 KiB / **55.1 KiB** | 215.2 KiB / 87.7 KiB | -37% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (1.24s) | — | 0 failed, 0 refused |

> **Honest note:** Hand-written byte-sliced lexer and recursive-descent parser make Blood **3.03× faster natively** and **2.54× faster in WASM32** than `combine`-based Rust `graphql-parser`, with 52% smaller ELF, 37% smaller `Oz` gzipped WASM (`55.1 KiB`), 13% lower RSS, and full October 2021 Spec + DoS-proof static validator included.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream
attribution to `graphql-rust/graphql-parser` and the GraphQL Specification.
