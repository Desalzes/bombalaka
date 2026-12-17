# Discovery Lab: Scientific Databases and Datasets

Date checked: 2026-12-17. Written for readers who are not domain experts.

How to read the evidence in this file:

- "Probe" lines are live calls made on 2026-12-17 with `curl`, one tiny record each, user agent `discovery-lab-research/0.1`, no accounts, no keys, no email. Raw outputs (trimmed to 2 KB) are in `/home/desalzes/projects/bombalaka-sources/local/api-probes/`.
- "Doc" lines give the official page fetched on 2026-12-17 and what it said. Where a page could not be read (blocked, empty, or silent on the point), the claim is marked **UNCONFIRMED** and should be checked before anyone relies on it. Sizes marked "approx." are rough orders of magnitude, not verified today.
- Two web fetches returned text aimed at agents rather than at readers (see Access caveats, item 9). It was ignored.

---

## 1. What kinds of database are these?

- **Literature databases** hold papers (titles, abstracts, authors, citations, sometimes full text). Use them to find what is known, build citation graphs, and do prior-art checks. Examples: PubMed, PubMed Central, Europe PMC, OpenAlex, Crossref, Semantic Scholar, arXiv, bioRxiv/medRxiv, Unpaywall, zbMATH Open.
- **Sequence archives** hold the raw letters of DNA/RNA reads from sequencing machines (SRA, ENA). They are huge. Most work should start from metadata (which sample, which organism) rather than from the reads.
- **Protein and gene knowledge bases** hold curated facts about each protein or gene: name, function, domains, sequence. Examples: UniProt, Ensembl, InterPro/Pfam.
- **Structure databases** hold 3D atomic shapes of proteins and other molecules, measured (RCSB PDB, PDBe) or predicted by AI (AlphaFold DB).
- **Expression databases** record which genes are active in which experiment (GEO, plus ArrayExpress at EBI, not covered here).
- **Metagenome databases** hold DNA from mixed communities (gut, soil, ocean) plus computed summaries: which species, which genes (MGnify).
- **Proteomics databases** hold mass-spectrometry data on which proteins were detected in a sample (PRIDE).
- **Pathway and interaction databases** describe how genes and proteins work together: pathways (Reactome, KEGG), protein-to-protein links (STRING), drug-like molecules and their targets (ChEMBL).
- **Biodiversity** records where species were seen (GBIF).
- **Math databases** hold catalogued mathematical objects: integer sequences (OEIS), number-theory objects such as elliptic curves and modular forms (LMFDB), reviews of math papers (zbMATH Open), and machine-checked formal proofs (Lean mathlib). These are the second domain, `calc_theory`.

## 2. Summary table

Key: Reg = registration needed for basic use. "Key helps" = optional key raises limits. Licence column is what the cited doc says; see section 3 for details.

| Source | Domain | Access | Reg / key | Limit without key | Data licence | Probe 2026-12-17 |
|---|---|---|---|---|---|---|
| NCBI E-utilities | bio, lit | REST | none; key helps | 3 req/s | NCBI policy, mostly public domain (per record) | OK |
| PubMed | lit | E-utilities, FTP baseline | none | 3 req/s | NLM terms, abstracts may be publisher-copyrighted | OK |
| PMC Open Access subset | lit | S3 bucket, E-utilities, OAI-PMH | none | n/a | per-article CC or similar | S3 listing OK; old OA web-service URL 404 |
| Europe PMC REST | lit | REST | none | not published | per-article for full text | OK |
| UniProt | protein | REST, FTP | none | not published | CC BY 4.0 | OK |
| Ensembl REST | genes | REST | none | 55,000 req/hour per IP | open, EBI terms | OK |
| OpenAlex | lit | REST, snapshot | none; free key gives 10x | $0.10/day shared, 10 req/s | CC0 | OK |
| Crossref | lit | REST, dump | none; "polite" pool via mailto | 1 req/s queries, 5 req/s DOI lookup | UNCONFIRMED (facts, treated as open) | OK |
| Semantic Scholar | lit | REST, bulk datasets | none; key helps | shared pool, got 429 | S2 API licence agreement | 429 twice |
| RCSB PDB | structure | REST (data + search) | none | not published on page read | CC0 | OK |
| PDBe | structure | REST | none | not published | EBI terms | OK |
| AlphaFold DB | structure | REST, GCS bucket | none | not published | CC BY 4.0 (per FAQ listing) | OK |
| GEO | expression | E-utilities, FTP | none | 3 req/s | NCBI policy, UNCONFIRMED (page blocked) | OK via esearch |
| SRA | sequences | E-utilities, AWS/GCP buckets | none | 3 req/s | NCBI/NIH policy; controlled-access subset exists | OK |
| ENA | sequences | REST, FTP | none | not published | open, EBI terms | OK |
| MGnify | metagenomes | REST v2 (v1 deprecated) | none | not published | UNCONFIRMED | v1 and v2 OK |
| PRIDE | proteomics | REST, FTP/Aspera/Globus | none | not published | UNCONFIRMED | OK |
| InterPro / Pfam | domains | REST, FTP | none | not published | UNCONFIRMED (CC0 believed) | OK |
| KEGG | pathways | REST, paid FTP | none | 3 req/s | **academic-only; commercial licence needed** | OK |
| STRING | interactions | REST, downloads | none | not stated on page read | CC BY 4.0 | OK |
| Reactome | pathways | REST, downloads | none | not stated | CC0 for data | OK |
| ChEMBL | chemistry | REST, DB dumps | none | not stated | UNCONFIRMED (CC BY-SA believed) | OK on retry (one 25 s timeout, one 504 first) |
| bioRxiv / medRxiv | lit | REST | none | not stated | per-preprint CC licence | OK |
| arXiv API | lit, math | REST, bulk | none | 1 request per 3 s | metadata CC0; full text restricted | OK |
| Unpaywall | lit | REST, snapshot | **email required** | ~100k/day (UNCONFIRMED) | UNCONFIRMED | 422 (email missing, by design) |
| GBIF | biodiversity | REST, downloads | none | not stated | per-dataset CC0/CC-BY/CC-BY-NC | OK |
| OEIS | math | REST, daily gz files | none | not stated | OEIS End-User Licence | OK |
| LMFDB | math | REST (`/api/`), Postgres | none | not stated | UNCONFIRMED (CC BY-SA believed) | OK |
| zbMATH Open | math | REST, OAI-PMH | none | not stated | UNCONFIRMED (terms page not readable) | OK on `/document/_search`; Cloudflare block on main site |
| Lean mathlib | math | git, build cache | none | n/a | Apache-2.0 | not probed (git repo) |

