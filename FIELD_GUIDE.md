# Field guide

Written for readers who are not biologists or computational scientists. It explains the fields
Discovery Lab is entering, the jargon you will hit in the audits, and which words carry a claim.
Nothing here is a finding; it is background.

Companion: `notes/catalog-bio.md` has a longer glossary of tool-level terms, and
[DATASETS.md](DATASETS.md) explains the databases.

---

## 1. Words that carry a claim

These five get misused constantly, including by AI systems. Discovery Lab's rules depend on them.

- **Hypothesis**: a guess with a reason behind it. Costs nothing, proves nothing.
- **Conjecture**: in mathematics, a precise statement believed true but not proved. On Anthropic's
  Claude Conjectures site it means something different: a biological claim with evidence a
  scientist judged good enough to be worth testing in a lab. Two fields, one word, different bars.
- **Evidence**: an observation consistent with the claim. Always partial. A pattern in a database
  is evidence, not a result.
- **Proof**: only exists in mathematics and formal logic. A machine can check one. Nothing in
  biology is ever proved.
- **Replication / reproduction**: *reproduction* is getting the same answer from the same data and
  code. *Replication* is getting the same answer from new data. Reproduction is much weaker, and
  the two are swapped so often that this repository states which it means every time.

A sixth: **significance**. In statistics, "statistically significant" means a pattern is unlikely
to be chance under a stated model. It does not mean large, important or real. "p < 0.05" means
roughly "a result this extreme would turn up by luck 1 time in 20", which is not rare when a
machine tests millions of patterns. Hence **multiple testing correction**: if you test a million
things, thousands will look significant by chance alone, so thresholds must be tightened.

---

## 2. Molecular biology, the minimum

**DNA** is a long chain of four chemical letters: A, C, G, T. It is the cell's stored instructions.
**RNA** is a working copy of a stretch of DNA, using U in place of T. **Protein** is the machine
the cell builds from that copy, and it does nearly all the actual work: digesting food, copying
DNA, sensing light.

The flow, called the **central dogma**: DNA is *transcribed* into RNA, which is *translated* into
protein.

Translation reads RNA three letters at a time. Each triplet is a **codon**, and each codon names
one **amino acid**, the beads proteins are strung from. There are 20 standard amino acids and 64
codons, so the code is redundant. Three codons normally mean "stop" instead.

A **gene** is a stretch of DNA that specifies one product. A **genome** is an organism's full DNA.
A **mutation** is a change in the letters. Most do nothing; some break a protein; a few help.

Why proteins dominate the audits: a protein's **sequence** (its chain of amino acids) folds into a
3D **structure**, and the structure determines **function** (what the protein does). Similar
sequence usually means similar structure, which usually means similar function. That chain of
inference is how most computational biology makes guesses, and each "usually" is where the guesses
go wrong.

---

## 3. The sub-fields, in one line each

- **Genomics**: reading and comparing whole genomes.
- **Transcriptomics**: measuring which genes are being copied into RNA right now, so which the cell
  is actually using. **Single-cell RNA sequencing** does this one cell at a time, giving tables of
  tens of thousands of cells by thousands of genes (this is what `scanpy` handles).
- **Metagenomics**: sequencing DNA from an entire community, a spoonful of soil or a gut sample,
  without isolating or growing anything. Most microbes cannot be grown in a lab at all, so this is
  often the only way to see them. **This is Discovery Lab's first biology domain.**
- **Microbiology**: the study of microbes themselves (bacteria, archaea, fungi, viruses).
- **Proteomics**: measuring the proteins present in a sample, usually by mass spectrometry.
- **Structural biology**: determining the 3D shapes of proteins, by experiment (X-ray
  crystallography, cryo-EM) or by prediction (AlphaFold and its open relatives).
- **Evolutionary biology / phylogenetics**: reconstructing how organisms and their genes are
  related, drawn as a branching tree.
- **Systems biology**: modelling networks rather than single parts, for example a whole metabolism
  as a set of reactions (`cobrapy` does this).
- **Molecular interaction analysis**: which proteins touch, regulate or modify which.

---

## 4. How metagenomics actually works

1. **Sampling and sequencing.** DNA is extracted from a sample and fed to a sequencing machine.
   The machine does not read whole genomes. It reads millions of short fragments called **reads**,
   typically 100 to 300 letters each, from random positions, from all organisms at once, mixed
   together. A metagenome is a shredded library of thousands of books, shuffled.
2. **File formats.** Reads arrive as **FASTQ**, which stores each read plus a per-letter
   confidence score. **FASTA** is the same without the scores. These are the formats `biopython`
   exists to parse.
