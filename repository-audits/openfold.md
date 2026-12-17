# Audit: OpenFold

## Upstream URL
https://github.com/aqlaboratory/openfold

## Commit inspected and clone date
- Commit `be2ec1841f16c966c65ae0e7599ebbadc725757d`, branch `main`, commit date 2025-12-16.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/openfold`.

## Primary purpose (plain words)
An open, trainable re-implementation in PyTorch of AlphaFold 2, the neural network that predicts the 3D shape of a protein from its amino-acid sequence. It lets researchers run predictions, and also retrain or fine-tune the network, which the original DeepMind release did not allow.

## Scientific domain
Protein structure prediction (structural biology, protein function).

## Languages
Python (PyTorch), with custom CUDA kernels built at install.

## License and restrictions
Code: Apache-2.0 (`LICENSE` read; same as our repo). Weights are a separate matter (README "Copyright Notice"): DeepMind's AlphaFold pretrained parameters are CC BY 4.0 (replacing the earlier non-commercial CC BY-NC 4.0 as of January 2022). OpenFold's own retrained weights are downloaded by separate scripts (`scripts/download_openfold_params*.sh`); I did not find a separate license statement in the repo for those, so confirm on the hosting page before use. AlphaFold-Multimer v2.3 weights are separate downloads with their own terms (not read). The training/inference databases (UniRef90, MGnify, BFD, PDB70, UniClust30) each carry their own terms.

## Development activity
About 3,470 stars, 249 open issues, but `pushed_at` is 2025-12-16: no commits in the 12 months before the clone date. Effectively maintenance-quiet. Old "good first issue" items (#16 chunk_layer memory-inefficient, #33 low-memory attention slow, #190) are performance-oriented and not trivial.

## Architecture
`openfold/model/`: `model.py` (AlphaFold wrapper), `evoformer.py`, `structure_module.py`, `msa.py`, `triangular_attention.py`, `triangular_multiplicative_update.py`, `template.py`, `primitives.py`. `openfold/data/` (feature pipeline, alignment tools wrappers), `openfold/utils/` (loss, kernels, chunking `chunk_utils.py`, DeepSpeed/cuEquivariance/TensorRT helpers). Entry points: `run_pretrained_openfold.py`, `train_openfold.py`, `thread_sequence.py`. `tests/` has about 25 unit-test modules (with bundled test data) and docs under `docs/source/`.

## Dependencies
`environment.yml`: Python 3.10, PyTorch 2.5 with CUDA 12.4, pytorch-lightning, DeepSpeed 0.14.5, biopython, plus external alignment programs (HHblits, HMMER, Jackhmmer, Kalign). Linux only. Installed through mamba.

## Hardware requirements
Inference needs a CUDA GPU; low-memory attention chunking allows long chains. A 16 GB card (RTX 5060 Ti) can fold typical single proteins (a few hundred residues) and, with chunking, longer ones, per the docs' claims (the docs claim substantial memory reductions with DeepSpeed's kernel); I did not run it. Risk: the pinned CUDA 12.4 / PyTorch 2.5 stack predates Blackwell GPUs, so a rebuild with newer PyTorch is probably required (unverified). The databases are the real constraint: the full AlphaFold database set (UniRef90, MGnify, BFD, UniClust30, PDB70, mmCIF) is hundreds of GB to over 2 TB, built by `scripts/download_alphafold_dbs.sh` (not run). A "SoloSeq" single-sequence mode avoids the databases at lower accuracy (`docs/source/Single_Sequence_Inference.md`). Training needs multi-GPU and the OpenProteinSet data (not feasible locally).

## Dataset requirements
Sequence databases for MSAs (or precomputed alignments), PDB mmCIF structures, and model parameter files. Not downloaded here.

## Install complexity
High: conda env, custom CUDA kernel compilation, library path fixes (FAQ lists GLIBCXX and CUDA mismatch errors), large weight downloads.

## Tests and reproducibility
Not run. Importing it would require installing PyTorch and CUDA extensions (several GB), outside the allowed footprint and the memory cage. Inspected: `scripts/run_unit_tests.sh` wrapper around Python `unittest`; tests expect weights placed in `openfold/resources`; comparison tests against AlphaFold need a second environment.

## Integration opportunities for Discovery Lab
- Protein-structure domain: predict structures for proteins discovered in metagenomes (gene products of unknown function), then compare with known folds (Foldseek).
- A source of ground-truth-checkable claims (predicted vs experimental structures, pLDDT confidence).
- More practical today: newer open models (Boltz, ESMFold2) or MMseqs2/ColabFold's lighter pipeline.

## Limitations
Stale since December 2025; superseded in capability by newer models; heavy databases; old CUDA pins; AlphaFold 2 does not predict interactions with small molecules or nucleic acids.

## Recommendation
Study only; prefer ColabFold-style MSA through MMseqs2 or Boltz for actual use.

## Classification
Research reference