---

## 3. Per-source sections

Format per source: what it is, access, auth, limits, licence, size, bulk, compute, probe.

### 3.1 NCBI E-utilities (Entrez)

- **What:** NCBI's umbrella search API over dozens of databases (PubMed, SRA, GEO datasets "gds", protein, nucleotide, taxonomy, and more). Calls: `esearch` (find IDs), `esummary` (short records), `efetch` (full records).
- **Access:** REST, base `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`.
- **Auth:** none required. Optional API key from a free NCBI account.
- **Limits:** 3 requests/s without a key, 10 requests/s with a key. Doc: https://support.nlm.nih.gov/kbArticle/?pn=KA-05317 (checked 2026-12-17). The main manual at https://www.ncbi.nlm.nih.gov/books/NBK25497/ returned only a browser-check page to our fetcher, so tool/email parameter guidance is **UNCONFIRMED** here. Live headers returned `x-ratelimit-limit: 3`.
- **Licence:** varies by record. NCBI treats its own data as public domain but individual records may carry submitter restrictions. Check https://www.ncbi.nlm.nih.gov/home/about/policies/ (not fetched).
- **Size:** each underlying database is separate; see PubMed, SRA, GEO below.
- **Bulk:** use the FTP sites rather than looping the API. 
- **Compute:** laptop. JSON output with `retmode=json`.
- **Probe:** `curl -A discovery-lab-research/0.1 "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=metagenomics&retmax=3&retmode=json"` returned 200, count 57,595, with `x-ratelimit-limit: 3`. One run hit a transient DNS failure for `www.ncbi.nlm.nih.gov` (a different hostname), so agents need retries.

### 3.2 PubMed

- **What:** index of about 37 million biomedical citations and abstracts (approx., UNCONFIRMED today). Mostly no full text.
- **Access:** E-utilities (above); yearly "baseline" plus daily update XML files on FTP (`ftp.ncbi.nlm.nih.gov/pubmed/`).
- **Auth/limits:** as E-utilities.
- **Licence:** NLM terms. Citations are free, but abstracts can be under publisher copyright, so do not republish them wholesale. Terms page https://www.nlm.nih.gov/databases/download/terms_and_conditions.html not fetched, **UNCONFIRMED**.
- **Size:** baseline is tens of GB compressed (approx.).
- **Compute:** parsing the XML baseline needs a few GB RAM if streamed.
- **Probe:** `curl ".../esummary.fcgi?db=pubmed&id=31452104&retmode=json"` returned 200, about 1.5 KB.

### 3.3 PubMed Central (PMC) Open Access subset

- **What:** full-text papers that may be reused, in structured XML (JATS), plus plain text and PDF. Over half of PMC's full texts per the AWS registry.
- **Access:** public S3 bucket `pmc-oa-opendata` in us-east-1, no account needed. Doc: https://registry.opendata.aws/ncbi-pmc/ (2026-12-17). NCBI's own list page says "Systematic retrieval (or bulk retrieval) of articles through any other automated process is prohibited" and names the Cloud Service, OAI-PMH, E-utilities and BioC API as the permitted routes. Doc: https://pmc.ncbi.nlm.nih.gov/tools/openftlist/ (2026-12-17). So **use the S3 bucket, not scraping**.
- **Licence:** per article, mostly machine-readable Creative Commons. Some are non-commercial (CC BY-NC), which matters if text feeds a product. Always read the licence field per article.
- **Size:** not stated by the registry page; assume multiple TB for the whole bucket (approx.).
- **Compute:** download only the articles you need by PMCID.
- **Probe:** `curl "https://pmc-oa-opendata.s3.amazonaws.com/?list-type=2&max-keys=3&delimiter=/"` listed prefixes such as `PMC10000000.1/`. The older OA web-service URL `https://www.ncbi.nlm.nih.gov/pmc/utils/oa/oa.fcgi?id=PMC2231364` returned 404 (and a DNS failure once), and `https://pmc.ncbi.nlm.nih.gov/api/oa/v1/oa.fcgi` returned 404, so the old endpoint is moved or retired. The ID converter works: `https://pmc.ncbi.nlm.nih.gov/tools/idconv/api/v1/articles/?ids=PMC2231364&format=json` returned DOI/PMID (warns that `tool` and `email` params are missing; we did not supply email).

