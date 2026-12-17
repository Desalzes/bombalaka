# Catalog: biological research infrastructure

Prepared 2026-12-17 for Discovery Lab. Last-push dates and licenses come from the GitHub API (`gh api repos/X/Y`) on that date; "inspected yes" means the repo was cloned shallowly and an audit exists in `repository-audits/`. Everything marked "no" was judged from the API description and, where noted, a README read, not from a clone. Machine: RTX 5060 Ti 16 GB VRAM, Ryzen 5 7600X, 32 GB RAM (currently tight), no reference databases downloaded.

## Catalog table

| Name | URL | Field | Purpose in plain words | License | Last push | Local feasibility | Classification | Inspected |
|---|---|---|---|---|---|---|---|---|
| Biopython | https://github.com/biopython/biopython | Cross-cutting | Python toolbox to read, write and handle sequences, structures, trees, NCBI data | Biopython License (BSD-like) | 2026-12-17 | Runs fine on CPU; tests passed | Foundational infrastructure | yes |
| Scanpy | https://github.com/scverse/scanpy | Transcriptomics (single-cell) | Analyse which genes are active in single cells: cluster, plot, find markers | BSD-3-Clause | 2026-12-17 | CPU; demo dataset ran; big atlases need RAM | Direct integration candidate | yes |
| AnnData | https://github.com/scverse/anndata | Transcriptomics | The standard data container for cells-by-genes tables with annotations | BSD-3-Clause | 2026-12-17 | CPU; installed as a Scanpy dependency | Foundational infrastructure | no (pulled in by Scanpy) |
| scvi-tools | https://github.com/scverse/scvi-tools | Transcriptomics | Deep-learning (probabilistic) models for single-cell data: batch correction, imputation | BSD-3-Clause | 2026-12-15 | GPU helpful; fits 16 GB for typical datasets | Research reference | no |
| nf-core/tools | https://github.com/nf-core/tools | Pipeline infrastructure | Command-line helper to create, lint and share standardised Nextflow pipelines | MIT | 2026-12-16 | CLI works; linting needs Nextflow (absent) | Foundational infrastructure | yes |
| nf-core/taxprofiler | https://github.com/nf-core/taxprofiler | Metagenomics | One pipeline that runs many "who is in this sample" profilers and merges results | MIT | 2026-12-17 | Tiny test OK in theory; real DBs too large | Direct integration candidate | yes |
| nf-core/mag | https://github.com/nf-core/mag | Metagenomics | Assemble reads into contigs, group into per-organism genomes (MAGs), score and name them | MIT | 2026-12-10 | Needs far more RAM and 200+ GB DBs for real data | Research reference | yes |
| Kraken 2 | https://github.com/DerrickWood/kraken2 | Metagenomics | Fast read-by-read species assignment using k-mer lookup in a reference table | MIT | 2026-11-06 | CPU; tiny DB tests passed; standard DB needs 30+ GB RAM | Direct integration candidate | yes |
| MetaPhlAn | https://github.com/biobakery/MetaPhlAn | Metagenomics | Species and strain abundance from marker genes | MIT-style | 2026-11-26 | CPU; installs; DB download not done | Direct integration candidate | yes |
| MMseqs2 | https://github.com/soedinglab/MMseqs2 | Sequence analysis, evolution | Ultra-fast protein or DNA search and clustering into families | MIT | 2026-12-16 | Built and ran bundled example on CPU; GPU mode untested | Direct integration candidate | yes |
| DIAMOND | https://github.com/bbuchfink/diamond | Metagenomics, sequence search | BLAST-compatible protein search, much faster; common for annotating metagenomes | GPL-3.0 | 2026-12-16 | CPU; DB size and RAM depend on reference (NR is very large) | Direct integration candidate | no |
| HMMER | https://github.com/EddyRivasLab/hmmer | Protein families, evolution | Searches sequences against statistical models of protein families (profile HMMs, as in Pfam) | BSD-3-Clause (GitHub shows "other"; I read the `LICENSE` text and found the BSD three-clause block) | 2026-12-16 | CPU; Pfam DB is modest (a few GB) | Foundational infrastructure | no |
| Foldseek | https://github.com/steineggerlab/foldseek | Protein structure | Searches a 3D protein structure against huge structure collections in seconds | GPL-3.0 | 2026-12-07 | CPU/GPU; AlphaFold DB subsets are 10s to 100s of GB | Research reference | no |
| ColabFold | https://github.com/sokrypton/ColabFold | Protein structure | Easy AlphaFold2 structure prediction using fast MMseqs2 alignments | MIT (weights under their own terms) | 2026-12-09 | Local run possible on 16 GB for short proteins; needs large local DBs or the public MSA server | Research reference | no |
| OpenFold | https://github.com/aqlaboratory/openfold | Protein structure | Open, trainable PyTorch re-implementation of AlphaFold 2 | Apache-2.0 code; weights separate | 2025-12-16 | Heavy DBs (hundreds of GB), old CUDA pin; not run | Research reference | yes |
| Boltz | https://github.com/jwohlwend/boltz | Molecular interactions, structure | Predicts 3D structures of proteins plus partners (DNA, RNA, small molecules) and binding strength | MIT (code and weights stated MIT in README) | 2026-05-29 | Plausible on 16 GB VRAM for small complexes; weights download needed (not done) | Research reference | no |
| ESM (Biohub/EvolutionaryScale) | https://github.com/evolutionaryscale/esm | Protein language models | Protein "language models" that embed sequences and predict structure (ESMC, ESMFold2) | README: MIT; older ESM3 releases had different non-commercial terms (from memory; verify per model) | 2026-12-04 | Small models fit 16 GB; large ones need cloud | Research reference | no |
| IQ-TREE 2 | https://github.com/iqtree/iqtree2 | Evolution | Builds evolutionary trees by maximum likelihood and picks the best model | GPL-2.0 | 2026-07-22 | CPU; small alignments trivial | Direct integration candidate | no |
| COBRApy | https://github.com/opencobra/cobrapy | Systems biology | Simulates cell metabolism (flux balance analysis, knockouts) | LGPL-2.0+ or GPL-2.0+ | 2026-11-12 | CPU; light; demo and tests passed | Direct integration candidate | yes |
| DeepVariant | https://github.com/google/deepvariant | Genomics | Finds DNA differences from aligned reads using a neural network | BSD-3-Clause | 2026-12-02 | Whole genomes too heavy; small genomes via Docker | Research reference | yes |
| MGnify pipeline (v5) | https://github.com/EBI-Metagenomics/pipeline-v5 | Metagenomics | EBI's pipeline behind the MGnify public metagenome database | Apache-2.0 | 2026-04-21 | Not evaluated; the MGnify website and API are the practical entry | Research reference | no |

