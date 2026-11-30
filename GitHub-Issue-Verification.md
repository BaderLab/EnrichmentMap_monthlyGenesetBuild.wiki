# GitHub Issue Verification

This page checks each GitHub issue relevant to the BCB430 work against evidence. For every issue it gives:
- what was reported, and what would prove it is fixed;
- the commit and code path that address it;
- the runs that reproduce the bug and test the fix;
- a verdict per symptom.

Work is on [`feature/reena-bugfixes`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/feature/reena-bugfixes) ([PR #54](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/pull/54)). `master`, the production build and the public release site are untouched. The runs used a separate checkout and output directory on a development VM, with **Slack, uploads and publishing disabled**.

**Verdicts**

| Verdict | Meaning |
|---|---|
| **Verified fixed** | Bug reproduced on the affected revision; absent on the fixed revision with the same inputs and conditions |
| **Partially verified** | Some symptoms or conditions verified, others not (listed) |
| **Still reproducible** | The bug occurs on the PR branch |
| **Blocked** | The comparison couldn't run (reason and failed run recorded) |

Where the only evidence is a unit test or code inspection, the issue's section says exactly what that proves.

**Issues in scope**
- **#23–#53** were opened by [`rmobmina`](https://github.com/rmobmina). Their titles carry the BCB430 numbering ("BCB430 #1"–"#31"). The account ID behind the local GitHub credential resolves to that login, which also authored PR #54.
- **#22** was opened by `mziehm` and is included because it's central to the GO work.
- Issues #1–#21 predate the project and are out of scope.

Evidence links point at a fixed commit, so they don't change later.

## Index

| Issue | Title | Verdict | Tested commit | Evidence |
|---|---|---|---|---|
| [#22](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/22) | GOALL GMTs contain duplicate IDs | **Still reproducible** on the PR branch (no fix committed). Proposed fix (`go-basic.obo`) **verified effective** in test | `b918aa8` (baseline `11c38c7`) | [#22 section](#22--goall-gmts-contain-duplicate-ids), [runs](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22) |
| [#23](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/23) | (BCB430 #1) Build publishes even when steps fail | *not yet verified* | | |
| [#24](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/24) | (BCB430 #2) Downloads don't detect HTTP errors | *not yet verified* | | |
| [#25](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/25) | (BCB430 #3) Mouse PFOCR uses the human file | *not yet verified* | | |
| [#26](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/26) | (BCB430 #4) Rat WikiPathways wrong folder | *not yet verified* | | |
| [#27](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/27) | (BCB430 #5) Mouse GO + AllPathways file name typos | *not yet verified* | | |
| [#28](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/28) | (BCB430 #6) Mouse ensembl stats `ENSMBL` | *not yet verified* | | |
| [#29](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/29) | (BCB430 #7) Comment missing `#` | *not yet verified* | | |
| [#30](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/30) | (BCB430 #8) "Huamn" typo | *not yet verified* | | |
| [#31](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/31) | (BCB430 #9) Woodchuck summary checks mouse taxid | *not yet verified* | | |
| [#32](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/32) | (BCB430 #10) Rat Reactome taxid | *not yet verified* | | |
| [#33](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/33) | (BCB430 #11) Static source version info | *not yet verified* | | |
| [#34](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/34) | (BCB430 #12) Empty GMTs when BioPAX parsing fails | *not yet verified* | | |
| [#35](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/35) | (BCB430 #13) Rat go.obo over http | *not yet verified* | | |
| [#36](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/36) | (BCB430 #14) Hard-coded BioCyc/DrugBank credentials | *not yet verified* | | |
| [#37](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/37) | (BCB430 #15) UniProt status check can loop forever | *not yet verified* | | |
| [#38](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/38) | (BCB430 #16) UniProt batching skips IDs | *not yet verified* | | |
| [#39](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/39) | (BCB430 #17) UniProt errors swallowed | *not yet verified* | | |
| [#40](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/40) | (BCB430 #18) GenesetTools exits 0 on errors | *not yet verified* | | |
| [#41](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/41) | (BCB430 #19) Taxid filter commented out | *not yet verified* | | |
| [#42](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/42) | (BCB430 #20) Summary README replaced on R failure | *not yet verified* | | |
| [#43](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/43) | (BCB430 #21) Slack always posts "Finished" | *not yet verified* | | |
| [#44](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/44) | (BCB430 #22) Rmd crashes on R 4.3+ | *not yet verified* | | |
| [#45](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/45) | (BCB430 #23) Failed log download not detected | *not yet verified* | | |
| [#46](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/46) | (BCB430 #24) Rmd continues with no data | *not yet verified* | | |
| [#47](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/47) | (BCB430 #25) Stats table never initialised | *not yet verified* | | |
| [#48](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/48) | (BCB430 #26) Inverted NULL check | *not yet verified* | | |
| [#49](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/49) | (BCB430 #27) ggplots in if blocks blank | *not yet verified* | | |
| [#50](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/50) | (BCB430 #28) Drug/miR/Disease figures not shown | *not yet verified* | | |
| [#51](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/51) | (BCB430 #29) SSL verification disabled | *not yet verified* | | |
| [#52](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/52) | (BCB430 #30) Jar rebuild in entrypoint | *not yet verified* | | |
| [#53](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/issues/53) | (BCB430 #31) Document external files | *not yet verified* | | |

---

## #22 — GOALL GMTs contain duplicate IDs

*Opened 14 Apr 2026 by `mziehm`; open. The PR #54 description doesn't claim to fix it.*

### Original symptom and pass criteria

The report, quoted:
> "the GOALL GMT files contain duplicate GO term IDs with different gene symbols assigned … Human_GOALL_no_GO_iea_April_01_2026_symbol.gmt contains 1296 duplicate GO terms; Human_GOALL_with_GO_iea_April_01_2026_symbol.gmt contains 1344 … e.g. GO:0051716 have different gene sets in the two entries. The subset GO GMTs (CC, MF, BP) do not seem to be affected. I haven't checked whether other identifier types (e.g., Entrez, UniProt) show the same behavior."

| # | Symptom | Proven fixed when, on identical inputs |
|---|---|---|
| S1 | GOALL contains duplicate GO IDs | GOALL lines = unique GO IDs (0 duplicates), no-IEA and with-IEA |
| S2 | The duplicate copies carry different genes (GO:0051716) | Each GO ID has one row, and its genes equal its own-namespace branch file's row |
| S3 | BP, MF and CC files "not affected" | No BP, CC or MF file changes membership for any term in its own namespace |
| S4 | Other ID types unknown | Same result for UniProt, and (after translation) symbol, Entrez and Ensembl |
| — | The fix must not damage anything else | No GO ID added; terms removed are listed and counted; no remaining term changes genes, name or description |

**Root cause, confirmed:**
- `createGo` follows every relationship in `go.obo`, including cross-namespace `part_of` / `regulates` links.
- So the MF file also receives BP terms that MF terms point to: 1,318 of them with no-IEA, on the pinned release.
- GOALL is a plain `cat` of the three files (`create_genesets_release.sh:1214–1222` on the branch), so every BP term that is also in the MF file appears twice.
- `go-basic.obo` is GO's filtered ontology without cross-namespace links.

### Fix commit and code path

| | |
|---|---|
| Affected code | `download_GOhuman_data` → `download_file ${URL}/go.obo` ([`create_genesets_release.sh:213`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/GeneSetTools/create_genesets_release.sh#L213)) → `GOOBO=${GOSRC}/go.obo` (`:1187`) → `createGo --obofile` (`:482`, `:490`) → GOALL `cat` (`:1214–1222`) |
| Fix on the PR branch | **None.** The branch still downloads `go.obo`, the same as master `11c38c7` (`:165`). The Human GO block is byte-identical on both (`go_block_sha256=73aa6d41…`) |
| Proposed fix | Download `go-basic.obo` at `:213–214`, a one-line change. It isn't committed |
| Would production pick it up? | **No.** Production runs `create_genesets_cronjob.sh` → `create_genesets_release.sh` from master, so the change must be committed and merged first. The only `go-basic` use on the branch is the Snakemake analysis rule ([`pipeline/Snakefile:147`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/Snakefile#L147)), which the production build doesn't run |
| Measurement tooling (test harnesses, not fixes) | `ad7d01c`: `run_go_only_test.sh` options `GO_STOP_AFTER_CREATEGO` and `LEGACY_REPO`. `b918aa8`: run driver. `0c2b3ae`: `goall_compare.py`. Earlier: `eb16019`, `issue22_report.py`. Docker image fixes: `bae79c9`, `aed093a` |

### Run list

All six runs execute the production Human GO block unchanged, through [`run_go_only_test.sh`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/Docker_instance/run_go_only_test.sh) in image `geneset_build:reena-aed093a` (`sha256:cbb5780a2ded…`). Each runs createGo for 3 branches × 2 IEA settings, then the block's own UniProt GOALL `cat` lines. They stop before UniProt translation.

- **Driver:** [`run_issue22.sh`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/scripts/issue_verification/run_issue22.sh).
- **Full table with commands:** [`runs.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/runs.tsv).

| Run | Code | GAF | Ontology | Start → end (UTC, 30 Nov 2026) | Exit | Record |
|---|---|---|---|---|---|---|
| I22-01 | master `11c38c7` | pinned | go.obo | 14:54:23 → 14:55:04 | 0 | [I22-01](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-01) |
| I22-02 | branch `b918aa8` | pinned | go.obo | 14:55:04 → 14:55:44 | 0 | [I22-02](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-02) |
| I22-03 | branch `b918aa8` | pinned | **go-basic.obo** | 14:55:44 → 14:56:23 | 0 | [I22-03](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-03) |
| I22-04 | master `11c38c7` | pinned | **go-basic.obo** | 14:56:23 → 14:57:04 | 0 | [I22-04](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-04) |
| I22-05 | branch `b918aa8` | original | go.obo | 14:57:04 → 14:57:41 | 0 | [I22-05](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-05) |
| I22-06 | branch `b918aa8` | original | **go-basic.obo** | 14:57:41 → 14:58:19 | 0 | [I22-06](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/tree/d984268/pipeline/results/issue_verification/issue22/runs/I22-06) |

**Inputs**
- **Pinned and compatible: GO release 2026-08-05.** The GAF (`a0afba19…`) and both ontologies come from that one release:
  - the GAF was generated 2026-07-28 against GO 2026-07-26;
  - `go.obo` (`d3593751…`) and `go-basic.obo` (`b08d45b2…`) are both `data-version: releases/2026-07-26`;
  - [checksums](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/pinned_inputs_SHA256SUMS), [URLs](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/pinned_inputs_SOURCES.txt).
- **Original: 30 Nov.** The live EBI GAF (`ae23c8d7…`, generated 2026-11-04 against GO 2026-10-23) with the same two ontology files. These inputs produced the earlier "37 / 4" numbers.

**Held fixed within each comparison:** GAF bytes, createGo jar, GO block, harness, image, and the `--exclude` IEA filter. Only the ontology file changes.

### Before-and-after evidence

**S1 and S2: the GOALL files written by the production `cat` lines (UniProt), pinned release.** Source: [`goall_compare.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/goall_compare.tsv).

| | no IEA: go.obo (I22-02) | no IEA: go-basic (I22-03) | with IEA: go.obo (I22-02) | with IEA: go-basic (I22-03) |
|---|---|---|---|---|
| GOALL lines | 21,466 | 20,148 | 22,433 | 21,102 |
| Unique GO IDs | 20,184 | 20,148 | 21,103 | 21,102 |
| **Duplicate GO IDs** | **1,282** | **0** | **1,330** | **0** |
| Duplicates whose copies differ in genes | 1,210 | 0 | 1,171 | 0 |

**Master and branch give the same result:**
- master + go.obo (I22-01) and branch + go.obo (I22-02): **8/8 GMT files byte-identical**;
- master + go-basic (I22-04) and branch + go-basic (I22-03): **8/8 identical** ([`master_vs_branch.txt`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/master_vs_branch.txt)).

So the bug is the same in production code and on the PR branch.

**The reporter's example, GO:0051716** ([`goall_examples_pinned_branch_no_GO_iea.txt`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/goall_examples_pinned_branch_no_GO_iea.txt)):
```
BEFORE (go.obo)   5602 genes  cellular response to stimulus%GObp%GO:0051716  …
BEFORE (go.obo)   1606 genes  cellular response to stimulus%GOmf%GO:0051716  …
AFTER  (go-basic) 5602 genes  cellular response to stimulus%GObp%GO:0051716  …
```
The duplicate is a BP term carried into the MF file. The surviving row is the BP-file row, unchanged.

**S3 and the no-damage check: what go-basic changes.** Source: [`report_pinned/issue22_membership.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/report_pinned/issue22_membership.tsv) and `goall_compare.tsv`.

| Pinned release | no IEA | with IEA |
|---|---|---|
| BP file: terms with identical genes, go.obo vs go-basic | 13,099 / 13,099 | 13,799 / 13,799 |
| CC file: identical | 2,009 / 2,009 | 2,110 / 2,110 |
| MF file: MF terms identical | 5,040 / 5,040 | 5,193 / 5,193 |
| MF file: BP terms that go-basic removes from it | 1,318 | 1,331 |
| GOALL single-copy IDs, genes identical | 18,866 (0 changed) | 19,772 (0 changed) |
| GOALL duplicated IDs whose surviving row equals one original copy | 1,282 / 1,282 | 1,330 / 1,330 |
| Name or description changed | 0 | 0 |
| **GO IDs added to GOALL** | **0** | **0** |
| **GO IDs removed from GOALL** | **36** | **1** |

- No branch file contains a GO ID twice (checked in every run), which agrees with "subset files not affected".
- But the MF file under `go.obo` holds 1,318 BP-namespace terms, so it isn't clean either.

**What "37 / 4" counts, reproduced exactly:**
- They are the GO IDs removed from GOALL by go-basic.
- These are BP-namespace terms whose genes reach them **only** through MF annotations and a cross-namespace link. They therefore appear only in the MF file, once in GOALL, and aren't duplicates. go-basic removes them along with the duplicates.
- On the original 30 Nov inputs (I22-05 → I22-06), it's **37 (no IEA) / 4 (with IEA)**, the same numbers as before ([list](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/goall_removed_original_branch_no_GO_iea.tsv)).
- On the pinned release, it's **36 / 1** ([list](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/goall_removed_pinned_branch_no_GO_iea.tsv)).
- These are the real cost of the fix. Examples: `GO:0009224` CMP biosynthetic process (4 genes) and `GO:0015714` phosphoenolpyruvate transport (1 gene); with IEA, `GO:0018260` protein guanylylation (2 genes).

**Original 30 Nov inputs, for comparison** (I22-05 → I22-06): duplicates 1,274 → 0 (no IEA) and 1,319 → 0 (with IEA). Copies with different genes: 1,202 / 1,169 → 0. No remaining term changes genes.

**S4: other ID types**
- **UniProt:** reproduced and fixed (above).
- **Symbol, Entrez and Ensembl:** these GOALL files are the same `cat` of the per-branch files *after* UniProt translation. Translation keeps set names, so the duplicate set IDs carry through by construction.
- **Not run:** translation needs the UniProt ID-mapping service, which was not completing jobs on 30 Nov ([Docker Reproduction](Docker-Reproduction), run 1).
- **The reporter's own file was not re-downloaded.** The lab download server is only used 9 pm–8 am Toronto. The closest re-measured count is GO release 2026-08-05: **1,282 / 1,330**, versus the report's 1,296 / 1,344 on the April release.

### Separate: the 9 "GO ID not found" sets (GAF/OBO release mismatch, not issue #22)

The production build downloads the newest EBI GAF but `current.geneontology.org/ontology/go.obo`, which on 30 Nov was still GO 2026-07-26. The GAF was built against GO 2026-10-23, so it uses 9 newer GO IDs (60 annotation lines) the ontology doesn't contain. createGo writes each as a set named `GO ID not found in OBO file ontology definitions`:
```
GO ID not found in OBO file ontology definitions%GObp%GO:0120578   3 genes
GO ID not found in OBO file ontology definitions%GOcc%GO:7770114  17 genes
…  (9 rows; list in report_original/gaf_obo_mismatch.tsv)
```

| Run | Inputs | Ontology | "not found" rows in GOALL (no IEA / with IEA) |
|---|---|---|---|
| I22-05 | original (mismatched) | go.obo | 9 / 9 |
| I22-06 | original (mismatched) | go-basic.obo | 9 / 9 |
| I22-02 | pinned (same release) | go.obo | 0 / 0 |

Switching to go-basic does **not** fix this. Using an ontology that matches the GAF's `!go-version` does. This problem has no GitHub issue yet ([`gaf_obo_mismatch.tsv`](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/issue_verification/issue22/analysis/report_original/gaf_obo_mismatch.tsv)).

**Supporting context (a different question).** On the same live inputs, the Snakemake GO module and the legacy Java tool agree on all 43,406 gene sets ([parity](https://github.com/BaderLab/EnrichmentMap_monthlyGenesetBuild/blob/d984268/pipeline/results/aim1/parity_2026-11-30/parity_createGo.tsv)). That shows the pipeline reproduces the legacy build, duplicates included. It doesn't test this fix.

### Verdict and remaining gaps

| Symptom | Verdict | Evidence |
|---|---|---|
| S1 duplicate GO IDs in GOALL | **Still reproducible** on PR branch `b918aa8` (and master `11c38c7`): 1,282 / 1,330. With `go-basic.obo`: **0 / 0** | I22-01, I22-02 vs I22-03, I22-04 |
| S2 copies with different genes | **Still reproducible**: 1,210 / 1,171. With go-basic: 0; every surviving row equals its own-branch copy | same |
| S3 subset files | **Confirmed not duplicated.** The MF file contains 1,318 BP terms under go.obo; go-basic removes them and changes nothing else | report_pinned |
| S4 other ID types | UniProt: as S1. Symbol, Entrez, Ensembl: **Blocked** (UniProt ID-mapping outage); expected by construction | — |

**Overall: Still reproducible.** No fix is committed on the PR branch, and production would not pick one up. The proposed one-line fix (download `go-basic.obo`) is **verified effective** on the production code with pinned, compatible inputs. It removes every duplicate, changes no remaining term, and drops 36 / 1 GO IDs (37 / 4 on the 30 Nov inputs).

**Remaining gaps**
1. Commit the `go-basic.obo` change and re-run I22-02 / I22-03 on that commit.
2. Decide whether losing those 36 / 1 cross-namespace-only BP terms is acceptable.
3. Re-check the symbol, Entrez and Ensembl GOALL files once UniProt translation works.
4. Re-count the reporter's April files during the download window.
5. Open an issue for the GAF/OBO release mismatch.
