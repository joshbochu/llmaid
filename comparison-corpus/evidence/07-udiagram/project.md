# 07 — UDiagram

## Acquisition and product shape

| Field | Value |
|---|---|
| Canonical surface | <https://udiagram.com/> |
| Access date | 2026-08-03 America/Vancouver |
| Immutable version | Not exposed |
| HTML SHA-256 | `97164e98b8e5a6e2fb87d3d3fe1459d8fd7cdba4ecf4c6aeb32b670ac97da49a` |
| Bundle SHA-256 | `dad733ebd13dc8576d086138f53044a3db1fca4d67c21431400d7a1fec708178` |
| Hosted-product license | Not stated |
| Tested surface | Mermaid Text (Unicode) |

UDiagram is a browser editor for PlantUML and Mermaid with live preview,
templates, local browser storage, line numbers, zoom, file import/export, and
download. Selecting Mermaid exposes SVG, Text (Unicode), and Text (ASCII).

Public bundle inspection establishes that Mermaid SVG uses the official Mermaid
library, while both text formats call an embedded `renderMermaidAscii`. The
credits identify that text engine as `nicokosi/beautiful-mermaid`, based on
`mermaid-ascii`. PlantUML SVG/PNG uses a remote PlantUML server, but the Mermaid
paths execute locally in the browser.

The page and bundle expose no release or component versions. Hashes therefore
identify the exact hosted bytes observed on the access date, not a stable
release.

## Safe execution

The 14 committed corpus inputs were entered into a temporary headless Chrome
profile and rendered twice as Text (Unicode). Browser network events were
captured after each input. There were zero POSTs or other non-GET requests from
all 28 render actions, confirming that corpus text remained local to the loaded
page. The temporary profile held any `localStorage` state.

All first/second output pairs were byte-identical. `captures.json` retains the
exact terminal text or UI error, hashes, input hashes, repeat result, and
per-render network observation.

## Corpus result

| Case | Status | Exact observation |
|---|---|---|
| `flow-pipeline` | `native_pass` | All nodes, labels, and three directed relations survive |
| `flow-edge-labels` | `native_fail` | All edge labels and style distinctions disappear |
| `flow-scanner` | `native_fail` | The renderer reports a generic syntax error |
| `flow-subgraph-endpoints` | `native_fail` | A phantom `workers` node is added for the group endpoint |
| `flow-terminal-decorations` | `native_fail` | Circle/cross relations disappear and duplex semantics collapse |
| `flow-crossing-order` | `native_pass` | Both components and four relations survive without crossing |
| `sequence-core` | `native_pass` | Participants, aliases, directions, labels, and line styles survive |
| `sequence-compat` | `native_fail` | Duplex operators create `Client<<` and `API<<`; numbering/activation is lost |
| `sequence-controls` | `native_fail` | Nested branch/frame ordering and borders are malformed |
| `state-core` | `native_fail` | Transition labels collide and state markers become empty boxes |
| `class-relations` | `native_fail` | Routes overwrite labels and class members disappear |
| `er-cardinalities` | `native_fail` | Multiword relationship labels are visibly truncated |
| `mindmap-balanced` | `unsupported` | Text renderer returns a syntax error and claims no mindmap template |
| `timeline-sectioned` | `unsupported` | Text renderer returns a syntax error and claims no timeline template |

Summary: **3 native passes, 9 native failures, and 2 unsupported cases**.
This is essentially the same failure profile as the separately reviewed
beautiful-mermaid family, which corroborates that lineage rather than adding an
independent layout design.

## Bounded ideas for llmaid

1. Retain explicit Unicode and ASCII modes at the same local rendering surface.
2. Let the review gallery edit a copy, render with a short debounce, and preserve
   inputs in local storage only when the user chooses to save.
3. Keep line numbers, download, and a clear status/error region around the
   existing exact raster and inspection panes.
4. Credit and version every embedded engine. A hosted bundle hash is useful
   evidence, but it is weaker than an exposed component version.

The product UX is useful; its embedded terminal engine does not offer new parser,
layout, routing, or validation architecture beyond its credited dependencies.

## Artifact map

- `captures.json` — exact two-run Unicode text and network evidence
- `surface.json` — exposed UI options and initial page requests
- `environment.txt` — hosted-byte hashes and execution environment
