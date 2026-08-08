# 05 — Maid

## Acquisition

| Field | Value |
|-------|-------|
| Canonical source | <https://github.com/probelabs/maid> |
| Commit | `c30a4ec4fa77655ef6c89618480c864655bd0e54` |
| Describe | `c30a4ec` |
| Commit date | 2026-05-04 |
| Package version | `1.0.1` |
| License | ISC |
| Install | `npm install --ignore-scripts --no-audit --no-fund` with an isolated cache |
| Build | `npm run build` |
| Upstream tests | 103/103 baseline cases and 89/89 diagnostic-code cases passed |
| Native parser inputs | flowchart, pie, sequence, class, state |
| Unsupported pass-through | ER, mindmap, timeline, and other named Mermaid families |
| Compared output | Validation JSON plus the experimental SVG renderer where supported |
| Raw validation captures | [`captures.json`](captures.json) |
| Supplemental renderer captures | [`renderer-captures.json`](renderer-captures.json) |

The checkout, dependency cache, and staged evidence lived under
`/private/tmp`. Install scripts were disabled. No global install, browser,
Mermaid CLI comparison, PNG conversion, server, MCP process, or fix/write mode
was used. The checkout remained clean after install, build, and tests.

Maid is primarily a parser/validator comparison target, but it also claims an
experimental native renderer for flowchart, pie, sequence, class, and state.
For those types the result below requires the renderer to preserve the corpus
semantics; parser acceptance alone is recorded in the observation rather than
promoted to a pass. ER, mindmap, and timeline are intentionally accepted as
uninspected pass-through inputs, so they are `unsupported`, not false passes.

## Corpus result

| Case | Status | Validation | Repeated bytes | Exact observation |
|------|--------|-----------:|----------------|-------------------|
| `flow-pipeline` | `native_pass` | valid | stable | Validator and SVG graph preserve four nodes, three labeled directed edges, and LR order |
| `flow-edge-labels` | `native_fail` | error | stable | Rejects valid dotted labeled syntax at `retry` on line 3 |
| `flow-scanner` | `native_fail` | error | stable | Treats the first protected semicolon as redundant input on line 1 |
| `flow-subgraph-endpoints` | `native_fail` | valid | stable | Renderer graph creates a fifth phantom `workers` node and attaches both external edges to it instead of the nested frame |
| `flow-terminal-decorations` | `native_pass` | valid | stable | Renderer graph retains circle/cross at both ends and bidirectional arrow markers as structured fields |
| `flow-crossing-order` | `native_pass` | valid | stable | Renderer preserves both components and emits separated, non-crossing paths |
| `sequence-core` | `native_pass` | valid | stable | Preserves actor alias, participant order, labels, and solid/dotted messages |
| `sequence-compat` | `native_fail` | valid with warnings | stable | Applies final `autonumber 7 2` retroactively to every message, ignores the authored off interval, and warns against the wrong actors for `-` shorthand |
| `sequence-controls` | `native_fail` | valid | stable | SVG contains only `request`; nested `success` and `retry` messages disappear |
| `state-core` | `native_fail` | valid | stable | State labels and markers render, but all three authored transition labels disappear |
| `class-relations` | `native_pass` | valid | stable | Preserves five classes, four labeled relations, line styles, and relation-specific markers |
| `er-cardinalities` | `unsupported` | pass-through | stable | No ER parser or renderer; known Mermaid header is intentionally accepted without inspection |
| `mindmap-balanced` | `unsupported` | pass-through | stable | No mindmap parser or renderer; known Mermaid header is intentionally accepted without inspection |
| `timeline-sectioned` | `unsupported` | pass-through | stable | No timeline parser or renderer; known Mermaid header is intentionally accepted without inspection |

Summary: **5 native passes, 6 native failures, and 3 unsupported cases**.
Validation JSON and each supported renderer output were byte-identical across
two runs. Errors and warnings contain stable codes or parser locations and no
timestamps.

## High-value findings for llmaid

1. Maid's diagnostics attach stable codes, exact source locations, actionable
   hints, and an explicit safe-versus-heuristic autofix policy. Stable codes
   and hints are a useful agent interface idea even if llmaid retains its small
   no-autofix CLI.
2. Its compatibility-gap tables plus valid/invalid fixture split are a useful
   upstream-research pattern. llmaid's numbered behaviors and committed corpus
   provide stronger promises, while the external comparison corpus now fills
   the same evidence role across projects.
3. Parser acceptance and render correctness visibly diverge. The phantom group
   node, missing nested messages, and missing state labels all exit cleanly;
   llmaid's independent final-Scene inspection is the relevant safeguard.
4. Maid's flow renderer models `markerStart` and `markerEnd` independently for
   circle, cross, and bidirectional terminals. This corroborates llmaid's B40
   structured-endpoint design instead of suggesting a painter-only shortcut.
5. The sequence failures show why numbering state and activation stacks belong
   to ordered semantic events. A final global autonumber configuration cannot
   represent on/off/reseed intervals, and a `-` shorthand must deactivate the
   message source rather than the target.
