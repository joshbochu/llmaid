# Handoff — llmaid

Last updated: 2026-08-03 — the compatibility stack and direct-Mermaid comparison tier are complete.

## What this project is

`llmaid` renders Mermaid as clean, deterministic Unicode diagrams in the
terminal. **Agents create and self-debug; humans look at the visuals.**

Thesis: diagon's alignment correctness + termiflow's aesthetic, behind Mermaid
syntax, in one fast Rust binary — expanding toward multi-type Mermaid breadth
without losing glance quality.

## Read order

1. `AGENTS.md` — commands, modules, invariants, conventions
2. `DESIGN.md` — v1 design thesis and architecture
3. `INSPECTION.md` — agent self-verification schema and workflow
4. `ROADMAP.md` — phased plan (what to build next)
5. `MATRIX.md` — capability × tool coverage checklist
6. `BEHAVIORS.md` — shipped contracts B1–B43
7. `CHANGELOG.md` — decisions and evidence log

## Current state

**Contracts B1–B43 + Phase 0–4 current scope + Phase 6 hardening,
the first Phase 7 quality gates, and the six-commit compatibility stack are landed.**

- Pipeline: parse → flow layout → route into signed `Scene` → pure canvas render
- Diagram dispatch: flowcharts retain their established pipeline; the sequence
  engine is split into `sequence/{ir,parse,layout,dump}.rs`, owns its semantic
  IR/layout, and joins at the shared `Scene` boundary
- Core sequence diagrams: declared/implicit participants and actors, padded
  headers, dotted lifelines, ordered messages/notes/activation events, `->>`
  messages, `-->>` returns, left/right/over notes, balanced activation bars,
  and nested framed `loop`, `alt` / `else`, and `opt` controls
- Core design-doc diagrams: flat state machines with aliases/markers/labeled
  transitions; classes with members, UML relation operators, multiplicities,
  and labels; ER entities with typed attributes, PK/FK/UK markers, comments,
  cardinalities, and identifying/non-identifying relations
- Core mindmaps: `mindmap` dispatch, one two-space-indented root, plain
  descendants, stable sibling order, canonical `root((label))` label support,
  and distinct line-specific errors for malformed indentation, missing parents,
  multiple roots, deferred syntax, and terminal controls; shared text painting
  preserves combining marks and emoji ZWJ graphemes
- Reusable tree geometry: independent integer-grid ordered-tree layout with
  left-to-right depth columns, exact parent/child-span centering, shared
  arrowless trunks, Unicode measurement, width fallback, and shared-Scene output
- Core timelines: `timeline` dispatch, optional title, ordered free-text
  periods, inline/continuation events, and named containing sections with
  strict line-specific diagnostics for orphan/empty/malformed placement
- Reusable temporal geometry: independent string-free integer-grid ranks,
  measured leading/trailing slots, fixed chronological spine, exact event
  attachments, and source-ordered separated band rectangles. Calendar/date
  arithmetic and gantt bars remain deferred
- Timeline visual grammar: right-aligned period text and one-sided event
  branches use a compact changelog rail; diagram titles center on the common
  spine without stretching unequal label columns, every odd-width connector
  stroke has that spine at its exact midpoint, every label keeps a visible
  blank cell from its connector, section frames contain all assigned content,
  and B9 wraps before the documented over-width fallback. Phase 4.1 mindmap
  visuals and contracts remain byte-identical
- Typed boxed adapter: state/class/ER retain independent semantic IR and join
  the established integer layered geometry only when lowering to `Scene`
- Design-doc visual grammar: class headers/members use compartments; UML
  aggregation/composition/inheritance/realization semantics use endpoint
  diamonds/arrows/triangles; ER attributes use aligned table rows/columns and
  zero/one/many glyphs attach at relationship endpoints in Unicode and ASCII.
  Layout reserves one connector cell between boxes and adornments and between
  paired cardinality marks, matching the accepted Phase 3.4 gallery review
- Sequence visual grammar: calls end with a filled arrow at the destination
  lifeline (`────▶┊`); returns begin at the destination with a thin arrow
  (`┊←────`); active messages attach to the nearest bar boundary; ASCII uses
  `-->:` and `:<--`, retaining dotted lifelines
- Sequence message labels use the occupied-cell center formula, eliminating a
  systematic one-cell left bias found by the independent semantic inspector
- `Scene` owns complete paths, arrows, label positions, normalization, and exact bounds
- **Subgraphs:** titled frames around members (B15); interior title band +
  spacious pad; nested parent tracked
- Edge labels: padded on-shaft (` scan `); TB/BT labels beside vertical runs
- Multiline flow edge labels reserve their complete geometry in every
  direction and across forward, parallel, merge, feedback, and self-loop lanes
- Directions: LR/RL/TB/BT with goldens
- CLI: `--ascii` changes structural glyphs but not labels; `--width N` (target,
  default 100), `--strict`, `--audit=json`, `--inspect=json`; input selection is exactly one
  FILE/`-`; parse errors include source lines; unsupported Mermaid headers fail
  directly; closed stdout pipes exit cleanly; normal rendering is
  invariant-checked and exits 70 without stdout on an internal geometry failure
- Tests: behavior + IR/render goldens + B14/B16 scene invariants + exact
  topology-aware quality contracts (`tests/quality.rs`)
- Quality audit: `cargo run -q --example symmetry` reports hard failures,
  doubled-cell relational residuals, crossings, bends, and wire length
