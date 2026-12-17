# cwltool

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/common-workflow-language/cwltool

## Commit inspected and clone date (2026-12-17)

72c1c66468522cf57bab9b886b7f85389b07a0f7 (main, last commit 2026-12-17). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/cwltool.

## Primary purpose

Reference implementation of the Common Workflow Language standard (v1.0 to v1.3 extensions): runs CWL tools and workflows locally with Docker/Podman/Singularity support and can emit a CWLProv research object.

## Domain

Portable workflow execution and provenance (bioinformatics heavy).

## Languages

Python.

## License

Apache-2.0.

## Development activity

Active. 48 commits since 2026-10-01 (many dependency bumps); about 377 stars; 496 open issues.

## Architecture (key modules/paths)

src/cwltool/main.py, command_line_tool.py, workflow.py, job.py, docker.py, builder.py, checker.py, cwlprov/ (research object, PROV writer, BagIt), executors.py, extensions-v1.x.yml.

## Dependencies

cwl-utils, schema-salad, rdflib, prov, ruamel.yaml, bagit-like tooling, mypy-extensions, etc.

## Hardware requirements

Small; Docker optional.

## Install complexity

Easy via pip/uv.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged). Ran a 1-step CommandLineTool (echo) with `--provenance prov_out`: first attempt used `--m hello` and the tool rejected it ('-m required') but still produced a research object; second run with `-m hello` succeeded. Output is a BagIt bag (sha1/sha256/sha512 tag manifests) with metadata/manifest.json (conformsTo https://w3id.org/cwl/prov/0.6.0), and PROV in six serializations (json, jsonld, nt, provn, ttl, xml). The `prov` library from this audit set loaded primary.cwlprov.json: 16 records. Upstream tests not run.

## Integration opportunities for a conjecture ledger

Proof that a PROV + BagIt + hashes 'receipt' is generated for free by a runner: a ledger can adopt the CWLProv layout (or the newer Provenance Run Crate) rather than invent one. Each scout run could be a CWL tool whose receipt digest is stored in the record's provenance field.

## Limitations

CWL authoring is verbose; tied to the CWL execution model; PROV is run-level, not claim-level; sha1 is the primary manifest hash though sha256 and sha512 are also present.

## Recommendation

STUDY the cwlprov layout; use cwltool optionally for receipt generation.

## Classification

Research reference

