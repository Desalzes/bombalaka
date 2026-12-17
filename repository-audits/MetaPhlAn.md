# Audit: MetaPhlAn

## Upstream URL
https://github.com/biobakery/MetaPhlAn

## Commit inspected and clone date
- Commit `612a852fa5edd5d95ff3600ab020e9decc073dc1`, branch `master`, commit date 2026-11-26 (version 4.3 per `CHANGELOG.md` and `setup.py`).
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/MetaPhlAn`.

## Primary purpose (plain words)
Species-level "who is in this sample and how much?" for microbial communities. Instead of matching every read to whole genomes, it matches reads to a curated set of marker genes, short stretches that are unique to each species-level genome bin (SGB, a group of genomes sharing at least 95 percent similarity). This makes it small and accurate on relative abundance. StrainPhlAn, included, goes below species to track individual strains.

## Scientific domain
Metagenomics, human and environmental microbiome studies.

## Languages
Python (about 2,360 lines in `metaphlan/metaphlan.py`), R (diversity plots), external calls to Bowtie2 or minimap2.

## License and restrictions
`license.txt` read: MIT-style permissive (copyright 2015 Truong, Segata, Huttenhower). The marker databases are downloaded from `cmprod1.cibio.unitn.it` (University of Trento), not from GitHub; I did not read terms for the database files, so confirm before redistribution.

## Development activity
Pushed 2026-11-26, about 437 stars, only 2 open issues. Active; the 4.3 release (Nov 2026) introduced eukaryotic genome bins (6,035 fungal and protist bins) alongside 71,511 prokaryotic SGBs.

## Architecture
`metaphlan/metaphlan.py` (main profiler: map reads with Bowtie2, count marker hits, estimate abundances with a robust average), `metaphlan/strainphlan.py`, `metaphlan/utils/` (`database_controller.py` for download and index, `merge_metaphlan_tables.py`, `sample2markers.py`, `extract_markers.py`, `calculate_diversity.R`, SGB to GTDB taxonomy mapping tables, `phylophlan/` and `treeshrink/` for trees).

## Dependencies
numpy, h5py, biom-format, biopython, pandas, scipy, requests, dendropy, pysam, phylophlan, plus external Bowtie2 (and minimap2 for long reads).

## Hardware requirements
CPU only; Bowtie2 index of the marker database (the repo does not state a size; from memory it is on the order of tens of GB on disk including the FASTA and index; unverified). Memory is moderate (the 4.3 changelog notes lowered memory use when counting reads in parallel). Runs on 32 GB. Database NOT downloaded here; running `metaphlan --install` fetches it.

## Dataset requirements
FASTQ/FASTA reads (or pre-mapped SAM/mapout) plus the marker database. No samples bundled.

## Install complexity
Low via conda or pip. `uv pip install <path>` took about 11 s in a Python 3.13.15 venv (`bio/_venvs/mp`).

## Tests and reproducibility
Commands run in the cage: `metaphlan --version` printed `MetaPhlAn version 4.3 (24 Nov 2026)` followed by `No complete MetaPhlAn Bowtie2 database found` (expected without a database; a database check noise on a version query is a small usability wart). `metaphlan -h` printed full usage. No profiling run was possible without the database. The repo has no automated test suite visible at top level (no `tests/` directory), so reproducibility relies on pinned database versions (names like `mpa_vJan26_CHOCOPhlAnSGB_202611`).

## Integration opportunities for Discovery Lab
- Marker-based profiler as an independent second opinion to k-mer profilers (Kraken2). Disagreement is a built-in blind control.
- SGB tables give a consistent taxonomy to log in the conjecture ledger.
- Pre-made tool inside nf-core/taxprofiler.

## Limitations
Marker approach cannot see organisms without markers (the "unknown" fraction); database version changes shift results; no test suite in the repo.

## Recommendation
Use (via taxprofiler or directly, database pinned). Contribute upstream only with documentation or tests; few open issues, so little backlog to help with.

## Classification
Direct integration candidate
