# Repository index

Catalog of the open-source projects found and inspected for Discovery Lab, 17 December 2026.

**How to read this.** "Deep" means the repository was cloned, its README and documentation read,
its actual implementation code inspected, and where feasible its tests or examples run; each deep
inspection has a report in [repository-audits/](repository-audits/). "Shallow" means cloned and
skimmed. "Metadata" means API facts and licence only, no clone. Clones are outside this repository
in `~/projects/bombalaka-sources/`, listed with commit hashes in `notes/sources-*.tsv`.

Full per-category catalogs, with the wider candidate lists, are in
`notes/catalog-ai-discovery.md`, `notes/catalog-bio.md` and `notes/catalog-repro.md`.

Classifications: **Foundational infrastructure** (mature, depend on it), **Direct integration
candidate** (use its code or schema now), **Research reference** (read it, do not depend on it),
**Experimental project** (promising, immature), **Not currently useful**.

Counts: 29 deep audits, about 20 more shallow or metadata-only, across four categories.

---

## Summary: what to actually use

| Need | Use | Why |
|---|---|---|
| Parse biological file formats | **biopython** | Mature, permissive, 5 of 6 test modules passed locally |
| Sequence search and clustering | **MMseqs2** | Built and ran locally: 20,000 sequences clustered in 25 s |
| Taxonomic profiling | **Kraken2** + **MetaPhlAn** together | Different methods, so disagreement is a free control |
| Run pipelines reproducibly | **Snakemake** | 2-rule dry run and real run worked locally |
| Evidence retrieval from papers | **paper-qa** | Best-maintained cited-RAG library (Apache-2.0) |
| Hypothesis object and validators | **claude-scientific-skills** | MIT schema with rival hypotheses and an evidence ledger |
| Search driven by a real verifier | **openevolve** | The only inspected discovery system with a genuine pass/fail evaluator |
| Experiment receipts | **prov** + **ro-crate-py** (CWLProv layout as the shape) | Verified locally; standards, not inventions |
| Mathematics verification gate | Local **Calc_Theory** Lean audit | Bans `sorry`, `native_decide` and custom axioms |
| Prior art for the whole idea | **VeriLoop** | Published claim ledger plus cross-model audit, MIT |

---

## A. AI scientific discovery

| Name | URL | Purpose | Licence | Last push | Class | Inspected | Verdict |
|---|---|---|---|---|---|---|---|
| paper-qa | Future-House/paper-qa | Cited retrieval over scientific papers | Apache-2.0 | 2026-12-14 | Foundational infrastructure | deep | Use as the evidence-retrieval layer. Faithfulness is LLM-judged, not checked |
| claude-scientific-skills | K-Dense-AI/claude-scientific-skills | 177 agent skills for scientific tools | MIT | 2026-12-14 | Direct integration candidate | deep | Take the hypothesis-generation schema and validators; skills are of uneven quality |
| openevolve | codelion/openevolve | AlphaEvolve-style evolutionary search | Apache-2.0 | 2026-12-16 | Direct integration candidate | deep | 183 tests passed. Right engine where a conjecture has an executable check. Runs model-written code with host rights |
| VeriLoop | shangliy/VeriLoop | Claim ledger, deterministic gates, cross-model audit | MIT | 2026-12-17 | Research reference | deep (code read, tests not run) | Closest prior art to this project. Cite it; do not claim the idea |
| openscientist | openscientist-io/openscientist | Self-hosted agent research platform | Apache-2.0 | 2026-12-17 | Research reference | deep | Best hypothesis/finding database schema and a real citation validator. Hypotheses are scoped to a job and cascade-deleted |
| AI-Scientist (v1, v2) | SakanaAI/AI-Scientist | Automated ML research and paper writing | Custom, disclosure and flow-down clauses | 2026-12-09 | Research reference | deep | Influential, but the licence is encumbered and the reviewer is the same model family |
| data-to-paper | Technion-Kishony-lab/data-to-paper | Data to manuscript with numbers traced to code | MIT | 2025-07-19 | Research reference | deep | Closest thing to provenance receipts. Stale pins, GUI-bound. Port the idea, not the code |
| hypothesis-forge | Niedharsan/hypothesis-forge | 9-stage LLM hypothesis pipeline | **none** | 2026-09-07 | Research reference | deep | 35 tests pass, but with no LICENSE file it cannot be reused |
| robin | Future-House/robin | Therapeutic hypothesis generation with ranking | Apache-2.0 | 2026-04-21 | Research reference | deep | Good ranking statistics, depends on a hosted platform, no tests |
| Biomni | snap-stanford/Biomni | General biomedical agent | Apache-2.0 code, some non-commercial data | 2026-12-14 | Research reference | shallow | Large tool library. Executes code with host rights by design |
| AgentLaboratory | SamuelSchmidgall/AgentLaboratory | Agent research roles | MIT | 2025-08-20 | Experimental project | shallow | No tests found, stale 16 months |
| SciAgentsDiscovery | lamm-mit/SciAgentsDiscovery | Knowledge-graph path sampling for hypotheses | Apache-2.0 | 2025-05-10 | Research reference | shallow | Interesting graph-path idea, notebooks only, stale |
| funsearch | google-deepmind/funsearch | Reference code for FunSearch (Nature 2023) | Apache-2.0 | 2024-02-05 | Research reference | shallow | Readable and frozen. openevolve supersedes it in practice |
| open-ai-co-scientist | llnl/open-ai-co-scientist | Reimplementation of Google's AI co-scientist | MIT | 2026-07-10 | Experimental project | shallow | Small, young, 14 test files |
| Aviary / ldp | Future-House/aviary | Agent environment framework | Apache-2.0 | 2026-12-16 | Foundational infrastructure | metadata | Relevant only as a paper-qa dependency |
| DiscoveryBench | allenai/discoverybench | Benchmark for data-driven discovery | NOASSERTION | 2025-06-09 | Research reference | metadata | Possible future evaluation source; licence needs checking |
| STORM | stanford-oval/storm | Article generation with retrieval | MIT | 2025-09-30 | Not currently useful | metadata | Report writing, not discovery |
| ChemCrow | ur-whitelab/chemcrow-public | Chemistry tool agent | MIT | 2024-12-19 | Not currently useful | metadata | Chemistry-only, stale |