## Local compute feasibility

Machine: 12 threads, 16 GB VRAM (Blackwell generation RTX 5060 Ti), 32 GB RAM but swap about 95 percent full, so plan on only a few GB being safely usable per job. Nextflow is not installed (Java is), Docker is available. All installs in this audit ran in a 3 GB memory cage.

**Runs on CPU, small footprint (confirmed in this audit):** Biopython (tests and demo passed), Scanpy (700-cell demo, UMAP, 42 s incl. compile), COBRApy (E. coli core model growth rate 0.8739; 73 tests passed), MMseqs2 built from source and run on its bundled 20,000-sequence example (about 5 s search, 25 s clustering), Kraken 2 (75 end-to-end checks passed on a 420 KB test database), MetaPhlAn (installs and prints help; database not fetched), nf-core/tools (CLI only).

**CPU, but need a reference database before real science:** Kraken 2 (database must fit in RAM: about 29 GB for the 2018 standard build per its manual, larger today; capped variants smaller), MetaPhlAn (marker database and Bowtie2 index, size not stated in the repo), DIAMOND and MMseqs2 (protein reference: Swiss-Prot is small, UniRef90 tens of GB, NR very large), HMMER (Pfam, a few GB), nf-core/taxprofiler (databases per tool).

**GPU-assisted (fits 16 GB VRAM for modest inputs):** MMseqs2 GPU search (Turing or newer; Blackwell support of the precompiled binary unverified), scvi-tools, Boltz, ESM small models, ColabFold local prediction of short proteins, DeepVariant's inference step (only `call_variants` uses a GPU).

**Needs more than 16 GB VRAM, much more RAM, or cloud:** nf-core/mag on realistic soil or gut samples (assembly commonly wants 64 GB+ RAM), OpenFold training (multi-GPU), the largest ESM models, DeepVariant on whole human genomes at 30x (many cores, hours), Foldseek searches against full AlphaFold DB (a large download, not heavy on compute).

**Reference database sizes on disk (from repo docs unless marked):** Kraken 2 standard about 29 GB hash table (manual, Jan 2018) and about 100 GB disk to build; nf-core/mag CAT_nr about 200 GB, GTDB-Tk about 110 GB (both from `docs/usage.md`); OpenFold/AlphaFold sequence and structure databases hundreds of GB to over 2 TB (script `scripts/download_alphafold_dbs.sh`; size from my knowledge, not stated in the repo); MetaPhlAn marker database tens of GB (my estimate, unverified). The `hdd catalog` drives (`/mnt/hdd1..4`) are the right place for any of these; none was written in this audit.

