# Comparison corpus

This corpus turns the project inventory in
[`reference-projects.md`](../reference-projects.md) into a reproducible,
project-by-project comparison. It exists to find concrete compatibility and
rendering gaps in llmaid, not to produce a global beauty score.

## Files

- [`projects.csv`](projects.csv) is the ordered 37-project work queue.
- [`cases.csv`](cases.csv) selects representative committed Mermaid inputs.
- [`results.csv`](results.csv) records one result per project/case pair.
- [`FINDINGS.md`](FINDINGS.md) synthesizes the completed direct-Mermaid tier.
- [`llmaid-baseline.json`](llmaid-baseline.json) records the stack-head outcome
  on the same inputs.
- [`evidence/`](evidence/) defines the raw artifact and review-note contract.

The case manifest references `tests/cases/*.mmd` directly. The comparison
corpus therefore cannot drift away from the inputs used by llmaid's own golden
and invariant gates.

`syntax_profile` distinguishes official Mermaid 11.16 syntax from deliberate
llmaid compatibility extensions. A reference failure on an extension case is
evidence about dialect boundaries, not evidence that the reference is broken.

## Project workflow

Process `projects.csv` in ascending queue order:

1. Resolve and record an immutable release version or commit.
2. Read the license and installation surface before executing third-party code.
3. Classify the interface as native Mermaid, translated input, or not
   applicable for each case.
4. Capture the exact command, stdout, stderr, exit status, elapsed time, and
   environment under `evidence/<queue>-<slug>/`.
5. Repeat successful deterministic commands and byte-compare their output.
6. Record exact semantic or geometric differences; do not assign a scalar
   aesthetic score.
7. Mark the project `reviewed` only after its evidence and `results.csv` rows
   agree.

Allowed project states are `queued`, `acquired`, `runnable`, `captured`,
`reviewed`, and `excluded`. An exclusion must retain a reason and source
reference.

## Result statuses

Each project/case pair uses one of these values:

- `native_pass` — accepts the committed Mermaid input directly at the
  project's declared comparison surface and preserves the tested semantics.
  For renderers that includes rendering; for parser/validator targets it means
  parsing or validation only and is called out in the evidence.
- `native_fail` — claims the relevant input surface but rejects, misvalidates,
  or corrupts this case.
- `translated_pass` — a documented mechanical translation renders the same
  semantics; both inputs must be retained as evidence.
- `translated_fail` — the supported translation still fails.
- `unsupported` — the project does not claim the diagram type or capability.
- `not_applicable` — its product shape cannot make a meaningful comparison.
- `not_run` — acquisition or safe execution has not happened yet.

Passing means the declared comparison surface accepted the case and preserved
its bounded claim. For a renderer that includes rendered output; for a parser,
validator, or semantic reference it may be established at that narrower surface
and is called out in evidence. Review notes separately record label
preservation, semantic terminals, containment, ordering, truncation,
determinism, fit, and visible geometry defects.

## Safety and reproducibility

- Work from a temporary checkout, never from a project's mutable default
  branch without recording its commit.
- Inspect install/build scripts before running them.
- Do not upload corpus inputs or start public/network-bound services unless a
  project's documented interface requires it and the user authorizes it.
- Keep caches and generated artifacts outside the llmaid repository.
- Never replace raw output with a hand-edited approximation.
- Preserve failures: stderr and the exact exit status are comparison evidence.

## Completion criterion

The first corpus pass is complete: every Tier A project is reviewed and every
P0 case has evidence. Tier B proceeds selectively through translated cases;
Tier C is sampled for editor and agent workflows. Findings enter llmaid only as
bounded behaviors, goldens, exact topology-specific quality predicates, or
review-tool contracts.
