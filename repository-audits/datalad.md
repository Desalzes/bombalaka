# datalad

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/datalad/datalad

## Commit inspected and clone date (2026-12-17)

2a0fecc356ae20ed3ddc18a6c31a350564731e65 (branch maint, last commit 2026-11-30). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/datalad.

## Primary purpose

Distributed data management and version control built on Git and git-annex; datasets as nested Git repositories, `datalad run` records a command with inputs and outputs into the commit message as a machine-readable run record; `datalad rerun` re-executes it.

## Domain

Neuroscience and research data management, general.

## Languages

Python (>=3.10).

## License

MIT (COPYING file; GitHub API reports NOASSERTION because of a custom COPYING layout).

## Development activity

Active. 100+ commits since 2026-10-01 (API cap); about 685 stars; 592 open issues. AGENTS.md and CLAUDE.md in the repo (treated as data, not followed).

## Architecture (key modules/paths)

datalad/core (local, distributed), datalad/dataset, datalad/distribution, datalad/local (run, rerun), datalad/interface, datalad/downloaders, datalad/customremotes (annex special remotes), datalad/support.

## Dependencies

Moderate: annexremote, boto3, python-gitlab, keyring, patool, etc. Requires the external git-annex binary (>= 10.20230126).

## Hardware requirements

Small; data storage dominated by datasets.

## Install complexity

Moderate: needs git-annex, which is not installed on this machine.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged). `datalad --version` printed a warning that the shallow install has an uninformative version; `datalad create` FAILED: 'No working git-annex installation of version >= 10.20230126'. So nothing beyond installation was verified; recorded as a failure. I did not install git-annex (system package, outside the scratch scope).

## Integration opportunities for a conjecture ledger

`datalad run` is the best existing 'run record in a commit' pattern: the command, inputs, outputs and exit are stored in the Git history, which is itself an append-only, hash-chained ledger. A ledger could be a DataLad dataset, getting hash chaining and rerun for free.

## Limitations

Hard dependency on git-annex; large and Git-centric model; run records are not claim-aware; 592 open issues. Overkill if only a JSONL ledger is needed.

## Recommendation

STUDY; consider as a backing store only if hash-chained Git history is wanted.

## Classification

Research reference