Not found: `allenai/OpenScholar` returned 404 at that path.

## B. Biological research infrastructure

| Name | URL | Field | Licence | Class | Inspected | Verdict |
|---|---|---|---|---|---|---|
| biopython | biopython/biopython | File formats, sequences, database access | Biopython (BSD-like) | Foundational infrastructure | deep, tests run | 5 of 6 test modules passed. `setuptools` is an undeclared test dependency |
| MMseqs2 | soedinglab/MMseqs2 | Sequence search and clustering | MIT | Foundational infrastructure | deep, built and run | Built in about 10 minutes. 12,901 alignments in 5 s; 5,781 clusters in 25 s |
| Kraken2 | DerrickWood/kraken2 | Taxonomic profiling by k-mers | MIT | Direct integration candidate | deep, tests run | 75 passed, 5 expected failures. Standard database needs about 29 GB RAM or more |
| MetaPhlAn | biobakery/MetaPhlAn | Taxonomic profiling by marker genes | MIT | Direct integration candidate | deep, partial | Installs and runs `--version`. Database not downloaded, so no profiling. Database terms unread |
| scanpy | scverse/scanpy | Single-cell transcriptomics | BSD-3-Clause | Foundational infrastructure | deep, demo run | 700-cell demo with UMAP in 42 s. Shallow clone has no tags, so install needs a version override |
| nf-core/tools | nf-core/tools | Pipeline framework tooling | MIT | Foundational infrastructure | deep | Installs, `--help` works. Linting needs Nextflow, which is not installed |
| nf-core/taxprofiler | nf-core/taxprofiler | Multi-profiler metagenomics pipeline | MIT | Direct integration candidate | deep, not run | The clean way to run several profilers and compare. Needs Nextflow |
| nf-core/mag | nf-core/mag | Assembly and genome binning | MIT | Research reference | deep, not run | Reference databases are the blocker: CAT_nr about 200 GB, GTDB-Tk about 110 GB |
| cobrapy | opencobra/cobrapy | Metabolic network modelling | Licence text GPL-2.0, metadata says LGPL/GPL | Direct integration candidate | deep, tests run | E. coli core model gave growth 0.8739. 73 tests passed. Licence discrepancy needs resolving before use |
| OpenFold | aqlaboratory/openfold | Protein structure prediction | Apache-2.0 code, weights unclear | Research reference | deep, not run | No pushes since 2025-12-16. Pins CUDA 12.4 and PyTorch 2.5; Blackwell support unverified. Weights licence not stated |
| DeepVariant | google/deepvariant | Variant calling | BSD-3-Clause | Research reference | deep, not run | Multi-GB TensorFlow stack. Checked-out branch is older than the latest release |

A further 10 tools (DIAMOND, Foldseek, HMMER, IQ-TREE, ESM, Boltz, ColabFold, anndata, scvi-tools,
MGnify pipelines) are catalogued with licences and feasibility in `notes/catalog-bio.md`.

## C. Scientific databases

31 sources, 26 verified with a live probe. See [DATASETS.md](DATASETS.md) in full. Headlines:
keyless access works for NCBI, Europe PMC, UniProt, Ensembl, OpenAlex, Crossref, RCSB, PDBe,
AlphaFold, ENA, MGnify, PRIDE, InterPro, STRING, Reactome, arXiv, OEIS, LMFDB and more. KEGG is
academic-use only and non-redistributable, so Reactome is the safer pathway source. Unpaywall
requires an email on every call and was not given one. Semantic Scholar refused keyless requests.
MGnify v1 is deprecated, so build on v2.

## D. Scientific computing and reproducibility

