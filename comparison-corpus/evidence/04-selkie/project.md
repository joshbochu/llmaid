# 04 — Selkie

## Acquisition

| Field | Value |
|-------|-------|
| Canonical source | <https://github.com/btucker/selkie> |
| Commit | `16dda9a15ef1052248c239f256cce0cf839cc418` |
| Describe | `16dda9a` |
| Commit date | 2026-05-01 |
| Package version | `0.3.0` |
| License | MIT |
| Corpus build | `cargo build --release --no-default-features --features cli --bin selkie` |
| Upstream tests | Default-feature `cargo test` passed |
| Native input | Mermaid |
| Compared output | Character-art ASCII via `-e ascii` |
| Raw captures | [`captures.json`](captures.json) |

The checkout, Cargo home, build target, and staged captures lived under
`/private/tmp`. No server, global install, browser, PNG renderer, or
repository-local dependency cache was used. A separate
`cargo test --no-default-features` attempt exposed an upstream packaging issue:
the unconditional `extract-diagrams` binary imports the optional `glob` crate.
The documented default-feature test suite passed, and the corpus executable
used only the `cli` feature.

## Corpus result

| Case | Status | Exit | Repeated bytes | Exact observation |
|------|--------|-----:|----------------|-------------------|
| `flow-pipeline` | `native_pass` | 0 | stable | Preserves all nodes, labels, directed edges, and left-to-right order |
| `flow-edge-labels` | `native_fail` | 0 | stable | Preserves the three labels but ASCII erases thick/dotted stroke semantics and paints an arrow for every layout edge, including arrowless links |
| `flow-scanner` | `native_fail` | 1 | stable | Rejects Mermaid entity-shaped text inside the semicolon-rich quoted statement at column 81 |
| `flow-subgraph-endpoints` | `native_fail` | 0 | stable | Drops the nested `Workers` frame and creates an external phantom `workers` node between `Source` and `Publish` |
| `flow-terminal-decorations` | `native_fail` | 0 | stable | Circle, cross, and source-arrow semantics all become ordinary target arrows |
| `flow-crossing-order` | `native_pass` | 0 | stable | Preserves both components and their declaration ordering without a crossing |
| `sequence-core` | `native_pass` | 0 | stable | Preserves participant/actor aliases and solid versus dotted messages |
| `sequence-compat` | `native_fail` | 0 | stable | Drops numbering and activations, and collapses cross/open/bidirectional operators into a smaller arrow vocabulary |
| `sequence-controls` | `native_pass` | 0 | stable | Preserves loop, alt/else, nested opt, participant order, and all message labels |
| `state-core` | `native_fail` | 0 | stable | Renders alias ID `Waiting` instead of authored label `Waiting for request` |
| `class-relations` | `native_fail` | 0 | stable | Preserves nodes and relation labels but collapses inheritance, composition, dependency, and realization adornments into plain arrowed lines |
| `er-cardinalities` | `native_fail` | 0 | stable | Loses all endpoint cardinalities and misrenders the multiword label `at least one` as three disconnected boxes |
| `mindmap-balanced` | `native_pass` | 0 | stable | Preserves the ordered balanced hierarchy and all labels compactly |
| `timeline-sectioned` | `native_pass` | 0 | stable | Preserves title, source-ordered sections, periods, and events |

Summary: **6 native passes and 8 native failures**. Every command's stdout,
stderr, exit code, and successful output was byte-identical across two runs.
The captured CLI errors are deterministic and contain no timestamps.

## High-value findings for llmaid

1. Selkie demonstrates that broad Mermaid-family dispatch can coexist with a
   fast native Rust parser and type-specific character renderers. Its compact
   mindmap and timeline views are useful visual references.
2. Its evaluation loop separates structural mismatches (node/edge counts and
   missing labels) from visual differences and retains side-by-side artifacts.
   That reinforces llmaid's evidence workflow, although Selkie's aggregate
   parity/SSIM scores are not suitable replacements for llmaid's exact
   topology-specific predicates.
3. Broad parser acceptance is not semantic fidelity. Selkie exits successfully
   while losing subgraph identity, terminal kinds, class adornments, ER
   cardinalities, activations, numbering, and a state label. llmaid's
   final-Scene semantic inspection directly covers those silent-success modes.
4. Braille subcells allow compact diagonal and curved routing, but the current
   renderer unconditionally paints target arrows and does not carry edge stroke
   or endpoint kinds into ASCII. Any llmaid experiment with subcell routing
   would still need structured terminal semantics and exact collision checks.
5. Selkie's optional `max_width` path explicitly hard-truncates remaining
   overlong rows after scaling. That is incompatible with llmaid's promise that
   labels never truncate; width fallback must remain semantic and inspectable.
