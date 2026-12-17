# Audit: nf-core/mag

## Upstream URL
https://github.com/nf-core/mag

## Commit inspected and clone date
- Commit `db7772f748fd160aabc0e7fde40c15ea8f388664`, branch `main`, commit date 2026-10-08.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/mag`.

## Primary purpose (plain words)
A Nextflow pipeline that reconstructs individual microbial genomes out of a mixed-community DNA sample. "MAG" means metagenome-assembled genome: first the short DNA reads are stitched together into longer pieces (contigs, "assembly"), then pieces that look like they come from the same organism are grouped ("binning"), then each bin is scored for completeness and contamination and given a taxonomic name.

## Scientific domain
Metagenomics, microbial genomics.

## Languages
Nextflow DSL2, Groovy config, YAML/JSON.

## License and restrictions
MIT (API). Wrapped tools carry their own licenses; large reference databases (GTDB, CAT_nr) have their own terms.

## Development activity
Pushed 2026-12-10, about 330 stars, 89 open issues. Active; template 4.0.3. Open "help wanted": #455 make all pipeline steps opt-in.

## Architecture
`subworkflows/local/` has `preprocessing_shortread`, `preprocessing_longread`, `hostremoval_*`, `assembly_*` (MEGAHIT, SPAdes, hybrid, long-read), `binning` (MetaBAT2, MaxBin2, CONCOCT, COMEBin, MetaBinner), `binning_refinement` (DAS Tool), `bin_qc` (BUSCO, CheckM, CheckM2, GUNC), `gtdbtk`, `catpack`, `domain_classification` (Tiara), `virus_identification` (geNomad), `ancient_dna` and `binning_pydamage`. `modules.json` pins about 395 lines of module versions; `tests/` holds nf-test files (`test_hybrid`, `test_assembly_input`, `test_alternatives`...) with snapshots.

## Dependencies
Nextflow, a container runtime. Many tools: fastp, MEGAHIT, SPAdes, Prodigal, Prokka, Bowtie2, BUSCO, CheckM2, GTDB-Tk, CAT.

## Hardware requirements
Assembly is the memory hog: SPAdes/MEGAHIT on real complex samples (soil, gut) routinely need 64 GB or more RAM and many hours; 32 GB with the current memory pressure is only enough for tiny or simulated samples. Reference databases from `docs/usage.md`: the default CAT database is "very large at ~200 GB" (and "over 200 GB" to download), GTDB-Tk "~110 GB". CheckM2 and BUSCO databases are smaller. No GPU use. These sizes make a full run NOT feasible locally; only the CI test profile (tiny data) is plausible, and was not run because Nextflow is absent.

## Dataset requirements
Samplesheet of paired short reads (and optionally long reads or pre-made assemblies). Public data from ENA / SRA; test data from `nf-core/test-datasets`.

## Install complexity
Medium to high (Nextflow, containers, multiple large databases).

## Tests and reproducibility
Not executed (no Nextflow). Inspected snapshot tests under `tests/`. The usage doc itself warns that GTDB-Tk placement "is not guaranteed to be reproducible", a candid note useful for provenance design.

## Integration opportunities for Discovery Lab
- Target for a later stage: after taxonomic profiling, MAG recovery from public accessions is where novel-lineage claims arise.
- Output tables (bin quality, taxonomy) are well-structured inputs for a candidate-pattern ledger.
- Pre-existing MAG catalogs (MGnify) may be a cheaper starting point than running assembly locally.

## Limitations
Local hardware cannot run realistic samples; databases are huge; results (bin quality) depend on many thresholds.

## Recommendation
Study only for now; use via a larger machine or cloud later. Prefer starting from MGnify's published MAGs.

## Classification
Research reference
