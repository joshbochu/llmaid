# llmaid

Mermaid in, clean deterministic terminal diagrams out.

`llmaid` is a small Rust binary for coding agents and developer workflows. It
turns the Mermaid people already write into readable Unicode diagrams without a
browser, a JavaScript runtime, color, or terminal-dependent output.

```mermaid
flowchart LR
  src[source] -->|scan| tok["Vec<Token>"] -->|parse| ast[Expr AST] -->|eval| val[Value]
```

```text
╭────────╮             ╭────────────╮              ╭──────────╮             ╭───────╮
│ source ├─── scan ───▶│ Vec<Token> ├─── parse ───▶│ Expr AST ├─── eval ───▶│ Value │
╰────────╯             ╰────────────╯              ╰──────────╯             ╰───────╯
```

## Quick start

Install from crates.io with Rust 1.88 or newer:

```sh
cargo install llmaid --locked
```

Cargo installs the executable in `$CARGO_HOME/bin` (normally
`~/.cargo/bin`). To upgrade or reinstall the latest published version:

```sh
cargo install llmaid --locked --force
```

To remove it:

```sh
cargo uninstall llmaid
```

Then render Mermaid from stdin or a file:

```sh
echo 'flowchart LR; prompt --> tokens --> answer' | llmaid
```

Render a file, select ASCII structural glyphs, or inspect it programmatically:

```sh
llmaid diagram.mmd
llmaid --ascii diagram.mmd
llmaid --width 72 diagram.mmd
llmaid --audit=json diagram.mmd
llmaid --inspect=json diagram.mmd
```

Diagram output is written only to stdout. Warnings and repairable, source-aware
parse errors go to stderr, so the normal output is safe to pipe into Markdown,
logs, and agent responses.

## What is supported

`llmaid` intentionally implements focused, tested Mermaid slices:

- Flowcharts in `LR`, `RL`, `TB`, and `BT`, including labels, common shapes,
  forks and merges, cycles, parallel edges, and subgraph frames.
- Sequence diagrams with participants, messages, notes, activations, and nested
  `loop`, `alt` / `else`, and `opt` fragments.
- Flat state diagrams, class diagrams, and entity-relationship diagrams.
- Ordered plain-label mindmaps and chronological timelines.

Known Mermaid document types outside those slices fail directly instead of
being silently reinterpreted. See [MATRIX.md](MATRIX.md) for the exact coverage
boundary, [BEHAVIORS.md](BEHAVIORS.md) for user-facing contracts, and
[INSPECTION.md](INSPECTION.md) for the human-readable verification design,
agent decision policy, schema, worked examples, and extension workflow.

## Rendering guarantees

- The same input and flags produce byte-identical output.
- Layout, routing, and painting use integer terminal-cell coordinates.
- Labels never truncate. Under width pressure, spacing compacts and labels wrap
  at word boundaries; intrinsically wide content may exceed the requested
  target rather than lose information.
- Unicode text is measured and painted as extended grapheme clusters, including
  combining marks, CJK text, and emoji ZWJ sequences.
- Checked rendering rejects damaged borders, overwritten text, incomplete
  paths, and edges crossing unrelated nodes before anything is written.
- Raw terminal controls are rejected with a source line; closed downstream
  pipes exit cleanly.

`--inspect=json` emits deterministic `llmaid.inspect.v1`: normalized semantic
geometry, exact terminal rows, and typed invariant, preference, and budget
checks. Checks report `pass`, `fail`, or `not_applicable`; failures name the
affected elements and exact integer witnesses. Unsupported aesthetic
compositions are explicit in `unclassified` rather than silently passing.
This is the primary agent self-verification interface.

An agent should require `summary.invariant_failed_checks == 0`, inspect any
nonzero `summary.quality_failed_checks`, and treat `unclassified` as a request
for human review or a new topology-specific predicate—not as proof of quality.
Budget failures are reported separately because labels are allowed to exceed a
target width rather than truncate.

The complete rationale and trust model—including how semantic parsing, the
shared final Scene, independent evaluation, exact raster rows, reviewed
goldens, generated cases, and damage mutations work together—is documented in
[INSPECTION.md](INSPECTION.md).

`--audit=json` remains the smaller, backward-compatible `llmaid.audit.v1`
geometry and fit report. It is useful for existing consumers; its bytes and
schema are separate from semantic inspection.

## Command line

```text
llmaid [OPTIONS] [FILE]

--ascii        ASCII structural glyphs; label text stays unchanged
--width <N>    target output width (default: 100)
--strict       treat warnings as errors
--audit=json   output a machine-readable geometry audit
--inspect=json output semantic geometry, typed quality checks, and raster rows
--help         print help
--version      print the version
```

With no `FILE`, or with an explicit `-`, input is read from stdin. The default
width is fixed rather than inferred from a TTY so renders remain reproducible.

## Development

```sh
cargo build --release
cargo test --all-targets
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
python3 -m unittest scripts/test_review_gallery.py
cargo test --test inspection
```

Rendering aesthetics are part of the specification. Use
`./scripts/show-gallery.sh` for a live terminal gallery or
`./scripts/review-gallery.py --serve` for the browser review carousel.
External comparison work starts from the deduplicated
[37-project reference catalog](reference-projects.md) and records reproducible
commands, outputs, failures, and review notes in the
[comparison corpus](comparison-corpus/).
The completed direct-Mermaid synthesis and ranked next actions are in
[Tier A findings](comparison-corpus/FINDINGS.md).

Start with [AGENTS.md](AGENTS.md) for architecture and working conventions,
[DESIGN.md](DESIGN.md) for the rendering thesis, and [CHANGELOG.md](CHANGELOG.md)
for decisions.

## License

MIT. See [LICENSE](LICENSE).
