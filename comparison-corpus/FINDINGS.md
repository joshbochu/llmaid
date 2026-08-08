# Tier A findings

Tier A asks a narrow question: what do direct Mermaid implementations and the
official reference preserve or lose on the same 14 committed llmaid inputs?
It is complete for all nine queued surfaces. The raw 126 rows are in
[`results.csv`](results.csv); pinned commands, outputs, hashes, and review notes
are under [`evidence/`](evidence/).

## Snapshot

| Queue | Surface | Pass | Fail | Unsupported | N/A | Not run |
|---:|---|---:|---:|---:|---:|---:|
| 01 | mermaid-ascii | 4 | 6 | 4 | 0 | 0 |
| 02 | beautiful-mermaid | 3 | 9 | 2 | 0 | 0 |
| 03 | mermaid-rs-renderer | 9 | 5 | 0 | 0 | 0 |
| 04 | Selkie | 6 | 8 | 0 | 0 | 0 |
| 05 | Maid | 5 | 6 | 3 | 0 | 0 |
| 06 | Craft Agents Mermaid | 0 | 0 | 2 | 0 | 12 |
| 07 | UDiagram text | 3 | 9 | 2 | 0 | 0 |
| 08 | Mermaid semantic API | 10 | 3 | 0 | 1 | 0 |
| 09 | Mermaid CLI SVG | 11 | 3 | 0 | 0 | 0 |

These counts are evidence indexes, not a leaderboard. Mermaid API and Mermaid
CLI are two views of the same semantic engine. Craft and UDiagram are hosted
integrations with credited beautiful-mermaid/mermaid-ascii lineage. Maid's
declared surface is partly validation rather than terminal rendering. Summing
passes across those rows would double-count implementations and compare unlike
product roles.

The three official Mermaid failures are deliberate llmaid compatibility
extensions, now explicit in `cases.csv`:

- preserve raw angle-bracket developer labels such as `Vec<Token>`;
- accept a quote/entity-aware trailing `%%` comment in a statement line;
- accept unquoted multiword ER relationship labels.

Official-conforming inputs remain the compatibility reference. Extension cases
test llmaid's forgiving contract and must not be used to claim that official
Mermaid itself is broken.

## What the first stack already accomplished

The corpus independently validates the six-change compatibility stack rather
than creating six more renderer tasks:

1. **Statement scanning is a real differentiator.** All eight executed external
   surfaces fail `flow-scanner`, including Mermaid 11.16.0. Commit `165608d`
   intentionally implements a documented forgiving extension with stable IR.
2. **Subgraph endpoints were an official-only strength.** Before llmaid's change,
   only the two official Mermaid surfaces pass the nested boundary case. Commit
   `bef3c55` adds terminal group attachment without phantom nodes and verifies
   the final frame boundary independently.
3. **Endpoint decorations are frequently collapsed.** Half the executed
   surfaces lose circle, cross, or duplex meaning. Commit `d835e41` retains
   those semantics through IR, routing, Scene, Unicode, and ASCII.
4. **Crossing reduction is a baseline expectation.** All seven geometry-reviewed
   executed surfaces pass the selected avoidable-crossing case. The Mermaid
   semantic API preserves its node/edge inventory but is not counted because
   that run deliberately did not assess browser geometry. Commit `d859612`
   makes llmaid retain the best observed barycenter ordering without changing
   equal/worse legacy layouts.
5. **Full sequence operators are unusually hard.** Only the official Mermaid
   API/CLI preserve the complete 15-message compatibility case. Commit
   `d7418c4` gives llmaid the same bounded operator, numbering, and activation
   semantics in deterministic terminal geometry.
6. **Resource limits remain architectural hardening.** They are not meaningfully
   scored by these visual cases, but commit `56687b5` prevents comparison or
   agent-generated input from turning into unbounded allocation.

At stack head `d7418c4`, llmaid accepts and renders all 14 cases. The checked-in
[`llmaid-baseline.json`](llmaid-baseline.json) records zero invariant failures
and zero applicable quality-preference failures. The class case exceeds the
100-column target by 16 columns; this is a fit decision, not structural damage,
because labels may not truncate. Eight compositions are explicitly
`unclassified`, not implicit aesthetic passes.

## Reusable ideas, ranked

### P0 — Preserve semantic conservation

Keep exact IR goldens and behavior tests as the primary defense against the most
common external failure: a parser exits zero but silently invents a node,
participant, or label, or drops an edge/message. The corpus supplies concrete
negative witnesses from mermaid-rs-renderer, beautiful-mermaid, Selkie, Maid,
and UDiagram. A new public IR flag is unnecessary unless an agent consumer
demands it; internal deterministic dumps already guard this seam.

The next diagnostics commit should make parser failures machine-readable with
stable codes, source lines, expectations, and repair hints. Maid's separation of
diagnostic code, exact hint, and safe-versus-heuristic repair is useful. Keep
llmaid's current source-aware text errors for humans and add a machine surface
without introducing a broad CLI framework dependency.

### P1 — Classify currently unknown quality

Add exact predicates only where a topology is eligible and a final-Scene
mutation can prove evaluator independence:

1. parallel/antiparallel flow edge-label separation (four current unknowns);
2. sequence note/activation spacing (one unknown);
3. boxed state/class/ER relation composition (three unknowns).

Do not create a scalar score. Do not turn inapplicable compositions into passes.
Review the 116-column class case as a separate width-fit problem and prefer a
deterministic alternate arrangement only if terminal review shows it improves
readability without truncation.

### P1 — Improve the local review loop

Craft and UDiagram contribute product ideas more than renderer architecture:
source/output adjacency, independent pane failures, edit-a-copy, syntax-labeled
gallery groups, local-only persistence, download, and aggregate timing. A
bounded review-tool commit can place source, terminal raster, and exact
`--inspect=json` failures together without changing renderer output.

### P2 — Use Tier B selectively

Tier B contains 19 text-diagram systems, but most do not accept Mermaid. Running
all 14 native cases against them would manufacture `unsupported` rows. Compare
only a small translated corpus and inspect the component each project is good
at:

- Graph::Easy / D2: layered layout, groups, and edge routing;
- PlantUML / TextArt / text-diagram: sequence and design-document grammar;
- Diagon / GOAT / svgbob: terminal glyph composition and rasterization;
- Kroki: renderer dispatch and failure isolation.

Promote an idea only when it closes a reproduced llmaid gap with a behavior,
golden, exact predicate, or review-tool contract. Tier C is an editor/agent UX
catalog and should be sampled for workflows, not scored as a renderer corpus.

## Decision

The 37-project catalog is a funnel, not 37 mandatory rewrites. Tier A has
already justified and validated the compatibility stack. The next highest-value
work is machine-readable parser diagnostics and topology-specific closure of
the eight known quality unknowns. Further project review should be pulled by a
specific llmaid gap, not by queue length alone.
