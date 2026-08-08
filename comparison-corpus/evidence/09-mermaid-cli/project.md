# 09 — Mermaid CLI

## Acquisition and execution

| Field | Value |
|---|---|
| Canonical source | <https://github.com/mermaid-js/mermaid-cli> |
| Commit | `111e0349a231308a0d54b4264d847f1d0852d9cb` |
| Describe | `11.16.0-12-g111e034` |
| CLI / Mermaid | `11.16.0` / `11.16.0` |
| Puppeteer / browser | `25.2.1` / Chrome `151.0.7922.76` |
| License | MIT |
| Interface | Native Mermaid text to browser SVG |

Package metadata, lockfile, license, entry points, request interceptor, Docker
files, and scripts were inspected first. Puppeteer's browser download was
disabled during install; the CLI used the already installed Chrome via an
explicit config. No icon packs, URLs, uploads, server, Markdown rewriting, or
PNG/PDF paths were used. Mermaid modules and CSS were served locally by the
CLI's request interceptor.

Every case ran twice with quiet SVG output and a fixed SVG ID.
`captures.json` retains commands, streams, exits, timings, SVG bytes, hashes,
and repeats. `svg-semantic-summaries.json` records compact root metadata,
element/semantic counts, visible text, and repeat equality.

## Result

| Case | Status | Observation |
|---|---|---|
| `flow-pipeline` | `native_fail` | Structure renders, but `Vec<Token>` silently becomes `Vec` |
| `flow-edge-labels` | `native_pass` | Labels, styles, terminals, and parallel routes survive |
| `flow-scanner` | `native_fail` | Official parser rejects the comment sequence; exit 1 |
| `flow-subgraph-endpoints` | `native_pass` | Nested containment and boundary attachment survive |
| `flow-terminal-decorations` | `native_pass` | Circle, cross, and bidirectional terminals survive |
| `flow-crossing-order` | `native_pass` | Both components render without crossings |
| `sequence-core` | `native_pass` | Alias, order, directions, and styles survive |
| `sequence-compat` | `native_pass` | All 15 messages/operators and numbering semantics survive |
| `sequence-controls` | `native_pass` | Nested loop/alt/else/opt semantics survive |
| `state-core` | `native_pass` | Alias, markers, direction, and transitions survive |
| `class-relations` | `native_pass` | Relations survive; rough outline bytes vary |
| `er-cardinalities` | `native_fail` | Official parser rejects the first multiword label line; exit 1 |
| `mindmap-balanced` | `native_pass` | Hierarchy, order, and balanced placement survive |
| `timeline-sectioned` | `native_pass` | Chronology and correctly spanning sections survive |

Summary: **11 native passes and 3 native failures**. There were no final
browser or CLI infrastructure failures. Thirteen cases were byte-stable; class
semantics and root geometry were stable while RoughJS control points varied.

The strongest browser references are complete sequence operator semantics,
nested sequence controls, nested-group boundary traversal, endpoint terminals,
and timeline section spans. Official output is not an infallible oracle: it
silently loses raw angle-bracket text, rejects two forgiving llmaid inputs, and
is not universally byte-deterministic.

## Artifact map

- `captures.json` — exact two-run CLI/SVG evidence
- `svg-semantic-summaries.json` — compact semantic and geometry inventories
- `environment.txt` — pinned source, dependency, browser, and commands
