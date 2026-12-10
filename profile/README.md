# Agentic PSE

Modular, model- and harness-agnostic tooling for computational process systems engineering, scientific sources, and technical visuals.

## Repositories

| Repository | Visibility | Purpose |
|---|---|---|
| [`agentic-pse`](https://github.com/agentic-pse/agentic-pse) | Public | Core PSE modeling, thermodynamics, IDAES, numerical diagnosis, verification, and plugin marketplace catalog |
| [`pse-visualize`](https://github.com/agentic-pse/pse-visualize) | Public | Engineering visuals, plots, flowsheets, TikZ/CeTZ diagrams, Beamer/Touying slides, posters, scientific prose checks, and PyMuPDF visual QA |
| [`pse-sources`](https://github.com/agentic-pse/pse-sources) | Public | Tool-agnostic literature search, citation/retraction verification, dataset lineage, figure digitization, and optional Zotero companion |
| [`benchmarks`](https://github.com/agentic-pse/benchmarks) | Public | Benchmark methodology and redacted aggregate leaderboards |
| `pse-bench` | Private | Holdout PSE agent evaluation harness (feeds redacted aggregates into `benchmarks`) |

## Loose-Coupling Contract

Each plugin works completely standalone. When installed together in the same project, they coordinate through plain files in the repository rather than cross-plugin runtime dependencies:

- `docs/pse/CONTEXT.md` — repository role, physical basis, and conventions
- `analyses/authority.json` — verified inventory of retained, reportable numerical results
- `references.bib` — verified bibliography snapshot
