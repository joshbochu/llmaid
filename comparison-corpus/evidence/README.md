# Evidence records

Create one directory per comparison target using
`<queue>-<project-slug>/`, for example `01-mermaid-ascii/`.

Each reviewed project directory contains:

```text
project.md
environment.txt
captures.json
translated-input/          # only when translation is required
  <case-id>.txt
```

`project.md` records the canonical URL, immutable version/commit, license,
installation decision, supported input/output surfaces, and any exclusion.
It also records exact observations about preserved labels and semantics,
containment, terminals, crossings, truncation, width behavior, determinism,
and visible corruption.

`captures.json` is an array with `case_id`, repository-relative `input_path`,
the exact command vector, `exit_code`, `stdout_utf8`, and `stderr_utf8`.
Embedding streams as JSON strings preserves newlines and trailing spaces while
keeping `git diff --check` meaningful. Screenshots may supplement these bytes
but never replace them.

Do not commit dependency caches, build trees, package archives, or cloned
third-party repositories here.
