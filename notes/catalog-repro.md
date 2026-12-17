# Catalog: scientific computing, reproducibility, provenance (category D)

Date 2026-12-17. "Last push" is the GitHub pushed_at date read through the API on that day. Stars and dates are point-in-time. Inspected = cloned, installed and run in a scratch venv (see repository-audits/).

| Name | URL | Purpose | License | Last push | Classification | Inspected | Verdict |
|---|---|---|---|---|---|---|---|
| prov | https://github.com/trungdong/prov | W3C PROV data model in Python | MIT | 2026-12-11 | Foundational infrastructure | yes | Use for provenance interchange; PROV-JSON round trip worked |
| ro-crate-py | https://github.com/ResearchObject/ro-crate-py | Create RO-Crate packages | Apache-2.0 | 2026-12-02 | Direct integration candidate | yes | Use for receipt bundles; add sha256 and profile checks ourselves |
| snakemake | https://github.com/snakemake/snakemake | Workflow engine, DAG, report | MIT | 2026-12-17 | Direct integration candidate | yes | Optional runner; 2-rule dry run and run worked; main is 10.0.0a |
| cwltool | https://github.com/common-workflow-language/cwltool | CWL reference runner, CWLProv export | Apache-2.0 | 2026-12-17 | Research reference | yes | Copy the CWLProv receipt layout; export gave BagIt + PROV in 6 formats |
| dvc | https://github.com/treeverse/dvc | Data and pipeline versioning | Apache-2.0 | 2026-12-14 | Research reference | yes | Optional data pinning; md5 default, slower activity |
| nanopub-py | https://github.com/Nanopublication/nanopub-py | Signed RDF claim units (nanopublications) | Apache-2.0 | 2026-11-30 | Research reference | yes | Closest data model to a conjecture record; not published or signed here |
| datalad | https://github.com/datalad/datalad | Git + git-annex dataset management, run records | MIT | 2026-12-12 | Research reference | yes | Needs git-annex (missing here); `datalad create` failed |
| nextflow | https://github.com/nextflow-io/nextflow | Workflow engine (Groovy/JVM) | Apache-2.0 | 2026-12-17 | Research reference | no | Alternative to Snakemake; JVM, nf-prov plugin exports PROV/RO-Crate |
| mlflow | https://github.com/mlflow/mlflow | Experiment tracking, model registry | Apache-2.0 | 2026-12-17 | Research reference | no | Run/param/metric tracking pattern; server-heavy for our need |
| pixi | https://github.com/prefix-dev/pixi | Lockfile-based environment manager | BSD-3-Clause | 2026-12-17 | Direct integration candidate | no | Lockfile pins environments for receipts; Snakemake itself ships a pixi.lock |
| apptainer | https://github.com/apptainer/apptainer | HPC containers (SIF) | NOASSERTION (BSD-3 style, see repo) | 2026-12-17 | Not currently useful | no | Docker is available here; revisit for HPC |
| papermill | https://github.com/nteract/papermill | Parameterized notebook execution | BSD-3-Clause | 2026-10-05 | Not currently useful | no | Notebook-centric; low activity |
| workflow-run-crate | https://github.com/ResearchObject/workflow-run-crate | Process/Workflow/Provenance Run Crate profiles | Apache-2.0 | 2026-12-11 | Direct integration candidate | no | Target spec for receipts (profiles at w3id.org/ro/wfrun) |
| runcrate | https://github.com/ResearchObject/runcrate | Convert and validate run crates | Apache-2.0 | 2026-11-30 | Direct integration candidate | no | Tool for run crate conversion; tiny community |
| in-toto/attestation | https://github.com/in-toto/attestation | Statement + predicate envelope spec | per repo (API: NOASSERTION) | 2026-12-11 | Research reference | no | Statement/predicate model for signed receipts; a custom predicate would be needed |
| sigstore/cosign | https://github.com/sigstore/cosign | Keyless signing, transparency log | Apache-2.0 | 2026-12-17 | Research reference | no | Optional signing layer; needs OIDC identity and network |
| google-deepmind/formal-conjectures | https://github.com/google-deepmind/formal-conjectures | Lean statements of open conjectures (Erdos etc.) | Apache-2.0 | 2026-12-17 | Research reference | no | Source of math targets; per-problem Lean files |
| teorth/equational_theories | https://github.com/teorth/equational_theories | Equational theories project (Lean) | Apache-2.0 | 2026-12-13 | Research reference | no | Model for crowd + automation + Lean verification |
| CAMISIM | https://github.com/CAMI-challenge/CAMISIM | Metagenome simulator for CAMI benchmarks | Apache-2.0 | 2026-12-07 | Research reference | no | Source of ground-truth datasets for blind controls |
| scifact | https://github.com/allenai/scifact | Scientific claim verification dataset | NOASSERTION | 2023-10-15 | Not currently useful | no | Stale; evidence-sentence NLP, not a ledger |

Not on GitHub or not found in this pass: mlflow-style hosted tools aside, scite.ai (closed, commercial), Papers with Code (see gap-evidence.md for status), ReScience C and CODECHECK (processes, not tools). A GitHub search for reprozip/reprozip returned 404, so ReproZip was not evaluated.
