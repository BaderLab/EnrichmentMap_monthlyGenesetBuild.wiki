# Progress by Aim

*Status on 30 Nov 2026, branch `feature/reena-bugfixes`. "Verified" means it was re-run or re-checked on this date against code or outputs linked here. "Reported" means it comes from an earlier run (date given) and was not repeated.*

| Aim | Objective | Status | Evidence |
|---|---|---|---|
| **1. Modular, provenance-tracked workflow** | 1.1 Source registry | **Done.** 19 entries in `sources.yaml` (live/static, format, native ID, parser) | [`sources.yaml`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/feature/reena-bugfixes/pipeline/sources.yaml) |
| | 1.2 One module per source | **GO human: done and verified.** 43,406 / 43,406 gene sets identical to the legacy Java tool on the same 30 Nov 2026 inputs. **Downloads: all active sources.** **Not ported:** BioPAX sources (Reactome, Panther, PathBank, HumanCyc, NCI, NetPath, IOB), HPO, DrugBank, and mouse/rat GO (listed in `sources.yaml`, no Snakefile rule) | [Build Walkthrough](Build-Walkthrough), [parity table](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/feature/reena-bugfixes/pipeline/results/aim1/parity_2026-11-30/parity_createGo.tsv) |
| | Failure isolation | **Reported 18 Nov 2026, not re-run:** with Panther's URL broken, the other 11 downloads and GO finished, and the rerun redid only Panther | `pipeline/logs_monthly_failtest.txt` (local log, not in git) |
| | Legacy build runs from a fresh clone | **Verified.** Three Dockerfile problems fixed; the Human GO step runs in the image on live data | [Docker Reproduction](Docker-Reproduction) |
| | 1.3 Provenance manifests | **Partial.** Every download has a `.download.json` (URL, time, `Last-Modified`, SHA-256). Translated GO files have a `.manifest.json` (UniProt release, HGNC checksum, counts). **Not done:** one manifest per published GMT, a schema check (`jsonschema`), the code commit and container in each manifest | `pipeline/scripts/common.py`, `translate.py` |
| **2. Tracking change** | 2.1 Identifier mapping benchmark | **In progress.** Re-run on 30 Nov with the real legacy Java (master and branch), `translate.py`, BridgeDb, Ensembl 116 and the UniProt 2026_04 file, on GO (current) and KEGG 2011 (static). UniProt's ID-mapping service stopped processing jobs during the run, so the service-based columns are pending | [Mapping Benchmark](Mapping-Benchmark) |
| | Orthology (mouse, rat) | **Done (18 Nov).** Ensembl Compara 116 covers 90.8% (mouse) / 88.5% (rat) of human protein-coding genes vs 85.6% / 78.4% for HomoloGene. Where both map a gene, they agree on 98.7% / 97.3% | [`orthology_summary.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/feature/reena-bugfixes/pipeline/results/aim2/orthology/orthology_summary.tsv) |
| | Translation of non-GO sources in the pipeline | **Not started.** Only GO goes through `translate.py` / `orthologs.py` | Snakefile rules `translate_go`, `orthologs_go` |
| | Woodchuck conversion | **Not ported.** The legacy table (2021) covers 90.5% of human protein-coding genes; the pipeline has no woodchuck rule | `orthology_summary.tsv` |
| | 2.2 GO decline | **Verified on archived GO releases.** The pipeline tracks GO's own count (−1.2% no IEA, −5.6% with IEA, 2021→2026). The with-IEA drop is mostly one step when GO obsoleted 1,253 terms | [GO Investigation](GO-Investigation) |
| | Issue #22 | **Verified 30 Nov with the legacy Java tool:** `go-basic.obo` removes all 1,274 / 1,319 duplicates and leaves every other set unchanged, but 37 / 4 BP terms leave GOALL. Legacy script **not changed yet** | [GO Investigation](GO-Investigation) |
| | Release history (published files) | **Not run yet.** The server allows downloads only 9 pm–8 am Toronto time; scheduled for tonight on the development VM | `snakemake release_history` |
| | 2.3 Source classification + decay | **Done (18 Nov), not re-run.** KEGG 2011: 5.2% of symbols no longer approved, 0.8% after previous-symbol rescue | [`source_status.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/feature/reena-bugfixes/pipeline/results/aim2/status/source_status.tsv), [`decay.png`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/feature/reena-bugfixes/pipeline/results/aim2/status/decay.png) |
| **3. Validation** | 3.1 Release checks | **Started in the legacy build only.** It refuses to publish when combined files are missing or empty (`check_release_outputs`). No pytest release suite yet | `create_genesets_release.sh` |
| | 3.2 Fault injection | **Not started** | |
| | 3.3 Biological validation | **Not started** | |

## Tests that exist

- `pipeline/tests/`: 11 tests (GO module on a toy ontology reproducing issue #22, and `translate.py`). All pass in the pipeline container on 30 Nov.
- `GeneSetTools/tests/`: shell, Java and R tests for the November bug fixes (`run_tests.sh`).
