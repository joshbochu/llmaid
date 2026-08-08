# 01 — mermaid-ascii

## Acquisition

| Field | Value |
|-------|-------|
| Canonical source | <https://github.com/AlexanderGrooff/mermaid-ascii> |
| Commit | `bfea4e16cc1d7e96a4df631d6de79f5c8665c58d` |
| Describe | `1.4.0-38-gbfea4e1` |
| Commit date | 2026-07-30 |
| License | MIT |
| Build | `go build -o mermaid-ascii .` |
| Upstream tests | `go test ./...` passed |
| Version flag | Not provided; `--version` exits 1 and prints help |
| Native inputs | Mermaid flowchart, sequence, and ER subsets |
| Unsupported corpus families | state, class, mindmap, timeline |
| Raw captures | [`captures.json`](captures.json) |

The checkout and Go caches lived under `/private/tmp`. No web server, install
target, package script, or repository-local third-party cache was used.

## Corpus result

| Case | Status | Exit | Repeated bytes | Exact observation |
|------|--------|-----:|----------------|-------------------|
| `flow-pipeline` | `native_pass` | 0 | stable | Preserves four nodes, three labeled edges, and left-to-right order |
| `flow-edge-labels` | `native_fail` | 0 | stable | Dotted, thick, and undirected edge statements become literal boxed node labels |
| `flow-scanner` | `native_fail` | 1 | unstable | Rejects the semicolon-rich quoted line; fatal stderr includes wall-clock time |
| `flow-subgraph-endpoints` | `native_fail` | 0 | stable | Creates a phantom `workers` node and moves `Publish` inside the nested frame |
| `flow-terminal-decorations` | `native_fail` | 0 | stable | Circle/cross statements become node labels; their endpoint semantics disappear |
| `flow-crossing-order` | `native_pass` | 0 | stable | Preserves both components and renders their six edges without a crossing |
| `sequence-core` | `native_fail` | 1 | unstable | Rejects the actor alias `actor API as Application API` |
| `sequence-compat` | `native_fail` | 1 | unstable | Rejects target activation shorthand at `Worker-->>-API` |
| `sequence-controls` | `native_pass` | 0 | stable | Preserves nested loop, alt/else, opt, messages, and participant order |
| `state-core` | `unsupported` | — | — | No state diagram parser or documented claim |
| `class-relations` | `unsupported` | — | — | No class diagram parser or documented claim |
| `er-cardinalities` | `native_pass` | 0 | stable | Preserves five entities, four labels, identifying style, and endpoint cardinalities |
| `mindmap-balanced` | `unsupported` | — | — | No mindmap parser or documented claim |
| `timeline-sectioned` | `unsupported` | — | — | No timeline parser or documented claim |

Summary: **4 native passes, 6 native failures, and 4 unsupported cases**.
All successful outputs were byte-identical across two runs. The three parser
failures were semantically repeatable but not byte-identical across seconds
because Logrus prefixes fatal stderr with the current timestamp.

## High-value findings for llmaid

1. mermaid-ascii already has broad nested sequence-fragment and ER coverage;
   those are meaningful quality references rather than unsupported surfaces.
2. Its permissive flowchart fallback can turn unknown edge syntax into valid
   node text while exiting successfully. llmaid's explicit semantic IR and
   final-Scene checks correctly prevent that class of silent success.
3. Subgraph containment alone is insufficient: an edge whose ID names a group
   needs semantic frame attachment, matching llmaid B39.
4. Timestamped diagnostics make exact agent retries and snapshot comparison
   harder even when the parse error itself is stable.
5. The simple pipeline output is compact and highly readable. Its larger
   default node padding is a useful gallery comparison, not an automatic
   improvement for llmaid's width-sensitive contract.
