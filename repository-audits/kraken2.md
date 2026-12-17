# Audit: Kraken 2

## Upstream URL
https://github.com/DerrickWood/kraken2

## Commit inspected and clone date
- Commit `8d0e7ad9429c08cb60840fc63b8f0c5c901af449`, branch `master`, commit date 2026-11-06.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/kraken2`.

## Primary purpose (plain words)
Taxonomic classification of DNA reads: for each short read from a mixed sample, say which organism (species, genus, family...) it most likely came from. It does this by chopping the read into short fixed-length words (k-mers, here with a compact "minimizer" trick) and looking each word up in a precomputed hash table built from reference genomes, then voting. It is very fast but needs enough RAM to hold the whole reference table.

## Scientific domain
Metagenomics, microbiology, clinical and environmental microbiome profiling.

## Languages
C++ (core classifier, `src/classify.cc`, `compact_hash.cc`, `build_db.cc`), Perl and Bash (database building scripts in `scripts/`).

## License and restrictions
`LICENSE` is MIT (API confirms). Reference genome databases come from NCBI or other sources with their own terms; prebuilt databases published by third parties (for example the Langmead lab index collection) have their own licenses.

## Development activity
Pushed 2026-11-06, about 960 stars, 584 open issues (a large backlog: slow-moving maintenance, community-driven). This checkout is unusually modern: its `tests/` directory has multi-database tests, a golden-output end-to-end suite and a documented known bug, so recent maintainer or contributor work is visible.

## Architecture
`src/`: `classify.cc` (the classifier), `build_db.cc`, `compact_hash.{h,cc}` (the memory-efficient hash table), `mmscanner.{h,cc}` (minimizer scanner), `taxonomy.{h,cc}`, `reports.{h,cc}`, `hyperloglogplus.*` (distinct k-mer counting), `aa_translate.cc` (translated search), `merge.cc`. `scripts/`: `kraken2`, `kraken2-build`, `kraken2-inspect` wrappers, download and masking scripts for standard and 16S (Greengenes, RDP, SILVA) databases. `docs/MANUAL.markdown`. `tests/` has `e2e.sh`, `golden/`, small viral data, `k2db_check.py`, benchmarks.

## Dependencies
C++ compiler with OpenMP, Perl, `rsync` or `wget` for downloads; optional NCBI BLAST `dustmasker`/`segmasker` for masking low-complexity regions.

## Hardware requirements
RAM must hold the database. The manual (as of Jan 2018) gives the default "standard" database as 29 GB of hash table (about 100 GB disk during build, "slightly more than" 29 GB RAM to build). Modern complete databases are larger (not measured here). Low-memory options: `--memory-mapping`, `--max-db-size`, larger k with smaller minimizer, or capped prebuilt indexes ("standard-8/16" style, from third-party hosts; sizes from my memory, not verified). On this 32 GB machine under memory pressure, only capped or small databases are realistic. CPU only, multi-threaded.

## Dataset requirements
FASTQ/FASTA reads plus a Kraken2 database (viral-only database is small; the shipped tiny test database is 420 KB).

## Install complexity
Low. `./install_kraken2.sh <dir>` compiled and installed in about 25 s inside the memory cage into `bio/_builds/k2`. `kraken2-build` database construction (standard library download) is long and network-heavy: not run.

## Tests and reproducibility
Command: `tests/e2e.sh bio/_builds/k2 bio/_builds/k2work` inside the cage. Result: `Summary: 75 passed, 0 failed, 5 expected failures, 0 unexpected passes, 0 skipped (42.7s; kraken2-build 0.30s)`. The suite prints a named expected failure `k2.build.cht_cell_40: known bug: 40-bit cells with value_bits < 8 lose key bits in 32-bit int shifts (compact_hash.h CompactHashCell40::hashed_key)`. This is a documented, approachable C++ bug that could be an upstream contribution target for someone comfortable with bit-level code.

## Integration opportunities for Discovery Lab
- Fast first-pass profiler for metagenomics smoke tests with the tiny bundled database (offline, seconds).
- Wrapped already in nf-core/taxprofiler; call it there for standard output formats and comparisons with MetaPhlAn.
- The golden-output test style (frozen expected outputs, differential comparison `pr_compare.py` read by read) is an excellent template for Discovery Lab regression tests.
- Pair with Bracken to turn read assignments into abundance estimates.

## Limitations
Classification depends heavily on the chosen database; k-mer matches can be false positives at low confidence thresholds; database RAM; large issue backlog.

## Recommendation
Use (wrapped, pinned to commit and database version). Study the tests; consider contributing the 40-bit hash-cell fix.

## Classification
Direct integration candidate