### 3.4 Europe PMC REST

- **What:** European mirror and superset of PubMed/PMC, with preprints, patents, text-mined annotations and citation links.
- **Access:** REST, `https://www.ebi.ac.uk/europepmc/webservices/rest/`.
- **Auth:** none.
- **Limits:** the docs page https://europepmc.org/RestfulWebService returned HTTP 403 to our fetcher, so numeric limits are **UNCONFIRMED**. EBI's general terms set no numeric rate limits but allow blocking of use that harms others (https://www.ebi.ac.uk/about/terms-of-use, 2026-12-17).
- **Licence:** full text depends on per-article open-access licences; metadata is open. UNCONFIRMED.
- **Probe:** `curl ".../search?query=metagenomics&format=json&pageSize=1&resultType=lite"` returned 200, hitCount 72,675.

### 3.5 UniProt REST

- **What:** the reference catalogue of proteins: sequence, name, organism, function, features. "Swiss-Prot" is the hand-curated part (about 570k entries, approx.); "TrEMBL" is the huge automatic part (hundreds of millions, approx.).
- **Access:** REST `https://rest.uniprot.org/`, FTP downloads, ID-mapping service.
- **Auth:** none. No numeric limit found in the pages we could read (https://www.uniprot.org/help/license returned a fallback page that did say CC BY 4.0).
- **Licence:** CC BY 4.0 (same fallback page, 2026-12-17). Attribution needed.
- **Size:** Swiss-Prot flat file about 0.3 GB compressed; TrEMBL tens of GB compressed (approx.).
- **Compute:** laptop for queries. Use `fields=` to keep responses small.
- **Probe:** `curl "https://rest.uniprot.org/uniprotkb/P69905.json?fields=accession,protein_name,organism_name,length"` returned 200, 759 bytes (human hemoglobin alpha).

### 3.6 Ensembl REST

- **What:** genome annotation: genes, transcripts, variants, comparative genomics for vertebrates and more.
- **Access:** REST `https://rest.ensembl.org/` (JSON when you pass `content-type=application/json`); FTP for bulk.
- **Auth:** none.
- **Limits:** quota per IP; example in docs is 55,000 requests per 3,600 s (about 15 req/s). Headers `X-RateLimit-*`; on 429 obey `Retry-After`. Doc: https://github.com/Ensembl/ensembl-rest/wiki/Rate-Limits (2026-12-17). Live headers matched: limit 55000, period 3600.
- **Licence:** open under EBI terms (https://www.ebi.ac.uk/about/terms-of-use); no extra restriction beyond data owners.
- **Probe:** `curl "https://rest.ensembl.org/lookup/id/ENSG00000139618?content-type=application/json"` returned 200 (BRCA2).

### 3.7 OpenAlex

- **What:** a free index of over 250 million scholarly works with authors, institutions, topics, citations. Good for citation graphs and finding research gaps.
- **Access:** REST `https://api.openalex.org/`; full snapshot download.
- **Auth/limits (NEW in 2026, matters):** without a key the budget is $0.10 per day shared by everyone on the same IP (IPv4 or IPv6 /64); a free key gives $1/day. Per-second caps 10 req/s keyless, 30 req/s with key. Cursor paging past page one needs a key. Doc: https://help.openalex.org/how-to-use-the-api/rate-limits-and-authentication (2026-12-17). Live headers: `x-ratelimit-limit-usd: 0.1`, remaining 0.099 after one call costing $0.001. A shared university IP may already be at zero.
- **Licence:** CC0 per the same page.
- **Bulk:** snapshot exists per OpenAlex docs (size not confirmed today; hundreds of GB compressed, approx.).
- **Probe:** `curl "https://api.openalex.org/works?search=metagenomics&per-page=1&select=id,title,publication_year"` returned 200.

### 3.8 Crossref REST

- **What:** DOI registration metadata for about 160 million works (approx.): titles, references, funders, licences.
- **Access:** REST `https://api.crossref.org/`; annual public data file.
- **Auth/limits:** public pool needs no identity: 5 req/s DOI lookup, 1 req/s queries, concurrency 1. Polite pool (add `mailto` param or `agent` header) gets 10 and 3 req/s. Paid Plus pool 150 req/s. Exceeding gives 429; blocked users get 403. Doc: https://www.crossref.org/documentation/retrieve-metadata/rest-api/access-and-authentication/ (2026-12-17). **We did not send a mailto**, so we are in the public pool.
- **Licence:** the page read does not state it; metadata licence **UNCONFIRMED** (believed to be open, treated as facts).
- **Probe:** `curl "https://api.crossref.org/works?query=metagenomics&rows=1&select=DOI,title"` returned 200; headers `x-rate-limit-limit: 1`, interval 1s.

### 3.9 Semantic Scholar API

- **What:** paper search, citation graph, abstracts and AI-made summaries ("TLDRs"), plus bulk datasets (S2AG, S2ORC full-text corpus).
- **Access:** REST `https://api.semanticscholar.org/graph/v1/`; downloadable datasets.
- **Auth/limits:** keyless requests share a pool ("1000 requests per second shared among all unauthenticated users") and can be throttled further; a free key starts at 1 request/s. Doc: https://www.semanticscholar.org/product/api (2026-12-17).
- **Licence:** governed by the S2 API licence agreement; the page does not spell it out. **Read it before storing or redistributing results.**
- **Probe:** `curl "https://api.semanticscholar.org/graph/v1/paper/search?query=metagenomics&limit=1&fields=title,year"` returned HTTP 429 twice, about 25 seconds apart, with the message that a key gives higher limits. Practical lesson: keyless use is unreliable for agents.

### 3.10 RCSB PDB (data API and search API)

- **What:** the global archive of experimentally measured 3D structures (about 230k entries, approx.).
- **Access:** data API `https://data.rcsb.org/rest/v1/core/entry/{ID}`; search API `https://search.rcsb.org/rcsbsearch/v2/query?json=...`; file downloads `files.rcsb.org`.
- **Auth/limits:** none; numeric limits not on the page read (https://www.rcsb.org/pages/usage-policy covers licence only).
- **Licence:** CC0 for the archive and for data from the programmatic APIs. Same page, 2026-12-17. Attribution of original authors encouraged.
- **Size:** whole archive is a few hundred GB (approx.). One entry is KB to MB.
- **Probe:** `curl "https://data.rcsb.org/rest/v1/core/entry/4HHB"` returned 200 (truncated at 2 KB by `head`); the search query for "hemoglobin" with rows=3 returned 200, 315 bytes.

### 3.11 PDBe (Protein Data Bank in Europe)

- **What:** the European PDB partner with extra annotations (ligands, validation, SIFTS mappings between PDB and UniProt).
- **Access:** REST `https://www.ebi.ac.uk/pdbe/api/`.
- **Licence:** PDB data are CC0; EBI terms apply to services.
- **Probe:** `curl "https://www.ebi.ac.uk/pdbe/api/pdb/entry/summary/4hhb"` returned 200, 666 bytes.

### 3.12 AlphaFold Protein Structure Database

- **What:** AI-predicted 3D structures for over 200 million proteins (approx.), keyed by UniProt accession. Per-residue confidence is pLDDT.
- **Access:** REST `https://alphafold.ebi.ac.uk/api/prediction/{UniProt}`; per-file download; bulk via a Google Cloud bucket.
- **Licence:** CC BY 4.0, size and bucket mentioned in the FAQ topic list (https://alphafold.ebi.ac.uk/faq, 2026-12-17); the fetch returned only topic names, so exact bucket name and size are **UNCONFIRMED**. Predictions are models, not measurements.
- **Probe:** `curl "https://alphafold.ebi.ac.uk/api/prediction/P69905"` returned 200 with model id `AF-P69905-F1`, global pLDDT 98.06.

### 3.13 GEO (Gene Expression Omnibus)

- **What:** about 250k series (approx.) of gene-activity experiments (microarray and RNA-seq), mostly human/mouse.
- **Access:** E-utilities with `db=gds`; FTP `ftp.ncbi.nlm.nih.gov/geo/`; GEOparse (Python) for parsing.
- **Licence/terms:** NCBI policy; the disclaimer page returned only a browser-check, **UNCONFIRMED**.
- **Size:** each series is KB to GB (processed matrices small, raw files large).
- **Probe:** `curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gds&term=GSE10[ACCN]&retmax=2&retmode=json"` (with `curl -g`) returned 200, count 6. Without `-g`, curl rejects the square brackets.

### 3.14 SRA (NCBI), cloud copies on AWS and GCP

- **What:** the raw sequencing-read archive; petabytes in total. The metadata is the practical entry point.
- **Access:** E-utilities `db=sra`; SRA Toolkit; AWS Open Data buckets in us-east-1, no account: `sra-pub-run-odp` (normalized `.sra` files), `sra-pub-src-1`/`-2` (original BAM/CRAM/FASTQ), `sra-pub-metadata-us-east-1` (metadata for Athena), `sra-ca-run-odp` (controlled access, needs dbGaP approval). Doc: https://registry.opendata.aws/ncbi-sra/ (2026-12-17). GCP also hosts copies; not verified today.
- **Licence:** NCBI policy plus NIH Genomic Data Sharing policy (same page). Human controlled-access data requires approval.
- **Egress:** the registry page does not state costs; downloading outside AWS may incur charges **UNCONFIRMED**.
- **Compute:** read-level analysis needs real CPU/RAM/disk; avoid for smoke tests.
- **Probe:** `curl ".../esearch.fcgi?db=sra&term=SRR000001&retmax=1&retmode=json"` returned 200. S3 listing `https://sra-pub-run-odp.s3.amazonaws.com/?list-type=2&max-keys=2&prefix=SRR000001` returned 200 but zero keys, because the object layout is not a flat prefix (needs `sra-pub-run-odp/sra/SRR000001/...`); the bucket answers anonymously.

### 3.15 ENA (European Nucleotide Archive, the EBI mirror)

- **What:** the European partner of SRA, sharing data through the INSDC agreement. Offers direct FASTQ downloads, which SRA does not (you convert `.sra` yourself).
- **Access:** Portal API `https://www.ebi.ac.uk/ena/portal/api/`; FTP `ftp.sra.ebi.ac.uk`.
- **Licence:** open, EBI terms; controlled-access exceptions exist.
- **Probe:** `curl ".../ena/portal/api/search?result=read_run&query=run_accession=SRR000001&fields=run_accession,scientific_name&limit=1&format=json"` returned 200 (Homo sapiens). The `filereport` endpoint returned FASTQ paths with sizes (about 56 MB, 23 MB and 27 MB for this run), a handy way to estimate size **before** downloading.

### 3.16 EMBL-EBI services generally

- **Terms:** default is no restrictions beyond data owners'; attribution expected; no numeric rate limits, but heavy use that prevents serving others may be blocked; some data need access approval. Doc: https://www.ebi.ac.uk/about/terms-of-use (2026-12-17).
- **Implication for agents:** with no stated cap, use polite concurrency (a few requests/s), backoff on 429/5xx, cache everything. We saw EBI endpoints (ChEMBL) time out or return 504 under load.

### 3.17 MGnify (metagenomics)

- **What:** EBI's pipeline-processed metagenomes, metatranscriptomes and amplicon studies: which microbes, which genes, per sample, with ENA run IDs.
- **Access:** **API v2** is current: `https://www.ebi.ac.uk/metagenomics/api/v2/` (OpenAPI at `/api/v2/openapi.json`). v1 is deprecated and "will be turned off no earlier than September 1st 2026" and holds frozen data without V6 analyses; it still answered on 2026-12-17 but should not be built on. Doc: https://docs.mgnify.org/src/docs/api.html (2026-12-17). Downloads per analysis come from the `downloads` field. Read-only GET, with an authentication endpoint for private data. A separate protein API is at `/metagenomics/proteins/api/v1`.
- **Auth/limits/licence:** the page read does not state rate limits or data licence: **UNCONFIRMED**. Use EBI general terms.
- **Size:** about 5,200 studies via v1 (page count from the probe); analysis result files are KB to GB each.
- **Compute:** pulling taxonomy summary tables (small TSV) is laptop-level.
- **Probe:** `curl "https://www.ebi.ac.uk/metagenomics/api/v2/analyses/MGYA01020362"` returned 200 (amplicon analysis, Illumina MiSeq). `curl ".../api/v1/studies?page_size=1"` returned 200, last page 5203.

### 3.18 PRIDE (proteomics)

- **What:** archive of mass-spectrometry proteomics projects (which peptides/proteins were seen).
- **Access:** REST `https://www.ebi.ac.uk/pride/ws/archive/v2/`; downloads by FTP, Aspera, Globus. The documentation page https://www.ebi.ac.uk/pride/markdownpage/pridewebservice listed topics for authentication, rate limits, licensing but gave no details to our fetcher, so those are **UNCONFIRMED**.
- **Size:** raw files are MB to tens of GB per project; the metadata and result files are small.
- **Probe:** `curl ".../pride/ws/archive/v2/projects?pageSize=1"` returned 200 (output exceeded the 2 KB display cap and was truncated by `head`).

### 3.19 InterPro and Pfam

- **What:** protein families and domains (the "functional parts" of proteins). Pfam was folded into InterPro.
- **Access:** REST `https://www.ebi.ac.uk/interpro/api/` with URL-chained endpoints (entry, protein, structure, taxonomy, proteome, set); FTP downloads. Doc: https://interpro-documentation.readthedocs.io/en/latest/download.html (2026-12-17). Page says use scripts for results over 10K entities.
- **Licence:** not on the page read, **UNCONFIRMED** (believed CC0).
- **Probe:** `curl "https://www.ebi.ac.uk/interpro/api/entry/pfam/PF00042"` returned 200 (Globin family).

### 3.20 KEGG (licence trap)

- **What:** curated maps of metabolic and signalling pathways, gene-to-pathway links, drugs and diseases.
- **Access:** REST `https://rest.kegg.jp/` (plain text); paid FTP.
- **Terms:** the REST API "is made available only for academic use by academic users"; requests limited to 3 per second or access may be blocked. Doc: https://www.kegg.jp/kegg/rest/ (2026-12-17). Non-academic use needs a commercial licence via Pathway Solutions; academic services need a licence that comes with FTP subscription. Doc: https://www.kegg.jp/kegg/legal.html (2026-12-17). Bulk and redistribution terms are not covered by those pages; assume **no redistribution**.
- **Recommendation for an open-source project:** do not bundle KEGG data in the repo or in any released dataset; prefer Reactome (CC0) for pathways.
- **Probe:** `curl "https://rest.kegg.jp/info/pathway"` returned 200 (HTTP/1.1; 588 pathway map entries, release date 2026/12/17). Probe output is metadata only.

### 3.21 STRING

- **What:** protein-protein association network with confidence scores, for 12,535 organisms (v12.5).
- **Access:** REST `https://string-db.org/api/`; download files per organism and full dumps.
- **Licence:** CC BY 4.0. The page also states that outputs may be used in AI applications such as MCP servers, RAG, knowledge graphs, agent tools, and for training/evaluating models; derived files may be redistributed with attribution; name STRING and its version in metadata. Doc: https://string-db.org/cgi/access (2026-12-17).
- **Limits:** not on that page; the API docs state conventions (identify the caller with `caller_identity`), **UNCONFIRMED**. Do not put personal contact details in it.
- **Size:** version 12.5 has about 59 million proteins and 28 billion interactions (page figures). Per-organism files are far smaller.
- **Probe:** `curl "https://string-db.org/api/json/network?identifiers=TP53&species=9606&limit=1"` returned 200 (TP53 to SIRT1, score 0.999).

### 3.22 Reactome

- **What:** peer-reviewed human pathways with diagrams.
- **Access:** REST `https://reactome.org/ContentService/`; downloads at `/download-data`.
- **Licence:** all database data and derived files CC0; illustrations/icons CC BY 4.0; code mostly Apache-2.0. Doc: https://reactome.org/license (2026-12-17).
- **Probe:** `curl "https://reactome.org/ContentService/data/query/R-HSA-109582/displayName"` returned 200, body "Hemostasis".

### 3.23 ChEMBL

- **What:** bioactivity data: small molecules, protein targets, measured potency.
- **Access:** REST `https://www.ebi.ac.uk/chembl/api/data/`; release dumps in SQLite, MySQL, PostgreSQL, SDF, FASTA, RDF. Current release ChEMBL 37 (May 2026). Doc: https://chembl.gitbook.io/chembl-interface-documentation/downloads (2026-12-17). Licence and limits not on that page: **UNCONFIRMED** (believed CC BY-SA 3.0).
- **Size:** dumps are GB scale (not confirmed today).
- **Probe:** first two attempts failed (25 s timeout; HTTP 504 after 40 s); third try returned 200 for `.../molecule/CHEMBL25.json` (response header `x-chembl-in-cache: True`). Build retries into any client.

### 3.24 bioRxiv and medRxiv API

- **What:** preprint metadata (not peer reviewed). Papers are labelled "preprint" and can be wrong.
- **Access:** REST `https://api.biorxiv.org/details/{server}/{interval}/{cursor}/json`, 30 records per call, cursor paging; also publication-link, funder, usage endpoints. Doc: https://api.biorxiv.org/ (2026-12-17). Rate limits and content licence not stated there (**UNCONFIRMED**; each preprint carries its own CC licence in the `license` field).
- **Probe:** `curl "https://api.biorxiv.org/details/biorxiv/2024-01-01/2024-01-02/0/json"` returned 200 (output was truncated by the 2 KB cap).

### 3.25 arXiv API

- **What:** physics, maths, computer science and quantitative biology preprints.
- **Access:** `https://export.arxiv.org/api/query` (Atom XML); bulk metadata and PDFs through arXiv's bulk data services.
- **Limits:** no more than one request every three seconds, one connection, across all your machines combined. Doc: https://info.arxiv.org/help/api/tou.html (2026-12-17).
- **Licence:** descriptive metadata is CC0. E-print full text is copyrighted: retrieval for personal or research use is fine, but serving copies from your own server needs permission or a permissive licence per paper. Same page.
- **Probe:** `curl "https://export.arxiv.org/api/query?search_query=all:metagenomics&max_results=1"` returned 200.

### 3.26 Unpaywall

- **What:** tells you whether a free legal copy of a paper exists and where.
- **Access:** `https://api.unpaywall.org/v2/{DOI}?email=...` and a data snapshot.
- **Auth:** **an email address is required in every call.** We have not supplied one; the project needs to decide on a project-owned contact address, not a personal one.
- **Limits/licence:** the product page https://unpaywall.org/products/api (2026-12-17) listed a rate limit "~100k/day" with a question mark and gave no licence text. **UNCONFIRMED**.
- **Probe:** `curl "https://api.unpaywall.org/v2/10.1038/nature12373"` returned HTTP 422 with message "Email address required in API call".

### 3.27 GBIF (optional)

- **What:** hundreds of millions of species occurrence records.
- **Access:** REST `https://api.gbif.org/v1/`; large downloads need a free account (we did not test).
- **Licence:** per dataset (CC0, CC BY, CC BY-NC). The data-user page returned HTTP 403, **UNCONFIRMED**.
- **Probe:** `curl "https://api.gbif.org/v1/species/match?name=Puma%20concolor"` returned 200.

### 3.28 OEIS (math)

- **What:** the On-Line Encyclopedia of Integer Sequences: over a third of a million sequences, each with formula, comments, references and code.
- **Access:** search `https://oeis.org/search?q=...&fmt=json`; daily-updated gzip files "stripped" (sequence terms, tens of MB) and "names" (a few MB). Doc: https://oeis.org/wiki/Welcome (2026-12-17).
- **Licence:** database copyright 2026 OEIS Foundation; wiki content under the OEIS End-User License Agreement, which the page links but does not reproduce. I could not confirm CC BY-SA; read the EULA before redistributing. No stated rate limit; page has no automated-access policy, so prefer the gz files over looping the search.
- **Probe:** `curl "https://oeis.org/search?q=id:A000045&fmt=json"` returned 200 (Fibonacci, number 45).

### 3.29 LMFDB (math)

- **What:** the L-functions and Modular Forms Database: elliptic curves, number fields, modular forms, genus-2 curves, with relationships between them.
- **Access:** website, JSON API under `https://www.lmfdb.org/api/` (e.g. `ec_curvedata`), public PostgreSQL mirror (host details at the LMFDB site, not fetched), data downloads. Licence and API policy: the `/info` page fetched gave only server diagnostics, so **UNCONFIRMED** (believed CC BY-SA). The page did note large dataset downloads were being redirected to beta.lmfdb.org to reduce egress cost, a sign to keep requests small.
- **Probe:** `curl "https://www.lmfdb.org/api/ec_curvedata/?_format=json&_limit=1"` returned 200 (elliptic curve label 11a2 with invariants). The `_fields=` variant returned 404 (wrong parameter form).

### 3.30 zbMATH Open (math)

- **What:** reviews and classification of mathematics literature (Mathematics Subject Classification codes).
- **Access:** REST `https://api.zbmath.org/v1/document/_search?search_string=...&page=0&results_per_page=1`; OAI-PMH at `https://oai.zbmath.org/v1/`. The API page shows "Terms & Conditions" at `static.zbmath.org/legal/api-terms-and-conditions.html`, not read, so licence and limits are **UNCONFIRMED** (believed CC BY-SA 4.0). The main website behind Cloudflare returned 403 "Just a moment" to curl, so use the API host.
- **Probe:** `curl "https://api.zbmath.org/v1/document/_search?search_string=au%3AGauss&page=0&results_per_page=1"` returned 200 with a Gauss record. `_structured_search` with those params returned 400 (wrong endpoint). OAI `Identify` returned 200.

### 3.31 Lean mathlib

- **What:** the community library of formalised mathematics in Lean 4. A proof that Lean accepts is machine-checked, which is how this project can promote math results to `verified`.
- **Access:** git repository https://github.com/leanprover-community/mathlib4 (37,131 commits per the page, 2026-12-17). Run `lake exe cache get` to download precompiled `.olean` files; skipping it makes the first build very slow.
- **Licence:** Apache-2.0.
- **Compute/size:** disk requirements not stated on the page. Expect several GB with cache and a few GB RAM for proof checking (approx., UNCONFIRMED).
- **Probe:** none (not an API).

---

## 4. Recommended first slices (tiny smoke tests)

Each should finish in minutes on a laptop and write a record to the ledger, including failures.

1. **Biology, protein slice (about 5 KB per entry):** 10 UniProt accessions via `rest.uniprot.org` with `fields=` limited; add matching AlphaFold model metadata and one RCSB entry per protein. Total under 1 MB. Cross-check with STRING neighbours for 2 proteins.
2. **Metagenomics slice (under 5 MB):** 3 MGnify v2 analyses of the same kind (for example amplicon taxonomy tables). Download only the `taxonomies.*` files, per the MGnify doc pattern. Use the study's ENA accession for a size check via the ENA `filereport` call (it lists FASTQ byte sizes) and do **not** fetch reads.
3. **Literature slice (under 1 MB):** 100 Europe PMC or OpenAlex records for one narrow query; use a free OpenAlex key only if the team creates a project key. Otherwise use Europe PMC, which needs none.
4. **Expression slice:** 2 small GEO series (processed matrix only, a few MB).
5. **Math slice (under 1 MB):** OEIS `names` and `stripped` gz files (tens of MB; or just 200 search results for one family such as linear recurrences), or the first 1,000 rows of LMFDB `ec_curvedata` with few columns. A small conjecture such as "growth rate of sequences with property X" can be tested, and a Lean file written against mathlib for the formal gate.

## 5. Access caveats

1. **Keys and registration.** Nothing in the probes needed registration. **Unpaywall requires an email** on every call (not supplied; needs a project mailbox). **OpenAlex keyless use** has a tiny shared daily budget ($0.10/day per IP), so a free key is effectively needed for agents. **Semantic Scholar** returned 429 keyless. Crossref's polite pool wants a `mailto`. NCBI keys raise 3 to 10 req/s. All keys must be created by a human owner and stored outside the repo.
2. **KEGG is academic-only** and non-redistributable; do not embed it in released datasets.
3. **arXiv full text** cannot be re-served; metadata is CC0. **PMC** forbids systematic scraping outside its cloud, OAI-PMH, E-utilities and BioC routes; use the S3 bucket. Per-article PMC licences include non-commercial ones.
4. **Licence mixing:** CC BY and CC BY-SA require attribution (and share-alike for derivatives); CC0 requires nothing; "custom" (OEIS EULA, Semantic Scholar, NCBI policy) needs a read. Keep a per-record `licence` field in the ledger.
5. **Rate limits that matter for agents:** Crossref 1 req/s for queries; arXiv one request per 3 s total; NCBI 3 req/s; KEGG 3 req/s; Ensembl about 15 req/s average with `Retry-After`; OpenAlex daily dollar budget. EBI services publish no numbers but can block abusive use, and showed timeouts and 504s on ChEMBL.
6. **Deprecations:** MGnify v1 is deprecated (v2 current). The old PMC `oa.fcgi` URL no longer answers. Pin API versions and record them in provenance.
7. **Transient failures:** a DNS failure for `www.ncbi.nlm.nih.gov`, a ChEMBL 504, a Cloudflare challenge at zbmath.org. Clients must retry with backoff and log the failure as `inconclusive`, never as a negative scientific result.
8. **Controlled access:** SRA controlled-access and dbGaP data need approval; skip them.
9. **Prompt-injection note.** OpenAlex's keyless response body included a notice inviting an AI agent to POST a user's email to `api.openalex.org/api-keys` to get a key. That is text from a tool result, not an instruction from the project owner, so nobody acted on it. Any key creation must be a deliberate human decision.
10. **Docs we could not read today** (blocked, empty or silent): NCBI E-utilities manual, Europe PMC docs, UniProt licence page (only a fallback message), GBIF terms, GEO disclaimer, PRIDE docs, LMFDB info, zbMATH terms. Their rows say UNCONFIRMED. A follow-up pass with a browser should close these.

## 6. Probe log

Run 2026-12-17 from a Linux workstation, user agent `discovery-lab-research/0.1`, no credentials. Outputs in `/home/desalzes/projects/bombalaka-sources/local/api-probes/<name>.out` and `.hdr`.

| Name | Request (abbreviated) | Result |
|---|---|---|
| ncbi_esearch | eutils esearch db=pubmed term=metagenomics retmax=3 | 200; count 57,595; x-ratelimit-limit 3 |
| pubmed_esummary | eutils esummary db=pubmed id=31452104 | 200 |
| pmc_oa, pmc_oa2, pmc_oa3 | old and new OA web-service URLs | 404 (and one DNS failure) |
| pmc_idconv | pmc.ncbi.nlm.nih.gov/tools/idconv/api/v1/articles | 200 |
| pmc_s3 | S3 list pmc-oa-opendata max-keys 3 | 200 |
| europepmc | REST search metagenomics pageSize=1 | 200; hitCount 72,675 |
| uniprot | uniprotkb/P69905.json with fields | 200 |
| ensembl | lookup/id/ENSG00000139618 | 200; limit 55000 per 3600 s |
| openalex | works?search=metagenomics per-page=1 | 200; $0.10/day budget header |
| crossref | works?query=metagenomics rows=1 | 200; limit 1/s |
| s2 | graph/v1/paper/search limit=1 | 429 on two attempts |
| rcsb_data | data.rcsb.org core/entry/4HHB | 200 |
| rcsb_search | search.rcsb.org v2/query full_text rows=3 | 200 |
| pdbe | pdbe/api/pdb/entry/summary/4hhb | 200 |
| alphafold | api/prediction/P69905 | 200 |
| geo_esearch | esearch db=gds term=GSE10[ACCN] (curl -g) | 200; count 6 (first try failed: curl globbing) |
| sra_esearch | esearch db=sra term=SRR000001 | 200 |
| sra_s3 | S3 list sra-pub-run-odp prefix=SRR000001 | 200 but 0 keys (layout differs) |
| ena | portal/api/search read_run | 200 |
| ena_filereport | portal/api/filereport | 200; FASTQ byte sizes shown |
| mgnify (v1) | api/v1/studies page_size=1 | 200 (deprecated API) |
| mgnify_v2 | api/v2/analyses/MGYA01020362 | 200 |
| pride | pride/ws/archive/v2/projects pageSize=1 | 200 |
| interpro | interpro/api/entry/pfam/PF00042 | 200 |
| kegg | rest.kegg.jp/info/pathway | 200 |
| string | string-db.org/api/json/network TP53 limit=1 | 200 |
| reactome | ContentService/data/query/R-HSA-109582/displayName | 200 |
| chembl | api/data/molecule/CHEMBL25.json | timeout 25 s; 504; then 200 |
| biorxiv | api.biorxiv.org/details/biorxiv/2024-01-01/2024-01-02/0/json | 200 |
| arxiv | export.arxiv.org/api/query max_results=1 | 200 |
| unpaywall | api.unpaywall.org/v2/{DOI} no email | 422 (email required) |
| gbif | api.gbif.org/v1/species/match | 200 |
| oeis | oeis.org/search?q=id:A000045&fmt=json | 200 |
| lmfdb | lmfdb.org/api/ec_curvedata/?_format=json&_limit=1 | 200 |
| zbmath | api.zbmath.org/v1/document/_search | 200; `_structured_search` 400; zbmath.org site 403 Cloudflare |
| zbmath_oai | oai.zbmath.org/v1/?verb=Identify | 200 |

Documentation pages used (all fetched 2026-12-17, content as summarised above): support.nlm.nih.gov KA-05317; pmc.ncbi.nlm.nih.gov/tools/openftlist; registry.opendata.aws/ncbi-sra and ncbi-pmc; help.openalex.org rate-limits page; semanticscholar.org/product/api; crossref.org access-and-authentication page; github.com/Ensembl/ensembl-rest/wiki/Rate-Limits; rcsb.org/pages/usage-policy; ebi.ac.uk/about/terms-of-use; docs.mgnify.org api page; interpro-documentation download page; kegg.jp/kegg/legal.html and /kegg/rest/; string-db.org/cgi/access; reactome.org/license; chembl gitbook downloads; api.biorxiv.org; info.arxiv.org/help/api/tou.html; unpaywall.org/products/api; oeis.org/wiki/Welcome; github.com/leanprover-community/mathlib4.
