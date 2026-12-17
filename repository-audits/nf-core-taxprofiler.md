# Audit: nf-core/taxprofiler

## Upstream URL
https://github.com/nf-core/taxprofiler

## Commit inspected and clone date
- Commit `96f7b7b0f89224e3c37ba342a8e824f6dbd36393`, branch `main`, commit date 2026-10-08.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/taxprofiler`.

## Primary purpose (plain words)
A ready-made Nextflow pipeline that takes raw sequencing reads from a mixed microbial sample (a gut, soil or water sample, say), cleans them, removes host DNA, and then asks several different "who is in here?" programs (taxonomic profilers) the same question, so their answers can be compared and merged into one table.

## Scientific domain
Metagenomics (taxonomic profiling), microbiology.

## Languages
Nextflow DSL2 (workflow language), with Groovy config and YAML/JSON; the real work is done by wrapped tools (C++, Python).

## License and restrictions
`LICENSE` is MIT (API confirms). Wrapped tools carry their own licenses (for example DIAMOND is GPL-3.0; Kraken2, MetaPhlAn MIT). Databases carry their own terms.

## Development activity
Pushed 2026-12-17, about 197 stars, 60 open issues. Active, template version 4.0.2, Nextflow >=25.10.4 required (`nextflowVersion = '!>=25.10.4'`). One "help wanted" issue: #288 implement `kaiju-mergeOutputs`.

## Architecture
`main.nf`, `workflows/` (the main flow), `subworkflows/local/` (shortread and longread preprocessing, host removal, `profiling`, `standardisation_profiles`, `visualization_krona`, `nonpareil`), `modules/nf-core/` (about 35 wrapped tools: adapterremoval, bbmap, bowtie2, bracken, centrifuge, diamond, falco, fastp, fastqc, ganon, kaiju, kmcp, kraken2, krakentools, krakenuniq, krona, malt, megan, metaphlan, minimap2, motus, multiqc, samtools, sylph, taxpasta...), `conf/`, `assets/`, `nextflow_schema.json` (parameter schema), `tests/` (nf-test files with expected-output snapshots).

## Dependencies
Nextflow >=25.10.4, Java, and Docker/Singularity/Conda. No Python package of its own. Each tool arrives as a container.

## Hardware requirements
The CI test profile caps resources at 15 GB memory (`conf/test.config`: `resourceLimits ... memory: '15.GB'`), so the tiny test fits this machine. Real runs depend on the profilers chosen: Kraken2 and similar need RAM roughly equal to the database size (tens of GB to over 100 GB for full databases); MetaPhlAn needs its own index. 32 GB RAM would force small databases (such as the Kraken2 "standard-8/16" capped builds) or memory-mapping. No GPU use.

## Dataset requirements
Samplesheet CSV (reads) plus a databases CSV (one row per tool and database). Databases are large and are not downloaded by this audit. The test profile pulls a tiny test dataset from `nf-core/test-datasets` over the network.

## Install complexity
Medium. Needs Nextflow and a container runtime. Nextflow is not installed on this machine, so the pipeline was NOT run. Docker is available.

## Tests and reproducibility
Not executed (no Nextflow). Inspected: `tests/` contains `default.nf.test` and variants (`test_malt`, `test_fastpnonpareilkrakenuniq`, `test_alternativepreprocessing`, `test_falcobbduk`...) each with `.snap` snapshot files, a strong reproducibility practice. `nf-core pipelines lint` also could not run (see nf-core-tools audit).

## Integration opportunities for Discovery Lab
- Best single entry point for a first metagenomics domain: it standardises outputs across profilers into one table (via `taxpasta`), which makes "do independent profilers agree?" a built-in blind-control check.
- Disagreement between profilers on the same sample is a natural source of candidate patterns, and a natural artefact test.
- Use the tiny test profile as the smoke-test slice.

## Limitations
Large databases; Nextflow overhead; profiles disagree for known technical reasons (database content, k-mer vs marker methods), so an "interesting" disagreement is usually an artefact.

## Recommendation
Use (run via Docker with a tiny database first), and study the module layout. Do not fork.

## Classification
Direct integration candidate
