# Audit: Biopython

## Upstream URL
https://github.com/biopython/biopython

## Commit inspected and clone date
- Commit `407d047c481d6d516c94c153dc9ad86992b8a9ed`, branch `master`, commit date 2026-12-17.
- Shallow clone (`--depth 1`) on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/biopython`.

## Primary purpose (plain words)
A Python toolbox for reading, writing and handling the basic data objects of biology: DNA, RNA and protein sequences, sequence files (FASTA, GenBank, FASTQ), sequence alignments, 3D protein structure files (PDB), evolutionary trees, and downloads from NCBI (the US public biology database). It is "plumbing": it does not discover anything itself, but almost every other Python bio tool uses it to read and write files.

## Scientific domain
Cross-cutting: genomics, proteomics, structural biology, phylogenetics (evolutionary trees), database access.

## Languages
Python (mostly), with C extensions for speed (for example `Bio/cpairwise2module.c`, the pairwise aligner).

## License and restrictions
`LICENSE.rst` read: the "Biopython License Agreement" (a permissive, BSD-like license: use, copy, modify and distribute for any purpose with notices kept). Some files are dual-licensed with the BSD 3-Clause License, with a stated plan to dual-license everything. GitHub's detector reports "NOASSERTION" only because the text is custom. No non-commercial clause, no weights. Compatible with Apache-2.0 use as a dependency; do not copy code into Discovery Lab without keeping its notices.

## Development activity
Pushed 2026-12-17, about 5,300 stars, 637 open issues (API). Very active, long-lived (project dates from the late 1990s). Several "good first issue" items open (for example #5459, #5460, #5461: security-lint cleanups in `Bio/PDB/NACCESS.py`, `Bio/PDB/ResidueDepth.py`, `Tests/test_Phylo.py`; #3990: an AlphaFold-database download interface in the style of `PDBList`).

## Architecture
- `Bio/Seq.py`, `Bio/SeqRecord.py`, `Bio/SeqFeature.py`: core sequence objects.
- `Bio/SeqIO/`, `Bio/AlignIO/`, `Bio/SearchIO/`: parsers and writers for dozens of file formats.
- `Bio/Align/` and `Bio/pairwise2.py`: pairwise and multiple sequence alignment.
- `Bio/PDB/`: structure parsing (PDB, mmCIF), selection, superposition.
- `Bio/Phylo/`: tree reading, drawing and manipulation.
- `Bio/Entrez/`, `Bio/ExPASy/`, `Bio/UniProt/`, `Bio/KEGG/`: web database access.
- `Bio/motifs/`, `Bio/HMM/`, `Bio/PopGen/`, `Bio/codonalign/`: motifs, hidden Markov models, population genetics.
- `Tests/` (293 entries) holds the test files and bundled sample data; `Doc/` holds the long tutorial.

## Dependencies
Runtime: only `numpy` (from `pyproject.toml`). Optional extras (matplotlib, reportlab, networkx, etc.) for drawing. Very light.

## Hardware requirements
Pure CPU. Negligible memory for normal use. No GPU. Large genome files are parsed record by record, so 32 GB RAM is more than enough; the memory-tight machine is not a problem.

## Dataset requirements
None to install. Bundled test data in `Tests/`. Network calls to NCBI are optional (and skipped by `--offline`).

## Install complexity
Low. `uv pip install <path>` compiled the C extensions in about 36 s under the memory cage (Python 3.13.15 venv, numpy 2.5.5, `biopython 1.90.dev0`). Installing from a source tree needs a C compiler. The test runner `Tests/run_tests.py` also needs `setuptools`, which is not declared as a dependency, so a clean venv fails until it is installed.

## Tests and reproducibility
Commands run (inside `systemd-run --user --scope -p MemoryMax=3G -p MemorySwapMax=0 nice -n 15`, venv at `bio/_venvs/bp`):
- `python run_tests.py --offline test_SeqIO test_pairwise_aligner test_Seq test_GenBank test_PDB_Selection test_Phylo`: first attempt FAILED with `ModuleNotFoundError: No module named 'setuptools'`. After `uv pip install setuptools`: 5 of 6 passed in 12.7 s; `test_Seq` "failed to import" only because that module name does not exist (my typo; the sequence tests are named differently), not a Biopython fault.
- `python run_tests.py --offline test_seq test_AlignIO test_Entrez`: `test_AlignIO` and `test_Entrez` ok (3 tests, 4.6 s; the `test_seq` name also gave no output of its own, so treat sequence-object coverage as unconfirmed).
- Smoke script (`python -I -c ...`): translated `ATGGCCATTGTAATGGGCCGCTGA` to `MAIVMGR*`; aligned `GATTACA` vs `GATACA` (score 5.0); parsed `Tests/GenBank/NC_005816.gb` (record NC_005816.1, 9609 bases, 41 features).
Result: works as documented; test suite is large and offline-capable.

## Integration opportunities for Discovery Lab
- Default file-format layer: read FASTA/FASTQ/GenBank/PDB/trees into Python objects in any Discovery Lab pipeline.
- Cheap "ground truth" helpers (translation, reverse complement, GC content, simple alignment) for sanity checks on agent-generated claims.
- NCBI Entrez access for pulling accessions (respect NCBI rate limits and set an email).
- Candidate for the verification step in a conjecture ledger: re-compute a sequence statistic independently.

## Limitations
Not built for huge data (no streaming indexes for terabyte reads); alignment speed is far below specialised tools (MMseqs2, DIAMOND); some modules are old and in maintenance mode; API occasionally deprecates (see `DEPRECATED.rst`).

## Recommendation
Use (as a dependency). Contribute upstream if small fixes arise (the open "good first issue" items are approachable).

## Classification
Foundational infrastructure
