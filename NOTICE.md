# Third-Party Notices and Attribution

This package (`graphql_parser`) is an independent, clean-room implementation of the
GraphQL October 2021 Specification (Executable Queries, Schema Definition Language,
Extensions, Static Query Validation, Depth/Complexity Analysis, Pretty Formatting, and
Minification) written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O,
zero external dependencies, compatible with native targets, the Blood BIR VM, and
freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `graphql-parser` (`graphql-rust/graphql-parser`)
- **Repository:** <https://github.com/graphql-rust/graphql-parser>
- **Commit studied:** `1340772` (`134077273dfabf13386fd19781f784ac25ceede3`, 2025-01-16)
- **Original License:** Dual-licensed under MIT License and Apache License 2.0
- **Original Authors:** Paul Colomiets (`tailhook`) and The graphql-parser Developers

The AST structure, canonical formatting conventions, query minification semantics, and
query/schema round-trip test fixtures (including the GraphQL Kitchen Sink query and schema
fixtures, originally Copyright (c) 2015-present, Facebook, Inc., MIT License) were studied
from `graphql-rust/graphql-parser` and re-implemented idiomatically in pure Blood with
byte-sliced lexing, October 2021 spec extensions, static validation, and O(V + E)
DAG-memoized complexity analysis.

## Specification Reference

- **Specification:** GraphQL Specification — October 2021 Edition
  (<https://spec.graphql.org/October2021/>)
- **Maintainer:** GraphQL Foundation / Joint Development Foundation Projects, LLC
