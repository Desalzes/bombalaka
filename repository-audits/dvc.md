# dvc

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/treeverse/dvc (formerly iterative/dvc; GitHub redirects)

## Commit inspected and clone date (2026-12-17)

b59add99ee667f2b352cc1be337619f965fe3fea (main, last commit 2026-11-06, version string 0.1.dev1 from shallow clone). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/dvc.

## Primary purpose

Data version control: Git-like versioning of data and models via content-addressed cache and .dvc/dvc.lock files, pipeline stages with dependency/output hashes, experiments and remotes.

## Domain

ML and data science data versioning.

## Languages

Python (>=3.9).

## License

Apache-2.0.

## Development activity

Mature but slowing: 8 commits since 2026-10-01 per API sample; about 16k stars; 259 open issues. Maintenance mode risk (the company behind it was acquired in 2025; treat as an observation to verify).

## Architecture (key modules/paths)

dvc/repo (core repository ops), dvc/stage, dvc/dependency, dvc/output, dvc/cachemgr.py, dvc/dvcfile.py, dvc/commands, dvc/api, plus separate packages dvc-data, dvc-objects, dvc-task.

## Dependencies

Heavy-ish: dvc-data, dvc-objects, dulwich, celery, kombu, hydra-core, omegaconf, networkx, fsspec, gto etc.

## Hardware requirements

Small; storage scales with tracked data.

## Install complexity

Easy via pip/uv; remotes need extra backends.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged). `git init`, `dvc init`, `dvc add data.txt` (wrote data.txt.dvc with md5 and size), `dvc stage add -n s1 ... 'cp data.txt out.txt'`, `dvc repro` produced dvc.lock recording md5 of the dependency and output. Works. Hash algorithm is md5 by default, not sha256 (note for a SHA-256 receipts policy). Upstream tests not run.

## Integration opportunities for a conjecture ledger

Provides content-addressed dataset pinning and a lock file that is a ready-made 'what exact data and code produced this' record. A ledger could reference dvc.lock hashes in the evidence ref_id for accessions that were downloaded and cached. Useful for large metagenome slices.

## Limitations

md5 hashing by default; designed around Git workflows and mutable remotes, not append-only ledgers; lock files record no agent identity or adversarial checks; project momentum is lower than before.

## Recommendation

STUDY; use optionally for data pinning, do not depend on it.

## Classification

Research reference