3. **Quality control.** Trim bad ends, drop junk, remove contamination (human DNA in a gut sample).
4. Then one of two routes:
   - **Taxonomic profiling**: "who is in here, and in what proportions?" Each read is matched
     against a reference database of known organisms. `Kraken2` does this by exact matching of
     short letter-strings (**k-mers**) and is fast but needs its database in RAM. `MetaPhlAn` uses
     marker genes unique to each species instead, and is slower but lighter. They disagree in
     known ways, which is useful: running both and treating disagreement as a warning is a free
     built-in control.
   - **Assembly**: stitch overlapping reads into longer stretches called **contigs**, then group
     contigs that seem to come from one organism into a **MAG** (metagenome-assembled genome, a
     draft genome reconstructed from a mixture, never complete and often chimeric). `nf-core/mag`
     does this.
5. **Annotation.** Guess what the genes found do, usually by **homology**: find a similar sequence
   whose function is known and borrow its label. `MMseqs2`, `DIAMOND` and `HMMER` perform this
   search. **This step is where most false discoveries are born**, because labels propagate:
   one wrong annotation in a database becomes thousands of wrong annotations downstream.

**The main trap.** A metagenome contains sequencing errors, chimeras (two fragments wrongly joined,
making a sequence no organism has), contamination from kits and neighbouring samples, and
uneven coverage of abundant versus rare organisms. Any surprising pattern must survive an
**artifact check** before it is interesting at all. That is why `artifact_check` is a required
field in the conjecture record.

---

## 5. Terms you will meet in the audits

**alignment**: lining up two sequences to show which parts correspond. **MSA** (multiple sequence
alignment): the same for many sequences at once; many methods need one as input. **homology**:
shared ancestry, inferred from similarity. **ortholog / paralog**: the same gene in two species
versus a duplicate within one species. **BLAST**: the classic sequence search tool; `DIAMOND` and
`MMseqs2` are modern faster ones. **HMM / profile**: a statistical summary of a family of related
sequences, better at spotting distant relatives than a single sequence (`HMMER`, `Pfam`).
**domain**: a self-contained functional part of a protein. **Pfam / InterPro**: catalogs of known
families and domains. **accession**: a stable public identifier for a record, such as a UniProt
protein (`P0A7B8`) or a sequencing run (`SRR390728`); it is how evidence gets cited.
**variant calling**: finding where a sample's DNA differs from a reference (`DeepVariant`).
**coverage / depth**: how many reads cover a position, so how much you can trust it.
**binning**: grouping contigs into MAGs. **k-mer**: a short fixed-length letter-string used for
fast matching. **E-value**: in a sequence search, how many hits this good you would expect by
chance; smaller is better, and it depends on database size. **UMAP**: a method for squashing
high-dimensional data to a 2D picture, pretty and easy to over-read. **FBA** (flux balance
analysis): predicting metabolic flow from a reaction network under constraints (`cobrapy`).
**PDB**: the Protein Data Bank, experimentally determined structures. **AlphaFold DB**: predicted
structures, confident in parts and not in others. **pLDDT**: AlphaFold's own per-residue
confidence; low values mean "do not trust this region".

---

## 6. Mathematics side, briefly

The second domain, `calc_theory`, is mathematics checkable by machine.

- A **proof assistant** is software in which a proof is written so precisely that a program can
  check every step. **Lean** is the one used here, and **mathlib** is its large shared library of
  already-proved mathematics.
- The **kernel** is the small trusted core that does the final checking. "Kernel-verified" means
  that core accepted it, which is the strongest guarantee available anywhere in this repository.
- **`sorry`** is Lean's placeholder for "trust me, unproved". A proof containing one proves
  nothing, which is why the local audit script bans it, along with custom **axioms**, extra
  assumptions a user can add to make anything provable.
- A **counterexample** is a single case where a claim fails, and one is enough to kill it outright.
  This is the cheapest useful work an agent can do in mathematics, and unlike biology the answer is
  not a matter of judgment.

---

## 7. Reproducibility and provenance jargon

- **Provenance**: the record of where a result came from, which code, which inputs, which version.
- **Receipt / attestation**: a machine-readable provenance record, usually with cryptographic
  hashes so tampering shows.
- **Hash (SHA-256)**: a short fingerprint of a file. Change one byte and the fingerprint changes,
  so hashes pin exactly which data a claim rests on.
- **Append-only**: a store where records are added and never edited or deleted, so history,
  including embarrassing history, survives.
- **Blind control / negative control**: a check designed to fail. Shuffle the labels, or run the
  pipeline on data where the answer is known to be nothing. If your method still reports a
  finding, your method is broken. Wingnut requires these, and so does this repository.
- **Pre-registration**: writing down what you will test, and the threshold for success, before
  looking. It prevents moving the goalposts after the fact.
- **Workflow manager**: software that runs a multi-step pipeline reproducibly (`Snakemake`,
  `Nextflow`). **Container** (Docker, Apptainer): a packaged environment so the same software
  versions run everywhere.
- **RO-Crate, PROV, BagIt**: standard formats for packaging a run's files and its provenance.
