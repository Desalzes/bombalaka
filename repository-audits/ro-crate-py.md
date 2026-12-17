# ro-crate-py

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/ResearchObject/ro-crate-py (PyPI: rocrate)

## Commit inspected and clone date (2026-12-17)

7f0c641489ad8d45faae893f3a446859f6fc9f73 (master, last commit 2026-12-02). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/ro-crate-py.

## Primary purpose

Python library and CLI to create, read and modify RO-Crate packages (JSON-LD metadata file ro-crate-metadata.json plus payload), including Workflow RO-Crate and provenance crate helpers.

## Domain

Research data packaging and FAIR metadata (RO-Crate community; used by WorkflowHub, Galaxy, Snakemake, cwltool).

## Languages

Python.

## License

Apache-2.0.

## Development activity

Moderately active. 40 commits since 2026-10-01; about 91 stars; 15 open issues; tiny maintainer pool, version bump 2026-12-02.

## Architecture (key modules/paths)

rocrate/rocrate.py (ROCrate class), rocrate/model (Dataset, File, Person, ContextEntity, Workflow, TestSuite...), rocrate/cli.py (`rocrate init/add`), rocrate/metadata.py, rocrate/utils.py, rocrate/templates and data (profile and context files).

## Dependencies

Light (requests, jinja2, python-dateutil, arcp, click etc.).

## Hardware requirements

None.

## Install complexity

Trivial: `uv pip install ./ro-crate-py`.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged). Created ROCrate, set name, add_file of a dummy file, wrote crate_out: produced ro-crate-metadata.json conforming to https://w3id.org/ro/crate/1.3 with a Dataset root, hasPart and datePublished. Upstream tests not run. Observation: written crate is a plain directory; the file hash is not recorded by default (no sha256 in metadata unless added by hand), so receipts need an extra step.

## Integration opportunities for a conjecture ledger

Natural container for an 'experiment receipt' bundle: one crate per conjecture run holding the query params, scripts, outputs and a Workflow Run Crate/Provenance Run Crate profile description, with sha256 added as contentSize/sha256 properties. Reviewers (and Zenodo/WorkflowHub) can already consume it. A ledger record could point to a crate by digest.

## Limitations

Library does not enforce profiles or hashes; no signing; crate is mutable on disk; 1.3 spec is new, tooling support uneven. Run-crate profile helpers are mostly in other tools (runcrate), not in this library.

## Recommendation

USE for receipts packaging; contribute upstream if hash and profile validation helpers are wanted.

## Classification

Direct integration candidate

