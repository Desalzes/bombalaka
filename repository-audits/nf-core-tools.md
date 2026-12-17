# Audit: nf-core/tools

## Upstream URL
https://github.com/nf-core/tools

## Commit inspected and clone date
- Commit `9ae33b4229f39a185af5e074bdd94e45471f4a9b`, branch `main`, commit date 2026-11-11.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/tools`.

## Primary purpose (plain words)
The helper program for nf-core, a community collection of standardised, tested "pipelines" (recipes that chain together bioinformatics programs) written in Nextflow (a workflow language that runs steps in order, in containers, on a laptop, cluster or cloud). The tools create new pipelines from a template, lint (style-check) them, list and download them, and manage shared pieces called modules (one tool wrapper) and subworkflows (several modules chained).

## Scientific domain
Cross-cutting research software engineering for genomics, transcriptomics, metagenomics and more.

## Languages
Python (the CLI); templates and pipelines themselves are Nextflow (Groovy-like DSL) plus YAML/JSON.

## License and restrictions
`LICENSE` read: MIT (2018 nf-core). Permissive.

## Development activity
Pushed 2026-12-16, about 335 stars, 474 open issues. Very active, run by a large community. No issues carry "good first issue" or "help wanted" at time of check.

## Architecture
`nf_core/` (about 33,000 lines of Python): `pipelines/` (create, lint, download, schema, sync, bump_version, launch, rocrate), `modules/` and `subworkflows/` (install, lint, test, create), `components/`, `test_datasets/`, `pipeline-template/`, `module-template/`, `subworkflow-template/` (the scaffolding copied into new projects), `commands_*.py` (the click CLI), `pydantic_models.py`. `tests/` has about 15 test modules.

## Dependencies
click, GitPython, PyGithub, jinja2, jsonschema, pydantic>=2.2.1, rich, textual (a text UI), questionary, refgenie, rocrate, requests, pyyaml, and others. At runtime the pipelines need Nextflow (a Java program) plus Docker, Singularity or Conda.

## Hardware requirements
The Python CLI is trivial. Pipelines it manages run wherever Nextflow runs; resource needs belong to the individual pipelines. No GPU.

## Dataset requirements
None for the CLI. Test datasets for modules live in a separate repo `nf-core/test-datasets` fetched on demand.

## Install complexity
Low. `uv pip install <path>` into a venv worked (Python 3.13.15, `bio/_venvs/nf`), reports `nf-core, version 4.2.2`.

## Tests and reproducibility
- `nf-core --version` and `nf-core --help`: worked, listed commands interface, modules, pipelines, subworkflows, test-datasets.
- `nf-core --hide-progress pipelines lint --dir <taxprofiler clone>`: FAILED in 2.4 s with `ERROR Could not parse Nextflow config ... It looks like nextflow is not installed`. Linting needs Nextflow on the PATH, which this machine does not have (Java is present; Nextflow itself was not installed to avoid downloading executables).
- The upstream unit tests (`tests/`) were not run.

## Integration opportunities for Discovery Lab
- Adopt nf-core conventions (a JSON schema for parameters, a samplesheet CSV, versioned containers, `nf-test` snapshot tests, MultiQC reports) as the shape of a reproducible Discovery Lab experiment.
- Its RO-Crate output (`pipelines/rocrate.py`) is a ready-made standard for packaging provenance.
- Reuse the ready-made modules (kraken2, metaphlan, diamond, fastp...) rather than writing wrappers.

## Limitations
Heavy conventions and a steep learning curve for newcomers; requires Nextflow and container runtime; too much machinery for a small first experiment.

## Recommendation
Study the conventions now; use nf-core pipelines and modules as-is for metagenomics once a pipeline-level experiment is needed. Contribute upstream only after Nextflow is set up.

## Classification
Foundational infrastructure
