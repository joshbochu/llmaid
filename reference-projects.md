# Reference projects

This catalog records projects and evidence gathered from two Hacker News
threads about Mermaid and terminal/ASCII diagram rendering. Project identities
are deduplicated even when a thread linked the same project through its
repository, homepage, demo, or a file inside the repository.

## Inventory

| Set | Count | Meaning |
|-----|------:|---------|
| Comparison targets | 37 | Distinct projects we can evaluate |
| Canonical GitHub projects | 28 | Normalized to one `owner/repository` URL |
| Standalone/non-GitHub projects | 9 | Relevant projects with no canonical GitHub repository found in the bounded crawl |
| HN records traversed | 129 | Two stories plus every descendant comment record |

The 37 targets do not include duplicate homepages, demos, issue/PR/discussion
evidence, link catalogs, editor integrations, or a format name that did not
identify a distinct implementation. Those references are retained later in
this document.

## Source threads and crawl provenance

- [Show HN: Mermaid ASCII Diagrams](https://news.ycombinator.com/item?id=41847407)
  — story plus 53 descendant comment records.
- [Mermaid ASCII: Render Mermaid diagrams in your terminal](https://news.ycombinator.com/item?id=46804828)
  — story plus 74 descendant comment records.

The 2026-08-03 inventory traversed both HN comment trees depth-first through
the official Firebase item API. GitHub blob, tree, issue, PR, and redirect URLs
were normalized to their canonical repository. A directly linked project
homepage was followed one hop when necessary to find that repository. Deleted
and dead HN records were visited but could not contribute links.

## Comparison queue

The queue starts with tools closest to llmaid's Mermaid-in/terminal-out product
contract, then moves through adjacent text-diagram renderers and finally editor
or ecosystem tools. Queue order is a review order, not a quality ranking.

### Tier A — direct Mermaid pipeline comparisons

| # | Project | Canonical reference | Why it belongs |
|--:|---------|---------------------|----------------|
| 01 | mermaid-ascii | [GitHub](https://github.com/AlexanderGrooff/mermaid-ascii) · [demo](https://mermaid-ascii.art/) | Go Mermaid-to-ASCII renderer and the first HN thread's subject |
| 02 | beautiful-mermaid | [GitHub](https://github.com/lukilabs/beautiful-mermaid) | TypeScript Mermaid renderer with terminal output and the second HN thread's subject |
| 03 | mermaid-rs-renderer | [GitHub](https://github.com/1jehuang/mermaid-rs-renderer) | Rust Mermaid renderer with architectural overlap |
| 04 | Selkie | [GitHub](https://github.com/btucker/selkie) · [demo](https://btucker.github.io/selkie/) | Rust Mermaid parser/renderer with terminal output |
| 05 | Maid | [GitHub](https://github.com/probelabs/maid) | Dependency-free Mermaid parser and fixer aimed at AI output |
| 06 | Craft Agents Mermaid | [project](https://agents.craft.do/mermaid) | Agent-facing Mermaid rendering surface |
| 07 | udiagram | [project](https://udiagram.com) | Hosted text/diagram rendering product cited in the Mermaid thread |
| 08 | Mermaid | [GitHub](https://github.com/mermaid-js/mermaid) | Upstream language and semantic reference implementation |
| 09 | Mermaid CLI | [GitHub](https://github.com/mermaid-js/mermaid-cli) | Upstream browser/SVG rendering baseline |

### Tier B — terminal and textual diagram renderers

| # | Project | Canonical reference | Why it belongs |
|--:|---------|---------------------|----------------|
| 10 | Diagon | [GitHub](https://github.com/ArthurSonzogni/Diagon) · [site](https://arthursonzogni.com/Diagon) · [sequence demo](https://diagon.arthursonzogni.com/#Sequence) | Interactive ASCII generators for sequence, flow, graph, and tree diagrams |
| 11 | Graph::Easy | [MetaCPAN](https://metacpan.org/dist/Graph-Easy/view/bin/graph-easy) | Established graph-to-ASCII renderer used by several wrappers |
| 12 | graph-easy-online | [GitHub](https://github.com/cjlm/graph-easy-online) | Browser wrapper and comparison surface for Graph::Easy |
| 13 | dot-to-ascii | [GitHub](https://github.com/ggerganov/dot-to-ascii) · [site](https://dot-to-ascii.ggerganov.com/) | Graphviz DOT-to-ASCII service backed by Graph::Easy |
| 14 | text-diagram | [GitHub](https://github.com/weidagang/text-diagram) · [site](https://weidagang.github.io/text-diagram/) | ASCII sequence-diagram tool |
| 15 | PlantUML | [GitHub](https://github.com/plantuml/plantuml) · [ASCII output](https://plantuml.com/ascii-art) | Text-to-diagram system with text and Unicode sequence output |
| 16 | D2 | [GitHub](https://github.com/d2lang/d2) · [site](https://d2lang.com/) | General diagram scripting language and renderer |
| 17 | Kroki | [GitHub](https://github.com/yuzutech/kroki) · [site](https://kroki.io/) | Unified rendering API spanning Mermaid and many adjacent formats |
| 18 | Svgbob | [GitHub](https://github.com/ivanceras/svgbob) · [editor](https://ivanceras.github.io/svgbob-editor/) · [Bob editor](https://ivanceras.github.io/bob-editor/) | Converts ASCII sketches into structured graphics |
| 19 | Typograms | [GitHub](https://github.com/google/typograms) · [site](https://code.sgo.to/typograms/#installation) | Typographic ASCII diagram language and renderer |
| 20 | Markdeep | [GitHub](https://github.com/morgan3d/markdeep) · [site](https://casual-effects.com/markdeep/) | Document system with native ASCII-diagram rendering |
| 21 | ditaa | [GitHub](https://github.com/stathissideris/ditaa) · [site](https://ditaa.sourceforge.net/) | CLI ASCII-art diagram renderer |
| 22 | Protocol | [GitHub](https://github.com/luismartingarcia/protocol) · [site](https://www.luismg.com/protocol/) | CLI packet-header ASCII diagram generator |
| 23 | GOAT | [GitHub](https://github.com/blampe/goat) | Go ASCII-to-SVG renderer |
| 24 | phart | [GitHub](https://github.com/scottvr/phart) | Terminal ASCII graph renderer |
| 25 | KeenWrite | [site](https://keenwrite.com/) | Document tool with textual diagram integration; canonical source is not GitHub |
| 26 | Pikchr | [site](https://pikchr.org/) | Text diagram language whose canonical source is Fossil, not GitHub |
| 27 | Swimlanes | [site](https://swimlanes.io/) | Hosted textual sequence/swimlane renderer |
| 28 | TextArt Sequence | [site](https://textart.io/sequence) | Hosted text sequence-diagram renderer |

### Tier C — editors, visualization libraries, and agent tooling

| # | Project | Canonical reference | Why it belongs |
|--:|---------|---------------------|----------------|
| 29 | ASCIIFLOW | [GitHub](https://github.com/lewish/asciiflow) | Interactive ASCII/Unicode box-drawing editor |
| 30 | Uniline | [GitHub](https://github.com/tbanel/uniline) | Unicode line-diagram editor |
| 31 | asciigrid | [GitHub](https://github.com/mbarkhau/asciigrid) · [site](https://mbarkhau.github.io/asciigrid/) | WYSIWYG ASCII diagram editor |
| 32 | Monodraw | [site](https://monodraw.helftone.com/) | Native visual ASCII-art editor |
| 33 | Diagwiz | [playground](https://diagwiz.io/playground/) | Hosted visual/text diagram playground |
| 34 | UnicodePlots | [GitHub](https://github.com/JuliaPlots/UnicodePlots.jl) | Terminal Unicode plotting and visualization primitives |
| 35 | diagrams | [GitHub](https://github.com/mingrammer/diagrams) | Code-defined infrastructure diagrams |
| 36 | Midtown | [GitHub](https://github.com/btucker/midtown) | Agent/coding experiment built alongside Selkie |
| 37 | Noodles | [GitHub](https://github.com/unslop-xyz/noodles) | Interactive code-exploration diagrams |

## Supporting links that are not separate comparison targets

### Packages, catalogs, and product context

- [beautiful-mermaid agent skill](https://skills.sh/intellectronica/agent-skills/beautiful-mermaid)
- [XOSH text-to-diagram catalog](https://xosh.org/text-to-diagram/)
- [Craft](https://www.craft.do/)

### Integration and discussion evidence

- [Claude Code Mermaid issue](https://github.com/anthropics/claude-code/issues/14375)
- [Mermaid pull request 7349](https://github.com/mermaid-js/mermaid/pull/7349)
- [Mermaid discussion 7085](https://github.com/orgs/mermaid-js/discussions/7085)
- [GitHub community discussion 65040](https://github.com/orgs/community/discussions/65040)
- [GitHub Mermaid documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [GitLab Mermaid documentation](https://handbook.gitlab.com/handbook/tools-and-tips/#using-mermaid)
- [Azure DevOps Mermaid documentation](https://learn.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#add-mermaid-diagrams-to-a-wiki-page)
- [Referenced video](https://www.youtube.com/watch?v=vIp8spwykZY)
- [HN submission edit link](https://news.ycombinator.com/edit?id=46807750)

## Formats named through Kroki

These names were mentioned as Kroki-supported formats. They are retained as
coverage leads, not automatically counted as distinct comparison targets:

- BlockDiag, SeqDiag, ActDiag, NwDiag, PacketDiag, and RackDiag
- BPMN, Bytefield, DBML, Erd, Excalidraw, GraphViz, and Nomnoml
- C4 with PlantUML, PlantUML, Structurizr, and Mermaid
- D2, Ditaa, Pikchr, Svgbob, Symbolator, and WireViz
- TikZ, Vega, Vega-Lite, and WaveDrom

## Named tools and platforms without dedicated source links

- Org Mode
- GFM (GitHub Flavored Markdown)
- Obsidian
- Forgejo
- Vim and Neovim
- Kitty
- Ghostty
- NetworkX
- rehype
- Claude Code
- PlantUML (`.puml`)

## Bounded-crawl exclusions

- KeenWrite was retained as a project, but its linked canonical source is
  hosted at `repo.autonoma.ca`, not GitHub.
- Pikchr was retained as a project, but its canonical source uses Fossil.
- Graph::Easy was retained via MetaCPAN; the direct source link encountered in
  the crawl was not a canonical GitHub repository.
- Swimlanes, TextArt Sequence, Diagwiz, udiagram, Craft Agents Mermaid, and
  Monodraw did not expose a canonical GitHub repository in a one-hop check.
- Issue-, PR-, profile-, organization-, and discussion-only GitHub URLs were
  not treated as separate projects.
