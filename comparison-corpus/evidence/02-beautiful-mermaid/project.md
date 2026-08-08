# 02 — beautiful-mermaid

## Acquisition and safety

| Field | Value |
|---|---|
| Canonical source | <https://github.com/lukilabs/beautiful-mermaid> |
| Commit | `2ac8bbbb060ca0a65a6a21f3200bd99b1587b488` |
| Describe | `v1.1.3-12-g2ac8bbb` |
| Commit date | 2026-05-06 |
| Package version | `1.1.3` |
| License | MIT |
| Interface | Synchronous TypeScript library API; no packaged CLI |
| Primary comparison API | `renderMermaidASCII(text, { colorMode: 'none' })` |
| Claimed terminal families | flowchart, state, sequence, class, ER, XY chart |
| Unsupported corpus families | mindmap, timeline |

The checkout, Bun dependency cache, `node_modules`, build output, harness, and all captures are under `/private/tmp`. The llmaid worktree was not edited. Before execution, `package.json`, the lockfile, source tree, and lifecycle/script surface were inspected. There are no install lifecycle scripts. The documented build invokes local `tsup`; no server, deploy script, editor, or site generator was run.

Install used `bun install --frozen-lockfile --cache-dir /private/tmp/llmaid-corpus-02-bun-cache`. Because the first link did not create `node_modules/.bin`, the same locked install was repeated with `--force`; it installed 99 packages. Final upstream verification was captured exactly: 711 tests passed and `bun run build` succeeded. See `upstream/captures.json`.

## Capture method

`render.ts` is a minimal adapter over the documented public API. Each committed corpus input was copied byte-for-byte to `inputs/`, invoked in a fresh Bun process twice, and captured with command vector, cwd, SHA-256, exit, signal, elapsed time, stdout, and stderr in `captures.json`. `TERM=dumb`, `COLORTERM=''`, and `NO_COLOR=1` were fixed, and `colorMode: 'none'` explicitly prevented ANSI variability.

The same inputs were also rendered twice through `renderMermaidSVG` into `svg-captures.json`. Those SVGs are **not terminal-equivalent results** and do not determine the statuses below. They are a supplementary rich-output control used to distinguish shared-parser loss from defects introduced by the terminal renderer.

All ASCII captures, including errors, were byte-identical across repetitions. All SVG controls were also byte-identical. Successful process times were roughly 130–147 ms per fresh Bun invocation; this includes runtime startup and harness import, so it is not a renderer-only benchmark.

## Corpus result

| Case | Status | Exact observation |
|---|---|---|
| `flow-pipeline` | `native_pass` | Four nodes, three edge labels, and LR order survive in a compact single-rank raster |
| `flow-edge-labels` | `native_fail` | Exits 0 but antiparallel labels collide as `scany`; `retry` disappears and terminal/style semantics overlap |
| `flow-scanner` | `native_fail` | Exits 1: the semicolon-rich one-line source is treated as the full header and rejected |
| `flow-subgraph-endpoints` | `native_fail` | Exits 0 but creates a phantom `workers` node and moves `Publish` inside `Workers` |
| `flow-terminal-decorations` | `native_fail` | Exits 0 but circle/cross relations disappear; only `C <--> D` is visible |
| `flow-crossing-order` | `native_pass` | Six nodes and four edges survive as two components without a visible crossing |
| `sequence-core` | `native_pass` | Alias, participant ordering, message order, and solid/dashed lines survive cleanly; actor kind has no distinct terminal shape |
| `sequence-compat` | `native_fail` | Exits 0 but duplex operators create phantom `Client<<` and `API<<` actors; autonumber, activation, and cross terminals vanish |
| `sequence-controls` | `native_fail` | Labels/messages survive, but `[retryable]` is visually ordered before `[rejected]` and nested frame borders are malformed |
| `state-core` | `native_fail` | Exits 0 but retry disappears, `request received` is damaged, and start-state geometry is malformed |
| `class-relations` | `native_fail` | Exits 0 but routes overwrite `Worker`, `calls`, and `owns`; the intended UML relationships are not legible |
| `er-cardinalities` | `native_fail` | Exits 0 but the C-D `many` relation disappears and other labels are visibly truncated/overwritten |
| `mindmap-balanced` | `unsupported` | No documented/parser claim; negative control rejects `mindmap` |
| `timeline-sectioned` | `unsupported` | No documented/parser claim; negative control rejects `timeline` |

