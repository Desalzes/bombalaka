# Audit: MMseqs2

## Upstream URL
https://github.com/soedinglab/MMseqs2

## Commit inspected and clone date
- Commit `32b48e93affa7df07b0c4331cff06cac1741716e`, branch `master`, commit date 2026-12-16.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/MMseqs2`.

## Primary purpose (plain words)
Very fast search and grouping of DNA or protein sequences. Given a set of query sequences and a big collection of known sequences, it finds the similar ones (homologs, relatives with a shared ancestor) hundreds of times faster than BLAST, and it can cluster millions of sequences into families, assign taxonomy, and build the alignments that structure predictors like AlphaFold and ColabFold consume.

## Scientific domain
Sequence analysis for metagenomics, protein families, structure prediction preparation, evolution.

## Languages
C++ (about 65,000 lines under `src/`), CMake build, bundled third-party libraries in `lib/` (ksw2, zstd, simde, libmarv for GPU, block-aligner (Rust, via corrosion), tantan).

## License and restrictions
`LICENSE.md` read: MIT. Permissive. The README asks users to cite the Nature Methods 2025 GPU paper and earlier papers. Databases you search have their own terms.

## Development activity
Pushed 2026-12-16, about 2,190 stars, 258 open issues. Very active; no "good first issue" labels.

## Architecture
`src/MMseqsBase.cpp` and `CommandDeclarations.h` register about 100 commands; modules: `prefiltering/` (fast k-mer pre-selection), `alignment/`, `clustering/`, `linclust/` (linear-time clustering), `taxonomy/`, `multihit/`, `workflow/` (shell-script based high-level workflows: `easy-search`, `easy-cluster`, `easy-taxonomy`, `easy-linclust`), `commons/` (database format, parameters), `util/`. Own on-disk database format. `examples/` has `DB.fasta` (20,000 sequences) and `QUERY.fasta` (500).

## Dependencies
Build: CMake, a C++ compiler (gcc present). Optional: MPI, zlib, bzip2, CUDA for GPU. Prebuilt static binaries exist (AVX2/SSE4.1/ARM64) and a GPU build.

## Hardware requirements
CPU: runs on x86_64 with SSE4.1 or AVX2 (this Ryzen 7600X supports AVX2). Memory rule from README: about 1 byte per residue of the target database for `search`, and per sequence residue for `cluster`/`linclust`; it automatically splits databases to fit RAM (`--split-memory-limit`). GPU: supported on Turing or newer NVIDIA cards, full speed on Ampere or newer; the RTX 5060 Ti (Blackwell) is newer, but the precompiled GPU build's compatibility with Blackwell was not tested and my CPU build had no GPU enabled. Reference databases for protein search (UniRef90, UniRef50, Swiss-Prot, GTDB) range from a few GB to over 100 GB; these were NOT downloaded.

## Dataset requirements
Any FASTA/FASTQ. The repo bundles a small example pair. For useful science, a reference database (UniRef, NR, GTDB, Pfam profiles).

## Install complexity
Low to medium. Built from source with `cmake -DCMAKE_BUILD_TYPE=Release` then `make -j3` inside a user systemd unit capped at 3 GB RAM, nice 15: success (status 0), binary about 21.7 MB, under about 10 minutes wall time (not timed precisely). Build files at `bio/_builds/mmseqs` (outside the clone). `mmseqs version` printed `32b48e93affa7df07b0c4331cff06cac1741716e`.

## Tests and reproducibility
Commands run (CPU build, 3 threads, cage):
- `mmseqs easy-search examples/QUERY.fasta examples/DB.fasta aln.m8 tmp --threads 3`: completed in 5.4 s wall; 12,901 alignment lines (tab-separated: query, target, identity, length, mismatches, ..., e-value, bit score), e.g. `F8AM08 Q6M187 0.661 ... 9.701E-296 911`.
- `mmseqs easy-cluster examples/DB.fasta clu tmp2 --threads 3`: completed in 24.7 s; 20,000 rows covering 5,781 clusters.
The regression-test scripts under `util/regression` were not run (they need external data).

## Integration opportunities for Discovery Lab
- Best reusable engine for "is this sequence related to anything known?" claims and for clustering metagenomic proteins into families, a natural pattern-mining substrate.
- Dedup/cluster step to avoid claiming "novelty" for near-copies.
- Command line is scriptable and deterministic given a fixed database, easy to log in a provenance record.
- Supplies the MSAs for ColabFold, so it is the cheapest path to local protein structure prediction.

## Limitations
Sensitivity vs BLAST/HMMER depends on the `-s` setting; databases large; its own database format is opaque to generic tools; GPU path needs matching drivers.

## Recommendation
Use (as an external tool wrapped by Discovery Lab, pinned by commit and database version). No fork needed.

## Classification
Direct integration candidate
