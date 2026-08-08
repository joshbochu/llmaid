# 06 — Craft Agents Mermaid

## Acquisition

| Field | Value |
|---|---|
| Canonical surface | <https://agents.craft.do/mermaid> |
| Access date | 2026-08-03 America/Vancouver (response: 2026-08-04 03:53:31 UTC) |
| HTTP result | 200, `text/html; charset=utf-8` |
| Surface name | Beautiful Mermaid by Craft |
| Stage shown | Early preview, actively evolving |
| Immutable version | Not exposed |
| Page SHA-256 | `95b13fdced6b8803de84a7cb81938ef6be7fac0f8668925b143d5709d51b8df9` |
| License on hosted page | Not stated; page links the open-source `beautiful-mermaid` project |
| Authentication | Not attempted or required for public inspection |
| Corpus upload | None |

The server exposed neither an ETag nor Last-Modified header, and the page
contained no version string. The page hash is therefore immutable evidence of
the bytes observed on the access date, not a stable release identifier.

## Public product shape

This URL is a public interactive sample gallery/editor, not a documented CLI,
API, or conversational agent endpoint. It advertises dual SVG and ASCII output,
16 themes, and sample groups for flowchart, state, sequence, class, ER, and XY
chart. It links separately to Craft Agents, an editor route, npm, and GitHub.

Each sample exposes source, SVG, and ASCII views with an Edit action. The public
page source shows that Save & Render reads the textarea, mutates the in-page
sample object, and invokes the already bundled renderer functions directly. No
fetch, XHR, WebSocket, form submission, or navigation occurs in that save path.
Theme selection is stored in `localStorage`. Corpus inputs could therefore be
exercised locally in the loaded page rather than uploaded.

## Execution decision

The 12 corpus cases in the page's claimed families are meaningfully
exercisable, but this run had no working interactive browser surface. Read-only
HTTP inspection cannot execute the page JavaScript, inspect the dynamically
rendered canvas, or collect exact UI errors. Results from the linked GitHub
library were not substituted because the hosted bundle exposes no
version/commit and could differ.

Accordingly, the 12 claimed-family rows are `not_run`, not passes or failures.
Mindmap and timeline are `unsupported` because the page's family list and sample
navigation expose neither. `captures.json` is intentionally empty: no corpus
case was entered or executed.

## Agent UX and validation observations

- Source and both output media are adjacent per sample, supporting rapid visual
  differential review.
- The single Edit modal reuses a known sample slot, so experimentation is
  immediate and requires no account or save workflow.
- SVG and ASCII failures are caught independently. One medium can remain
  inspectable when the other fails.
- The page reports aggregate render timing for the full gallery.
- Gallery sections name the syntax each sample exercises, producing a useful
  human-facing capability matrix.

The surface does not expose agent validation or self-repair: there is no
semantic inventory, invariant report, failed-relationship witness, automatic
source correction, or downloadable machine report.

## Concrete ideas llmaid could adopt

1. Show source, terminal raster, and `--inspect=json` findings together in the
   local gallery, with each exact failed relationship beside the diagram.
2. Preserve independent pane failures; a raster error should not erase source
   or successful inspection output.
3. Organize the gallery by syntax capability and label each sample with its
   contract.
4. Add a local edit-a-copy workflow to the existing review gallery.
5. Display aggregate render timing as diagnostic context while retaining
   per-case byte comparison outside the UI.

The theme system is not a direct v1 fit for llmaid's no-color contract. The
reusable idea is the semantic separation of source, raster, and presentation.

## Artifact map

- `environment.txt` — access time, response headers, hash, and constraints
- `public-surface.json` — page claims and inspected client-side behavior
- `captures.json` — empty by design because no corpus case was executed