| Name | URL | Purpose | Licence | Class | Inspected | Verdict |
|---|---|---|---|---|---|---|
| Snakemake | snakemake/snakemake | Workflow manager | MIT | Foundational infrastructure | deep, run | Dry run and real run worked. Local checkout is a 10.0.0 alpha |
| prov | trungdong/prov | W3C PROV documents | MIT | Direct integration candidate | deep, run | PROV-JSON round trip equal. Use for provenance serialization |
| ro-crate-py | ResearchObject/ro-crate-py | RO-Crate packaging | Apache-2.0 | Direct integration candidate | deep, run | Wrote a valid crate. Records no file hashes by default, so hashing is our step |
| cwltool | common-workflow-language/cwltool | CWL reference runner with CWLProv | Apache-2.0 | Research reference | deep, run | `--provenance` produced a BagIt bag with sha256 manifests and PROV in 6 formats. Best ready-made receipt shape |
| DVC | iterative/dvc | Data and pipeline versioning | Apache-2.0 | Research reference | deep, run | `repro` produced `dvc.lock`. Hashes with md5 by default, so not sufficient for SHA-256 receipts |
| nanopub | fair-workflows/nanopub | Publishing signed assertions | Apache-2.0 | Research reference | deep, imports only | Its assertion / provenance / pubinfo split is the closest existing model to a conjecture record |
| DataLad | datalad/datalad | Dataset versioning on git-annex | MIT | Research reference | deep, failed | `datalad create` failed: git-annex not installed. Its git-history run records are the closest to an append-only store |
| Agent-Native Research Artifact | ARA-Labs/Agent-Native-Research-Artifact | Machine-executable research packages | MIT | Research reference | shallow | 723 stars. Same direction as this project, publication side |

A further 10 (Nextflow, MLflow, pixi, Apptainer, papermill, in-toto, Sigstore and others) are in
`notes/catalog-repro.md`.

## E. Local foundations (not public repositories)

- **Wingnut** `~/projects/wingnut`: `experiment-receipt-v1` with evidence tiers, negative controls
  carrying `expected_failure_detected`, and outcomes SUPPORTED_IN_TIER, PARTIALLY_SUPPORTED,
  FALSIFIED, INCONCLUSIVE. Its registry re-hashes artifacts. Reuse the receipt conventions.
- **Calc_Theory** `~/projects/Calc_Theory` (private): a strict Lean audit (`CalcAudit.lean`,
  `scripts/lean-check`) banning `sorry`, `native_decide` and custom axioms, plus a certificate
  format with levels up to KERNEL_VERIFIED. This is the mathematics gate.
- **Cairn** `~/projects/cairn-lab`, `~/projects/config-control-center`: the working part is
  configctl, one JSON event per file in a git state repository plus a rebuildable SQLite index,
  with ids that are SHA-256 of canonical JSON and supersession instead of editing. It has no
  status or evidence fields and no agent runner. **Reuse the pattern, not the dependency.** The
  "Cairn jj" described in Wingnut's methodology document is aspirational; the leases, isolation
  and receipts in the vcs-lab research tree are unimplemented.

Details and file paths: `notes/local-foundations.md`.

---

## Licence traps found

- **hypothesis-forge** has no LICENSE file: not reusable.
- **AI-Scientist** v1 and v2 use a custom licence with an AI-disclosure clause and flow-down terms.
- **cobrapy**'s licence text and package metadata disagree (GPL-2.0 versus LGPL/GPL).
- **OpenFold** code is Apache-2.0 but the weights are separate and unstated. AlphaFold's own
  parameters are CC BY 4.0.
- **ESM** now says MIT, but older releases had non-commercial terms. Verify per model.
- **KEGG** is academic-use only and cannot be redistributed.
- **DIAMOND** and **Foldseek** are GPL-3.0, which matters if their code is linked rather than run.
- **MetaPhlAn**'s database is hosted off GitHub and its terms were not read.
- **Biomni** has non-commercial terms on some bundled datasets.
- **DiscoveryBench** shows NOASSERTION on GitHub.

## Upstream contribution leads

Approachable open issues noticed while reading: biopython #5459, #5460, #5461 (security-lint
cleanups) and #3990 (an AlphaFold database downloader); scanpy #2157 (UMAP from a precomputed
distance matrix) and #1829 (a minimum cell cutoff in `sc.pl.dotplot`); nf-core/taxprofiler #288;
nf-core/mag #455; a known bug documented in Kraken2's own test suite
(`compact_hash.h CompactHashCell40::hashed_key`); cobrapy's good-first-issues, which date from
2018 to 2020 and need triage.

## What was not inspected, and why

OpenFold and DeepVariant were not run (multi-GB GPU stacks, and the machine was short on memory).
nf-core pipelines were not executed because Nextflow is not installed. VeriLoop's tests were not
run. paper-qa's and data-to-paper's full test suites need heavy or GUI dependencies that were
skipped deliberately. No model weights or reference databases were downloaded at any point.