**Hardware caveat to test before committing:** several GPU stacks pin CUDA 12.4 / PyTorch 2.5 (OpenFold) or TensorFlow (DeepVariant), which may not support the RTX 5060 Ti out of the box. This was not tested.

## Glossary seeds

1. **DNA / RNA / protein**: DNA is the long inheritable code (letters A, C, G, T); RNA is a working copy of part of it; proteins are the molecular machines built from that code, as chains of amino acids.
2. **Genome**: the complete DNA of an organism.
3. **Gene**: a stretch of DNA that codes for a protein or a functional RNA.
4. **Sequencing**: reading the letters of DNA or RNA with a machine.
5. **Read**: one short piece of sequence output by the machine, typically 100 to 300 letters for Illumina machines, thousands to millions of letters for long-read machines.
6. **FASTA**: plain-text file format holding named sequences.
7. **FASTQ**: like FASTA but each letter also has a quality score (how sure the machine was).
8. **Reference genome**: an agreed example genome used as a map for comparing new reads.
9. **Alignment (mapping)**: finding where a read best lines up against a reference or against another sequence.
10. **BAM / CRAM / SAM**: file formats that store reads and where they aligned.
11. **VCF**: file format listing where a sample differs from the reference.
12. **Variant calling**: deciding, from aligned reads, which differences are real and which are sequencing errors.
13. **SNP / indel**: a single-letter change / a small insertion or deletion.
14. **Assembly**: stitching overlapping reads together into longer sequences.
15. **Contig**: a continuous stretch of sequence produced by assembly.
16. **Metagenomics**: sequencing the mixed DNA of a whole community (gut, soil, ocean water) instead of one isolated organism.
17. **Taxonomic profiling**: working out which organisms are present, and in what proportions, in a mixed sample.
18. **Taxonomy / taxon**: the classification tree of life (domain, phylum, class, order, family, genus, species); a taxon is one named group.
19. **k-mer**: a short word of k letters cut from a sequence; many tools match reads by k-mers.
20. **Marker gene**: a gene unique enough to a group of organisms to identify it (MetaPhlAn relies on these).
21. **Binning**: grouping contigs that probably come from the same organism.
22. **MAG (metagenome-assembled genome)**: a draft genome rebuilt from a mixed sample by assembly and binning, without growing the organism in a lab.
23. **Completeness and contamination**: how much of an expected genome a MAG contains, and how much foreign sequence it includes.
24. **Homology / homolog**: similarity because of shared ancestry; a homolog is a relative of a gene or protein.
25. **E-value / bit score**: measures of how surprising an alignment is by chance; lower e-value and higher bit score mean stronger evidence.
26. **MSA (multiple sequence alignment)**: lining up many related sequences so matching positions sit in the same column; reveals which positions evolution keeps fixed.
27. **Profile HMM (hidden Markov model)**: a statistical summary of a protein family built from an MSA, used to detect distant relatives (Pfam, HMMER).
28. **Protein fold**: the 3D shape a protein chain takes.
29. **pLDDT**: a 0 to 100 confidence score AlphaFold-like models give per residue (higher is more trustworthy).
30. **Phylogenetic tree**: a branching diagram of evolutionary relationships.
31. **Maximum likelihood (tree building)**: choosing the tree and model of evolution that make the observed sequences most probable.
32. **Single-cell RNA-seq**: measuring gene activity in each individual cell rather than a tissue average.
33. **Count matrix / AnnData**: the cells-by-genes table (and its annotations) that single-cell tools analyse.
34. **UMAP / PCA**: ways to squash thousands of gene measurements into 2 or a few dimensions for plotting and clustering.
35. **Flux balance analysis (FBA)**: a method that computes how fast every chemical reaction in a cell can run when the cell grows as fast as possible within known limits.
36. **SGB (species-level genome bin)**: a group of genomes more than 95 percent similar, MetaPhlAn's unit of species.
37. **Pipeline (Nextflow)**: a scripted chain of analysis steps; Nextflow is a workflow language that runs each step in containers so results can be repeated.
38. **Container (Docker, Singularity)**: a packaged copy of a program with its dependencies so it runs the same everywhere.
39. **Accession**: the unique ID of a record in a public database (for example an NCBI or ENA run accession).
40. **Language model (protein)**: a neural network trained on millions of protein sequences that learns patterns of evolution, usable to embed or predict structure.
