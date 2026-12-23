# HELPER

<a href="https://rovsh44-glitch.github.io/Helper/topology/"><img src="media/topology_preview.png" alt="HELPER runtime topology — isometric code city of the repository: 3 380 tracked files as columns, real project-reference edges and animated flows" width="100%"></a>

**[Open the interactive topology →](https://rovsh44-glitch.github.io/Helper/topology/)** — an isometric map of the whole HELPER codebase: every module (24 .NET projects — 15 src + 9 test, React UI, scripts, docs, eval) as a block, every tracked file as a column (height = size, colour = type), the real `ProjectReference` graph between projects, and animated payload flows along the real chains (chat turn → API → runtime → knowledge, local retrieval, web research, ingest, eval harness). Click a module to drill down; click a file to see what it imports and what imports it (file-level graph from C# type references and TS imports); filter modules, edge kinds and file types; the findings panel explains each architecture check (dependency cycles, layer inversions, fan-in/out, size concentration) with its rule and evidence instead of a score. The same page inside a running HELPER instance overlays live metrics (requests, turn stages, retrieval, model pool, persistence). Naming policy (explicit chronology): before 2026-08-19 file names were hidden in the public build; since 2026-08-19 it carries real file names for code, tests, scripts, frontend and CI (structural transparency: structure is public, content is not; docs/eval stay anonymous), a third-party package manifest, a structural test→production map and an explicit "what this proves / does not prove" block — see `docs/repository-scope.md`.

**Machine-readable export:** the full structural snapshot is published as [`docs/topology/topology.json`](docs/topology/topology.json) (~300 KB) with a provenance block — private-core commit SHA, generator version (`topology-gen v8`), generation timestamp, tracked-file count and the public-names scope — so the topology can be audited, diffed and re-visualised outside this page.


HELPER public repository is a curated showcase surface for the product, not the private engineering core.

## What This Repository Is

This repository exists to provide a public-facing view of:

- product positioning
- architecture and use-case narratives
- trust and contact documents
- issue intake forms
- links to sanitized proof surfaces

## What This Repository Is Not

This repository intentionally does **not** contain the code-bearing core:

- no source **content**: no `src/`, `test/` or operator `scripts/` code (their file **names**, sizes and dependency graphs ARE published on the topology page — structural transparency; see `docs/repository-scope.md`)
- no eval corpora or live runtime artifacts
- no internal analysis or engineering history (those file names stay anonymous on the topology page too)

Implementation, internal tooling, and engineering history remain outside the public default branch.

## Public-Facing Pack

Start here:

- [One-pager](docs/one-pager.md)
- [Product overview](docs/product-overview.md)
- [Architecture overview](docs/architecture-overview.md)
- [Use cases](docs/use-cases.md)
- [Repository scope](docs/repository-scope.md)
- [Public release checklist](docs/public-release-checklist.md)
- [Public status 2026-12-23](docs/public/HELPER_PUBLIC_STATUS_2026-12-23.md) (current)
- [Release notes 2026-12-23](docs/release-notes-2026-12-23.md)
- [Behavior-proof bundles](docs/proof/README.md)

Earlier notes, kept as history:

- [Release notes 2026-08-19](docs/release-notes-2026-08-19.md)
- [Public status 2026-08-19](docs/public/HELPER_PUBLIC_STATUS_2026-08-19.md)
- [Release notes 2026-04-18](docs/release-notes-2026-04-18.md)

Trust and contact:

- [Contact](CONTACT.md)
- [Security](SECURITY.md)
- [FAQ](FAQ.md)
- [Contributing](CONTRIBUTING.md)

## Public Proof Surface

Sanitized public proof bundles are published separately from this showcase repository.

Public proof repos (both frozen in 2026 and kept as historical evidence, not as current parity proof):

- `https://github.com/rovsh44-glitch/helper-web-reliability-50-proof`
- `https://github.com/rovsh44-glitch/helper-proof-bundle-lfl20`

Five small behavior-proof bundles for single runtime chains also live in this repository under [`docs/proof/`](docs/proof/README.md).

This split is deliberate:

- this repo is the product-facing showcase
- the proof repo is the evidence-facing export
- the private core repo remains the implementation source of truth

## Honest Status

As of 2026-12-23:

- release baseline: `PASS`
- parity claim: `not proven`
- blind human evaluation: `not complete` (no authoritative reviewer round exists yet)
- counted daily parity window: `running since 2026-08-20, not certified` — 51 counted daily snapshots collected, so the count of 14 dates is met, but the certification verdict is `NO-GO`: the blind human evaluation is not authoritative, and over the latest 14 counted dates the protocol thresholds for latency, helpfulness and citation precision are not met

Details and the limits of these numbers are in the [public status note](docs/public/HELPER_PUBLIC_STATUS_2026-12-23.md).

Public claims from this repository should stay within those limits unless a separately published proof bundle demonstrates more.

## Repository Model

The intended topology is:

1. private core repo for implementation
2. public showcase repo for narrative and intake
3. separate public proof repos for sanitized evidence bundles

This repository is only lane `2`.