Summary: **3 native passes, 9 native failures, and 2 unsupported cases**.

## Parser loss versus terminal-only loss

The SVG controls make several boundaries concrete:

- Both surfaces reject the one-line scanner case, drop the circle/cross relations, create phantom duplex actors, and omit the ER C-D `many` relation. Those are shared detection/parser limitations.
- SVG retains separate `scan`, `retry`, and `emit` labels where terminal output overlaps them; retains the state `retry` transition; retains all four class labels/marker types; and avoids the terminal-only phantom `workers` text node. These are terminal lowering/layout/painting defects.
- SVG's different medium allows theming, font metrics, and richer markers. It is useful as an internal differential oracle, but an SVG that preserves semantics does not make a corrupted terminal raster a pass.

## Rendering strengths

- The simple pipeline is unusually compact and readable: labeled links run through a single row without expanding the canvas vertically.
- Sequence aliases and long actor labels size cleanly, and solid versus dashed messages remain visually distinct in the core case.
- Unicode and strict ASCII modes share one API, with configurable padding and explicit no-color output.
- Output is deterministic across fresh processes for every tested success and failure.
- A role canvas separates raster characters from semantic color roles, enabling ANSI/HTML theming without changing geometry.
- Upstream has focused validators against diagonal line glyphs and a substantial fast suite (711 passing tests).

## Risks and silent corruption

The most consequential behavior is successful exit after semantic loss. Unknown or partially recognized edge operators may disappear, overlap, or become phantom actors/nodes. Content can be painted over (`Wo┊ker`) or clipped (`exactl`, `at lea`) while the call still returns a string. Most successful multi-line rasters also retain trailing spaces on many rows, unlike llmaid's output contract.

The ER and class examples show that parser success and presence of all source labels are insufficient: the final raster needs independent checks for text overwrite, relationship count, endpoint decorations, and label completeness. Nested sequence frames likewise require containment/order assertions, not only parser IR tests.

## Concrete ideas llmaid could copy

1. Add an optional semantic role plane alongside the character canvas. It would permit terminal theming or machine inspection without allowing color concerns into layout and would preserve deterministic geometry.
2. Expose padding controls only if they can remain a library/API concern; beautiful-mermaid's `paddingX`, `paddingY`, and `boxBorderPadding` are useful for comparative gallery tuning.
3. Add a topology-independent forbidden-diagonal-glyph invariant. Upstream explicitly scans output for diagonal characters; llmaid can make the same promise cheaply if it matches the desired orthogonal-only style.
4. Use differential engine checks where two render paths share a parser: compare semantic node/edge/label inventories before medium-specific lowering. The SVG controls here immediately localize several terminal-only regressions.
5. Keep separate terminal engines for sequence/class/ER, but require all of them to lower into the shared final `Scene` and pass text-overwrite/terminal invariants. The specialized layouts are productive; bypassing shared quality gates is what makes the corruption silent.

Do not copy the compact pipeline by shrinking gaps blindly: its dense edge-label placement is excellent on a chain but fails badly for antiparallel labels. A topology eligibility condition should precede any similar compaction rule.

## Artifact map

- `captures.json` — exact primary terminal commands and both repetitions
- `svg-captures.json` — exact supplementary SVG commands and both repetitions
- `upstream/captures.json` — exact final upstream test/build captures
- `review.json` — machine-readable classifications and cross-surface findings
- `environment.txt` — pinned environment and source hashes
