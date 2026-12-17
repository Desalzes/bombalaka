# Audit: DeepVariant

## Upstream URL
https://github.com/google/deepvariant

## Commit inspected and clone date
- Commit `45f2627504c59785ea2b88d0256a2ec347bce7b4`, branch `r1.10` (the default branch of the clone, release 1.10), commit date 2026-03-18. The GitHub API shows `pushed_at` 2026-12-02, so other branches or tags moved later than this checkout.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/deepvariant`.

## Primary purpose (plain words)
Variant calling: given DNA reads already lined up against a reference genome (a BAM or CRAM file), find where this person's (or organism's) DNA differs from the reference, such as single-letter changes and small insertions or deletions. DeepVariant turns each candidate site into a small "pile-up image" and a neural network classifies it as real or an error. Output is a VCF file (the standard list of variants).

## Scientific domain
Genomics (human germline variant calling; sibling tools DeepTrio for parent-child trios and DeepSomatic for cancer).

## Languages
Python, C++ (pile-up image generation, `allelecounter.cc`, `direct_phasing.cc`), built with Bazel; TensorFlow/Keras for the model.

## License and restrictions
`LICENSE` is BSD-3-Clause (API). Trained models were trained on human data; README states diploid only and "models ... only trained on human data". Model checkpoints are downloaded separately and I did not read their terms (not fetched); check before redistribution.

## Development activity
Pushed 2026-12-02, about 3,860 stars, only 4 open issues (the team closes most). Maintained by Google; steady release cadence.

## Architecture
`deepvariant/`: `make_examples.py` and `make_examples_core.py` (about 3,900 lines: builds pile-up tensors), `call_variants.py` (about 1,100 lines: neural network inference), `postprocess_variants.py` (writes VCF/gVCF), `keras_modeling.py`, `data_providers.py`, `channels/`, `labeler/`, `haplotypes.py`, C++ helpers. Separate `deeptrio/`, many `Dockerfile.*` variants, and `docs/` with case studies for Illumina, PacBio HiFi, Oxford Nanopore, RNA-seq, pangenome-aware modes.

## Dependencies
TensorFlow, Abseil, Bazel toolchain, CLIF/protobuf, htslib; typically consumed as a Docker image (`google/deepvariant:<version>` and `-gpu`).

## Hardware requirements
Per the docs, only `call_variants` uses the GPU (one GPU at a time); `make_examples` and `postprocess_variants` are CPU. A whole human genome at 30x depth is a multi-hour, many-core job and wants a lot of CPU and tens of GB of RAM and disk (BAM is about 60-100 GB; I did not verify RAM figures from the docs). A RTX 5060 Ti with 16 GB VRAM is adequate for inference in principle (it is small-model inference), but the 1.10 TensorFlow Docker image may not support Blackwell GPUs (compute capability 12.0) without a newer build: unverified. Realistic local use: bacterial or small genomes, or exome slices.

## Dataset requirements
A reference FASTA and an aligned BAM/CRAM (needs a separate aligner such as BWA-MEM or minimap2). The docs' quick-start downloads a small public test set; the whole-genome case study needs tens of GB.

## Install complexity
High from source (Bazel, TensorFlow, CLIF); low via Docker. Docker is available here but no image was pulled (images are multi-GB, outside the "no large downloads" rule).

## Tests and reproducibility
Not run. Inspected: many `*_test.py` / `*_test.cc` next to the code; documented metrics in `docs/metrics.md`; deterministic Docker releases. DeepVariant results are among the most benchmarked in genomics (Genome in a Bottle truth sets).

## Integration opportunities for Discovery Lab
Limited for metagenomics (the models are human diploid). Possible as a "reference tool" for verifying a variant-related claim, or for bacterial isolate work after retraining (the docs link a blog on non-human models). The `docs/` case studies are a model of how to publish reproducible commands and metrics.

## Limitations
Human/diploid focus; heavy build; only 4 open issues so few easy entry points; GPU image compatibility with newest GPUs unverified.

## Recommendation
Study only (as a design reference for truth-set-based benchmarking). Do not integrate in a first phase.

## Classification
Research reference
