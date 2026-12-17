# prov

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/trungdong/prov (PyPI: prov)

## Commit inspected and clone date (2026-12-17)

fedc6dc0797f21ce7b81523afa4e2babdccba15d (main, last commit 2026-12-11). Shallow clone (depth 1) on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/prov.

## Primary purpose

Python implementation of the W3C PROV data model: build provenance documents (entities, activities, agents, derivations, bundles) and serialize to PROV-JSON, PROV-N, PROV-XML, RDF; export to graphs and DOT.

## Domain

General scientific provenance (standards library).

## Languages

Python (>=3.10.7).

## License

MIT. Zero runtime dependencies listed in pyproject (optional extras for RDF/XML/graph).

## Development activity

Active. 100+ commits since 2026-10-01 (API cap), mostly dependency bumps plus maintenance; about 149 stars; 25 open issues. Repo has ROADMAP.md, planning/ and benchmarks/ dirs.

## Architecture (key modules/paths)

src/prov/model (ProvDocument, records, bundles), src/prov/serializers (json, xml, rdf, provn), src/prov/graph.py (networkx conversion), src/prov/dot.py (visualization), src/prov/tests.

## Dependencies

None at runtime for core; optional networkx, rdflib, lxml, pydot.

## Hardware requirements

None. Pure Python, runs in a few MB of RAM.

## Install complexity

Trivial: `uv pip install ./prov`, installed in seconds.

## Tests and reproducibility (what I ran, result)

Installed into scratch venv (caged, MemoryMax=3G). Built a ProvDocument with an entity (ex:conj-0001), an activity carrying an ex:code_commit attribute, an agent, wasGeneratedBy and wasAssociatedWith; serialized to PROV-JSON and deserialized: round trip equality = True. Also used it to load a cwltool-produced primary.cwlprov.json (16 records). Upstream test suite not run (not needed for the smoke test; ~1,700 test files indicates a large corpus of serializer fixtures).

## Integration opportunities for a conjecture ledger

Ideal low-level vocabulary for the 'provenance' and 'adversarial_log' parts of a conjecture record: a conjecture is an Entity, each scout/critic pass an Activity, each agent/model an Agent, with wasDerivedFrom links between candidate, falsified and reproduced states. Records can be stored append-only as PROV-JSON, and the ledger hash chain can reference the PROV document digest. Gives free interop with cwltool, RO-Crate provenance profile, and Snakemake exports.

## Limitations

PROV says nothing about claim semantics (status, evidence strength); needs a custom ontology layer. PROV-JSON documents are mutable objects: immutability and chaining must come from the ledger, not from this library. Verbose for high-volume logging.

## Recommendation

USE as the interchange serialization for ledger provenance (optional export, keep the ledger's own JSON as source of truth).

## Classification

Foundational infrastructure

