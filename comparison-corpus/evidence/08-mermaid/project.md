# 08 — Mermaid

## Acquisition and safety

| Field | Value |
|---|---|
| Canonical source | <https://github.com/mermaid-js/mermaid> |
| Commit | `19563d81ebbfd6cb7b97e285bafd986ed40df130` |
| Describe | `@mermaid-js/examples@1.3.0-266-g19563d81e` |
| Commit date | 2026-07-31 |
| Published package | `mermaid@11.16.0` |
| License | MIT |
| Comparison role | Official parser and semantic-output reference |

The root `prepare` lifecycle script runs Husky and a full monorepo build, so it
was deliberately not executed. The matching published package was installed
with `--ignore-scripts` in `/private/tmp` using a dedicated cache. `jsdom`
provided a local DOM. No corpus input was uploaded or submitted to a server.

## Reference method

Each source ran twice in a fresh Node process through the official surfaces:

1. `mermaid.parse(source)` for acceptance and type detection.
2. `mermaid.mermaidAPI.getDiagramFromText(source)` and diagram DB getters for a
   stable semantic inventory.
3. `mermaid.render(id, source)` when the jsdom environment supported it.

The harness used deterministic IDs and fixed text metrics. This item evaluates
official acceptance and semantic preservation, not browser geometry. Mindmap's
canvas renderer cannot run in bare jsdom, but its official parser and semantic
DB preserved the complete tree; queue 09 supplies browser SVG evidence.

## Result

| Case | Status | Official observation |
|---|---|---|
| `flow-pipeline` | `native_fail` | Raw `<Token>` is interpreted as HTML and disappears from the label |
| `flow-edge-labels` | `native_pass` | Labels, directions, terminals, and patterns survive |
| `flow-scanner` | `native_fail` | Inline `%%` in the semicolon-separated line is rejected |
| `flow-subgraph-endpoints` | `native_pass` | Nested groups, containment, and group endpoints survive |
| `flow-terminal-decorations` | `native_pass` | Circle, cross, and point decorations remain distinct |
| `flow-crossing-order` | `not_applicable` | Semantic inventory survives, but this run did not assess browser geometry |
| `sequence-core` | `native_pass` | Actor kind, alias, order, and response style survive |
| `sequence-compat` | `native_pass` | Numbering, activation, self-message, and operators survive |
| `sequence-controls` | `native_pass` | Loop, alt/else, nested opt, and message order survive |
| `state-core` | `native_pass` | Direction, alias, markers, and transitions survive |
| `class-relations` | `native_pass` | Classes, labels, patterns, and terminal kinds survive |
| `er-cardinalities` | `native_fail` | Unquoted multiword relationship labels are rejected |
| `mindmap-balanced` | `native_pass` | Ordered semantic tree survives |
| `timeline-sectioned` | `native_pass` | Title, sections, periods, and events survive |

Summary: **10 native passes, 3 native failures, and 1 not-applicable geometry
claim**. The three failures identify intentional llmaid compatibility
extensions: literal raw angle brackets, trailing inline comments in a statement
line, and unquoted multiword ER labels. They should be documented as extensions,
not described as official Mermaid syntax.

Thirteen complete captures were byte-identical. Class semantic output was
identical, but RoughJS varied its SVG outline control points. Official semantic
DBs provide a useful differential reference for endpoint decorations, ordered
sequence events, block boundaries, and node-edge inventories.

## Artifact map

- `captures.json` — two exact official semantic/render runs per case
- `summary.json` — counts, syntax departures, repeatability, and render scope
- `environment.txt` — pinned source/package integrity and isolated paths