- CLI audit: `--audit=json` emits byte-stable `llmaid.audit.v1` for every
  shipped type with normalized bounds/counts and named invariant violations;
  mindmaps report exact level counts, timelines report semantic period/event
  counts plus chronological ranks, and flowcharts add the geometry metric
  vector plus exact named quality/fit witnesses
- Semantic inspection: `--inspect=json` emits byte-stable
  `llmaid.inspect.v1` from the final normalized Scene. It includes semantic
  element identities and geometry, exact raster rows, invariant/preference/
  budget classes, applicability and status, per-element failure witnesses, and
  explicit unclassified compositions. `llmaid.audit.v1` remains unchanged.
- Quality gates: `tests/inspection.rs` requires every applicable invariant and
  preference to pass over all reviewed goldens; generated suites gate semantic
  invariants across broad topology spaces; mutation tests prove shifted or
  damaged final geometry is detected independently of layout intermediates
- External comparison: `comparison-corpus/` completes all nine direct-Mermaid
  surfaces with 126 pinned case results and a syntax-profile ledger. At stack
  head all 14 llmaid cases render with zero invariant or applicable preference
  failures; one class composition exceeds the 100-column fit target and eight
  topology compositions remain explicitly unclassified. `FINDINGS.md` explains
  why the catalog is a selective evidence funnel rather than a leaderboard.
- Generated coverage: all 71 non-empty forward DAGs on 2–4 nodes render in all
  four directions (284 cases); opposite directions have exact audit signatures
- Generated design coverage: 40 state/class/ER direction renders verify
  invariants, determinism, ASCII purity, semantics, and opposite envelopes
- Generated hierarchy coverage: all 197 ordered tree shapes through seven
  nodes plus deep, wide, mixed, Unicode, tight-width, and ASCII cases verify
  determinism, source order, label survival, and Scene invariants
- Generated timeline coverage: all 170 small combinations of one-to-four
  periods, one-to-two events, and section-cut masks plus deep, broad, Unicode,
  long-label, tight-width, determinism, ASCII, and same-width metamorphic cases
- Guarantee boundary: engine-wide grid/determinism rules and scene invariants
  are distinct from topology-specific aesthetic contracts. Known chains,
  forks, merges, eligible diamonds, group boundaries, and ordered tree spans
  have exact tests; goldens do not prove arbitrary unclassified topologies beautiful. See
  `DESIGN.md` "Quality guarantee model."
- Eligible distinct-peer forks/merges keep natural-size boxes and use centered
  shared external tracks; vertical channels reserve only measured geometry
- Group frames retain visible clearance, merge crossing line bits into their
  borders, and keep titles clear of entering/exiting routes
- Width fallback wraps whole words with an eight-column readability floor;
  developer identifiers and structured class/ER columns remain intact
- Equal-width vertical chains resolve odd/even text parity with a deterministic
  right bias toward the shared arrow column; flipped chains choose width parity
  from the terminal/top label
- Visual review: `./scripts/review-gallery.py --serve` opens the browser carousel workflow.
  Arrow keys move between cases, Enter marks OK, and Space marks No and focuses
  notes. Browser saves are case-scoped and `.llmaid-review.json` is agent-facing
  annotation state: only cases with notes are persisted there. The Python cell
  painter preserves terminal widths for CJK and emoji. Use the same script's
  terminal slideshow for the final font/glyph-fidelity check on flagged cases.
- Regenerate goldens: `UPDATE_GOLDEN=1 cargo test`
- Release hygiene: `README.md`, Rust 1.88 metadata, and Linux/macOS/Windows CI
  are present; package metadata declares the repository's MIT license

## Next steps (from ROADMAP)

1. Remaining agent diagnostics, especially machine-readable parser errors
2. Publish per-type examples plus the checked-in visual gallery
3. Evaluate additional release channels only after crates.io usage shows demand

`gitGraph` and its complete tested vertical slice are parked on
`codex/git-todo-later` at commit `7f2989b`. Phase 5 charts and boards are also
parked until concrete demand justifies additional terminal visual grammars.

Track detail in `ROADMAP.md`; tick coverage in `MATRIX.md`.

### Suggested next pickup

Publish per-type examples plus the checked-in visual gallery. Keep future
rendering polish topology-specific: reproduce the case as an exact geometry
predicate, add the failing quality test, improve the renderer, and accept a new
golden only after terminal review.

## Quality bar

```
╭────────╮             ╭────────────╮              ╭──────────╮
│ source ├─── scan ───▶│ Vec<Token> ├─── parse ───▶│ Expr AST │
╰────────╯             ╰────────────╯              ╰──────────╯
```

Rounded, labels on the arrow with spaces, nothing truncated. Eyeball
`tests/cases/*.mmd` when unsure.

## Local comparison tools

The ordered 37-project inventory lives in
[`reference-projects.md`](reference-projects.md). Use
[`comparison-corpus/`](comparison-corpus/) for new comparisons so versions,
commands, raw output, failures, and review notes remain reproducible instead of
becoming unstructured matrix anecdotes.

- termiflow: `tw` (`~/.cargo/bin/tw`)  
- diagon: `node ~/dev/lox-rs/tools/diagon.mjs <seq|tree|math|table|frame|dag|grammar>`  
- graph-easy: `PERL5LIB=~/perl5/lib/perl5 ~/perl5/bin/graph-easy`  
- termaid: `uvx --from termaid termaid`  
  Phase 4.2 compared against termaid 0.7.1: retain its compact rail idea, not
  its ambiguous continuation ownership, non-containing sections, or loose
  width semantics.
