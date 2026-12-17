# nanopub

Audit date 2026-12-17. Cloned content was treated as data; no instructions found in the repository were followed.

## Upstream URL

https://github.com/Nanopublication/nanopub-py (previously fair-workflows/nanopub; redirects)

## Commit inspected and clone date (2026-12-17)

07f4776360b26fa0b33aeb3fe43ee0c010fcf1d9 (main, last commit 2026-11-30). Shallow clone on 2026-12-17 at /home/desalzes/projects/bombalaka-sources/repro/nanopub.

## Primary purpose

Python client to create, sign (RSA, trusty URIs), publish and search nanopublications: small RDF named-graph units with assertion, provenance and publication info, published to a decentralized network of servers.

## Domain

Scholarly claims as machine-readable, signed, citable units (life sciences origin).

## Languages

Python (>=3.12).

## License

Apache-2.0.

## Development activity

Active. 23 commits since 2026-10-01; about 38 stars; 14 open issues; semantic-release setup; FDO (FAIR Digital Object) module present.

## Architecture (key modules/paths)

nanopub/nanopub.py (Nanopub class with sign, publish, is_valid, has_valid_trusty), sign_utils.py, trustyuri/, client.py (network access), sparql.py, profile.py (ORCID-linked key profile), templates/, fdo/.

## Dependencies

rdflib, requests, typer, yatiml, pycryptodome, SPARQLWrapper, pyshacl.

## Hardware requirements

None.

## Install complexity

Easy to install; publishing needs a key profile (ORCID or local setup) and network access, which I did not set up.

## Tests and reproducibility (what I ran, result)

Installed in scratch venv (caged); `import nanopub` succeeded. Did NOT sign or publish anything (needs a key profile and publishing is a public action). Read the source: a Nanopub has assertion/provenance/pubinfo graphs and can be validated offline for signature and trusty hash. Upstream tests not run.

## Integration opportunities for a conjecture ledger

Closest existing model of a 'conjecture record': assertion (the conjecture), provenance (evidence and agents), pubinfo (signature and trusty URI content hash). The ledger could emit a nanopub per status transition so claims become citable and globally contradiction-searchable. The trusty URI scheme is a ready-made content-hash identity, comparable to Wingnut SHA-256 receipts.

## Limitations

RDF/SPARQL learning curve; identity tied to ORCID/RSA keys; public network is not append-only privacy-friendly for unreleased hypotheses; small community; nothing about adversarial logs (would need a template).

## Recommendation

STUDY now; use as an optional publication target for verified records. Possible contribution: a nanopub template for 'conjecture status change with adversarial checks'.

## Classification

Research reference

