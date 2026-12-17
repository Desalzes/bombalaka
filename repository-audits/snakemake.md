# snakemake

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/snakemake/snakemake

## Commit inspected and clone date (2026-12-17)

9e4ca0ae4d550802fda665356692079a8654b33f (main, last commit 2026-12-16, version string 10.0.0a). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/snakemake.

## Primary purpose

Python-based workflow management system: rule files describing a DAG, executed locally, on clusters or cloud, with conda/container/apptainer software deployment, reports and caching.

## Domain

Bioinformatics and general computational workflows (strong in metagenomics pipelines).

## Languages

Python (DSL parsed by Snakemake's own parser).

## License

MIT.

## Development activity

Very active. 65 commits since 2026-10-01 plus release-please automation; about 2.9k stars; 1,132 open issues (a large backlog). AGENTS.md exists in the repo (treated as data, not followed).

## Architecture (key modules/paths)

src/snakemake/dag.py, jobs.py, parser.py, workflow.py, cli.py, api.py, executors/ and plugin interface packages (snakemake-interface-executor/storage/report/software-deployment), persistence of per-output metadata in .snakemake/metadata, report generator, deployment (conda, containers), linting.

## Dependencies

Moderate: pulp, jinja2, gitpython, jsonschema, nbformat, requests, plus several snakemake-interface-* plugin packages; requires Python >= 3.11.

## Hardware requirements

Small for the engine; scales with the jobs it launches.

## Install complexity

Easy via pip/uv, harder if conda/containers are used for rule environments.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged). `snakemake --version` gives 10.0.0a (an alpha tag). Wrote a 2-rule Snakefile (a: echo > a.txt, b: cp a b); `-n` dry run listed 3 jobs and reasons; real run completed in 0.25 s; `--summary` shows output, date, rule, status. `.snakemake/metadata` stores a per-output record (file names are base64 of the path). Failure: `--list-code-changes` was rejected by this alpha CLI (usage message), so the older flag is gone/renamed. Upstream test suite not run (2,100+ test files, too heavy for the memory budget).

## Integration opportunities for a conjecture ledger

Use as the execution engine for 'scout' and 'critic' passes: each rule is a reproducible step, its metadata (input hashes, code, params) can feed the ledger's provenance, and the report plugin can make receipts. Snakemake already knows how to rerun only changed work, which maps onto 're-verify a conjecture when the dataset or code changes'.

## Limitations

Not a provenance store: metadata is local, mutable and path-keyed; no cryptographic receipts; rule-level scope only (no notion of hypotheses). Alpha main branch, plugin churn. Heavy for a tiny ledger.

## Recommendation

STUDY and integrate as optional runner; do not fork. A thin adapter that writes a ledger event per executed job would be an original contribution.

## Classification

Direct integration candidate

