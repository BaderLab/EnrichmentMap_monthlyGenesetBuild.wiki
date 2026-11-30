Welcome to the EnrichmentMap_monthlyGenesetBuild wiki!

This wiki documents the monthly Bader Lab gene set build and the BCB430 project to make it modular, measured and checked (*Building Sustainable Biological Infrastructure for Enrichment Analysis*). Work is on the [`feature/reena-bugfixes`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/feature/reena-bugfixes) branch; `master` and the production build are unchanged.

## Pages

| Page | What it answers |
|---|---|
| [Build Walkthrough](Build-Walkthrough) | How one GO annotation becomes a GMT row, and which steps the legacy build and the Snakemake pipeline each run today |
| [Docker Reproduction](Docker-Reproduction) | How to run a real build step safely in the build's own Docker image (no publishing, no Slack, no cron), and the record of the runs |
| [Mapping Benchmark](Mapping-Benchmark) | Which identifier mappings fail and why; legacy UniProt vs the branch changes vs BridgeDb vs Ensembl vs UniProt's own file; mouse/rat orthologs |
| [GO Investigation](GO-Investigation) | Issue #22 (duplicate GO IDs) and the long-term decline in GO gene sets, tested separately |
| [GitHub Issue Verification](GitHub-Issue-Verification) | Each GitHub issue relevant to BCB430: what was reported, the fix commit, the recorded runs before and after, and a verdict |
| [Progress by Aim](Progress-by-Aim) | Status of every project objective, marked verified, reported or not started |
| [Modular Build and Change Tracking](Modular-Build-and-Change-Tracking) | The 18 Nov 2026 snapshot of the Snakemake workflow and first findings (kept for reference; see the note at its top) |

## Headline results (30 Nov 2026)

- **The Docker image builds again from a fresh clone.** Three Dockerfile problems are fixed, and the legacy Human GO step ran on live data.
- **The Snakemake GO module equals the legacy Java tool** on the same live inputs: 43,406 / 43,406 gene sets identical.
- **Issue #22:** with the same GAF and the same Java code, `go-basic.obo` removes all 1,274 / 1,319 duplicate GO IDs and changes no other gene set's genes. 37 / 4 BP terms would leave GOALL.
- **GO decline:** with one parser for every release, the pipeline tracks GO's own count (−1.2% no IEA, −5.6% with IEA, 2021→2026). The with-IEA drop is mostly one GO release step in which 1,253 terms were obsoleted.
- **BridgeDb (Ensembl 111 data)** maps fewer IDs correctly than UniProt's own 2026_04 data on both GO and KEGG 2011, and resolves 4 of 253 renamed KEGG symbols.
