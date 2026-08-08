# 03 — mermaid-rs-renderer

## Acquisition and safety

| Field | Value |
|---|---|
| Canonical source | <https://github.com/1jehuang/mermaid-rs-renderer> |
| Commit | `7ff1196ed297c32a65a6b3cdc28f3ca3787fb65e` |
| Describe | `v0.3.1-23-g7ff1196` |
| Commit date | 2026-07-16 |
| License | MIT |
| Tested CLI | `mmdr 0.3.1` |
| Native input | Mermaid text parsed directly in Rust |
| Output | SVG; optional PNG support disabled |

The checkout, Cargo home, target directory, and staging directory lived under
`/private/tmp`. `Cargo.toml`, `Cargo.lock`, `LICENSE`, CLI/library entry points,
development `package.json`, and CI/release/install scripts were inspected before
execution. The selected path used `cargo --locked`, default features off, and
only the `cli` feature, avoiding PNG/resvg and development npm dependencies.

This is a native pure-Rust Mermaid renderer, not a translation layer or wrapper
around Mermaid CLI. It requires no browser, Node process, server, or network at
runtime.

## Build and test

- `cargo test --locked --no-default-features --lib`: 375 passed, 0 failed.
- `cargo build --locked --release --no-default-features --features cli` passed.
- `mmdr --version` reported `mmdr 0.3.1`.

`captures.json` retains the case commands, both exact runs, timings, byte
hashes, streams, exits, and repeat comparisons. `build-checks.json` retains the
complete build/test/version evidence.

## Corpus result

| Case | Status | Exact observation |
|---|---|---|
| `flow-pipeline` | `native_fail` | Only `source -> tok` is parsed; the rest of the chain becomes tok label text |
| `flow-edge-labels` | `native_pass` | Five relations, three labels, styles, and open/directed terminals survive |
| `flow-scanner` | `native_fail` | Statements scan, but `&amp;` is visibly double-escaped |
| `flow-subgraph-endpoints` | `native_fail` | Endpoint attachment works, but nested frames coincide and hide `Platform` |
| `flow-terminal-decorations` | `native_pass` | Circle, cross, and bidirectional terminals survive |
| `flow-crossing-order` | `native_pass` | Both components retain four edges with no crossing |
| `sequence-core` | `native_pass` | Aliases, order, directions, and solid/dashed messages survive |
| `sequence-compat` | `native_fail` | Four open/cross messages disappear and duplex syntax creates phantom participants |
| `sequence-controls` | `native_pass` | Nested loop/alt/else/opt frames and messages survive |
| `state-core` | `native_pass` | Alias, markers, labels, and LR direction survive |
| `class-relations` | `native_pass` | Relation kinds, labels, styles, and adornments survive |
| `er-cardinalities` | `native_pass` | All labels and endpoint cardinalities survive |
| `mindmap-balanced` | `native_pass` | All nodes survive in an ordered two-sided tree |
| `timeline-sectioned` | `native_fail` | Events survive, but both headings cluster at center instead of over their spans |

Summary: **9 native passes and 5 native failures**. All 28 executions exited
zero and each first/second pair was byte-identical. Typical observed process
latency was 9–53 ms on this host.

## Assessment

Coverage breadth is the strongest result: every corpus family produces native
SVG. Particularly useful references are endpoint decorations, relation
adornments, ER cardinalities, state markers, nested sequence frames, and its
compact mindmap.

The dominant risk is silent semantic corruption. Parser permissiveness converts
unsupported or ambiguously tokenized syntax into valid nodes or participants,
so all five failures still exit zero. Final geometry validation cannot detect a
missing IR edge or message by itself. Nested-group validation likewise accepts
two exactly coincident frames. Its floating-point geometry and host font metrics
are not compatible with llmaid's integer-coordinate contract despite stable
same-host output.

## Bounded ideas for llmaid

1. Add an incremental-stability mutation check: append one leaf and assert a
   bounded displacement of existing doubled-cell centers.
2. Keep stage-local structural reports for placement, ports, routing, and final
   geometry, naming distinct failure relationships.
3. Consider an optional pre-routing rank/order dump to complement final-Scene
   inspection.
4. Add IR-conservation checks: accepted input must preserve expected semantic
   counts and never synthesize undeclared participants from operator fragments.

Do not adopt floating-point coordinates, heuristic global objectives, or
coincident-frame acceptance.

## Artifact map

- `captures.json` — exact two-run case evidence
- `build-checks.json` — exact build, test, and version evidence
- `svg-summary.json` — derived semantic inventory of each SVG
- `environment.txt` — pinned toolchain and checkout metadata
