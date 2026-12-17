# Claude Conjectures: study notes

Prepared 17 Dec 2026 for Discovery Lab. Sources: the catalog site, Anthropic's announcement page, the technical paper PDF (text extracted locally with pdftotext and read directly), and press coverage.

Evidence labels used below: **[V-paper]** read directly in the paper text; **[V-fetch]** returned by the web fetch tool, which summarises pages with a small model, so wording is secondhand; **[press]** reported by outside coverage; **[inferred]** my reading, not stated by a source.

## 1. What was verified

### The site
- Home page (conjectures.claude.com): one sentence. "An open catalog of candidate discoveries in biology", made by Anthropic's molecular biology team and teams of Claude agents searching public scientific data. Single link to /genome-gazing. [V-fetch]
- /genome-gazing: an index of one-line, hedged claims ("may ..."), linked as /genome-gazing/N with N up to about 324. No definition, status, or method text on the index. [V-fetch]
- Individual entry pages (checked /genome-gazing/1 and /32). [V-fetch]
  - Page 1 (stalked ciliates assembling codons from arrays of 1- and 2-nt exons): conjecture sentence, "significance if true", summary, four evidence subsections each with Data / Inputs / Method / Outputs / Limitations, proposed follow-up studies, 14 references, accessions (PRJNA, SRR), a figshare gene-model deposit, controls (a Paramecium control). Explicit caveats, including that some analyses were exploratory and not pre-specified. No status label and no confidence level.
  - Page 32 (E. coli Ebg may cleave galactosyl-hydroxylysine): the only page I saw with a status-like label, "Tested by Anthropic, December 2026", plus lab assay numbers, a limitations list (single unreplicated run, no time-zero sample, products identified by migration only) and a note that a patent application was filed.
- /methods/mgdb and /methods/via-align: the fetch returned only titles and taglines. mgdb: "a protein and DNA database for scientists and their agents". VIA-align: "a fast structure aligner that finds shared domains in distant proteins". [V-fetch]
- Announcement page (anthropic.com/conjectures) [V-fetch]: defines a conjecture, describes generation and filtering, lists grants, links the paper, mgdb, VIA-align, grant terms (/grant-terms) and a podcast. Not independently re-read in a browser.
- I did not find any other methodology, FAQ or licence page on the catalog site. The site-level licence for catalog content is not stated anywhere I could read.

### The paper
"Scaling agentic discovery reveals anomalous biological phenomena" (Yoon, Kallenbach, Peng, Molina et al., Anthropic). Served via anthropic.com/document/... which redirects to a PDF on assets.claude.com. I extracted the text and read the methods. [V-paper]
- Campaigns: staged public datasets (raw DNA "genome gazing", the FLSHclust4 protein-cluster database, structure search via an agent-built aligner VIA-align) were explored by agent teams of 1 to 100 on two internal models ("Model 4", "Model 7"). Some campaigns were fully autonomous, others took human expert feedback.
- Funnel (paper numbers): about 2.3 million distinct leads; about 331,000 flagged as promising and further reviewed and extended by other agents; about 60,000 posted to a forum for human review; scientists engaged with about 2,000; about 690 highly ranked leads reviewed by 17 scientists; 270 curated conjectures. Press says "tens of thousands" and "several hundred", consistent with this in rough terms.
- Selection: agents checked leads against literature and data; claims were narrowed to match evidence strength; leads were ranked by impact, odds of being true, novelty and quality using scores from Claude and from scientists; the top was manually curated.
- Rubric: five-point significance scale (1 minor detail to 5 broad impact across biology); 4 and 5 count as "top-rated". Each lead rated two or three times by Model 7, blind to the producing model. Leads are rewritten in neutral words and duplicates merged; two blinded graders check all leads rated 4 or higher and a sample of the rest. Grader bias was probed by regrading with other Claude models.
- Agent roles: coordinator, plus self-created tool builders, peer reviewers, red teams and auditors. Agents were told to find anything novel or unusual, rule out artifacts, and check literature. They worked offline with standard bioinformatics tools, structure predictions and 4.9 million PubMed Central articles. A "novelty class" label is assigned by reviewing agents.
- Rederivation test: for the 270 conjectures, tests were built with organism names, accessions and annotations removed (Pfam hits kept); seven models, 20 attempts each, up to 15 h and 1 million output tokens per attempt; a no-data control; look-alike tests from well-characterised systems as a specificity check; a recall test to see whether models already knew the lead. Scoring was by a Claude model against a 5 to 10 claim rubric.
- Lab validation: four conjectures have preliminary experimental support from Anthropic's own lab (a programmable RNA-guided nuclease family called FRIDGE, the Ebg enzyme activity, a coral DNA-cutting enzyme, self-splicing inteins in animals). These are labelled "preliminary" in coverage. The paper says three of the four came from older, weaker models.
- Released: conjectures with data packages (accession lists) on the catalog; VIA-align under Apache 2.0 at github.com/anthropics/via-align ("being released"); a public mgdb as a Claude connector. [V-paper]

### Grants and press [V-fetch / press]
Up to $100M in grants, $120,000 initial cash plus $100,000 Claude credits, labs own results and publication, null results to be shared within six months, institutional approval and a Claude Team or Enterprise plan needed. Press (Fortune, others) quotes only favourable outside scientists; one outlet notes standard techniques and open novelty questions.

## 2. What a "conjecture" is there
Per the announcement page [V-fetch]: a claim supported by strong evidence but not yet confirmed by experiment; more developed than a hypothesis; refined by human scientists. Each entry has: a specific claim, supporting evidence, why it matters, suggested follow-up. The promotion rule stated is that a lead becomes a conjecture when at least one scientist judges it well supported and worth testing. The paper adds that claims were narrowed to match evidence strength.

Domain: biology only (genomics, protein structure, metagenomics, some transcriptomics and proteomics). There is no math or theory-of-computation content on the site. The calc_theory domain in Discovery Lab has no counterpart there.

## 3. Methodology (how candidates are generated and checked)

Generation: large agent teams with free-form instructions, self-organised roles, shared messages/leads/code, genome gazing (reading up to 64,000 raw letters with no specialist software), custom analyses, structure prediction, structural similarity search. Internal database mgdb supplies protein plus surrounding DNA context.

Checking, in the order the page and paper describe it:
1. Peer-review agents critique each lead.
2. Agents assess novelty against the open literature.
3. Agents try to reproduce the analysis.
4. A separate agent group grades importance if true.
5. Lead goes to a forum watched by Anthropic scientists, who ask for clarifications, suggest analyses, challenge reasoning.
6. At least one scientist judges it well supported: promoted to conjecture.
7. A few go to the Anthropic wet lab (four so far).
Human review is the gate for conjecture status. There are no formal proofs (biology). Computational checks are agent-run reanalysis, controls and literature checks, not an independent pipeline.

## 4. Statuses and the hypothesis / evidence / proof distinction
- No formal status taxonomy is published on the pages I could read. [V-fetch] The only visible states are: lead (internal, rated 1 to 5), forum lead, conjecture (catalog), and a "Tested by Anthropic, <month>" label on lab-supported entries. The page says all entries are unconfirmed unless stated.
- Separation of claim vs evidence vs validation is by page structure (claim, evidence subsections with Limitations, follow-ups) and by wording ("may", "hint", "do not establish"), not by a machine-readable field. [inferred from /1 and /32]
- Nothing in the biology work corresponds to "proof". The strongest category is preliminary lab support, explicitly not confirmation.

## 5. Mapping to the nine stages

| Stage | In Claude Conjectures | Discovery Lab mapping |
|---|---|---|
| 1 Literature / dataset exploration | Campaigns over staged datasets; agents search 4.9M PMC articles offline | scout run with `query_or_params` naming dataset and accession slice; evidence source_type `dataset` or `literature` |
| 2 Unexplored relationships | Open-ended "find anything novel"; novelty class labels | scout output; prior_art adversarial check |
| 3 Hypothesis generation | Leads, rewritten neutrally and de-duplicated | `candidate` record, `status=candidate` |
| 4 Evidence collection | Per-lead data packages, accessions, figures | `supporting_evidence[]` |
| 5 Alternative explanations | Red-team and reviewer agents; artifact ruling-out; limitations section | `adversarial_log[]` with `artifact_check`, `counterexample_hunt` |
| 6 Statistical / computational testing | Controls (e.g. Paramecium control), exploratory vs pre-specified marked, TGA depletion stats | `blind_control` entries plus evidence summaries with exact thresholds |
| 7 Independent verification | Reproduction by separate agents; forum review by scientists; blinded graders; rederivation test | `reproduced` status; needs an independent dataset or runner in our gate |
| 8 Experimental validation | Four Anthropic wet-lab tests, labelled preliminary; external grants for the rest | `verified` for biology requires independent dataset reproduction plus a proposed experiment; wet lab is out of scope, record as `limitations` and next test |
| 9 Documentation / publication | Catalog pages, paper, data packages, grants | export of ledger to static pages |

Hypothesis vs computational evidence vs confirmed discovery (their usage): lead or hypothesis = internal agent claim; conjecture = computational evidence judged adequate by a scientist; confirmed = none claimed, four preliminary lab supports. Our four statuses map: candidate ~ lead/forum lead, reproduced ~ conjecture-with-agent-reproduction, verified = stricter than anything they claim, falsified = they do not publish rejects (they say "some will be false").

## 6. What is published and under what terms
- Published: catalog entries with evidence and accessions, a technical paper, mgdb connector (public version), VIA-align (Apache 2.0 per paper). [V-paper / V-fetch]
- Not stated: licence of catalog text and figures; whether raw agent transcripts, prompts, agent code, rating data, the 2.3M lead list or the 60,000 forum posts are released; licence of mgdb; which models "Model 4" and "Model 7" are (the paper uses opaque names); error and false-positive rates; per-stage rejection counts below the headline funnel; the reviewers' scoring sheets; compute and cost.
- Press reports the lack of a stated licence for the catalog and the tool; my fetch agrees (nothing stated).

## 7. Open-source reproduction plan

Principle: copy the process shape (generate, critique, reproduce, grade, human gate, narrow claim to evidence), not the scale. Everything below uses parts that exist or are easy to build, and no API keys or accounts.

1. Ledger first (already planned): append-only JSONL or one-file-per-record store, canonical-JSON hash id, status and ref_id filters. Reuse Cairn's one-file-per-event, never-edit, git-committed pattern (see local-foundations.md).
2. Biology slice: public INSDC/SRA accessions, UniProt, PDB or AlphaFold DB structures, with open tools: HMMER, BLAST+, Foldseek (open structural search; their VIA-align is an Apache 2.0 alternative to evaluate), Pfam, Swiss-Prot. Dataset slices must be tiny and cached on /mnt/hdd (run `hdd catalog` first); no heavy local jobs.
3. Scout role: reads a slice and emits candidate records with explicit thresholds. Critic role: a different model or session, no access to the scout's reasoning, runs prior-art search, artifact check, blind control (shuffled labels or a negative-control organism, like their Paramecium control) and writes `adversarial_log` entries. Failed and inconclusive runs are appended, never dropped.
4. Blinded regrading: copy their trick of rewriting the claim neutrally and rating it with a second grader blind to the producer.
5. Rederivation test as a novelty/artifact probe: strip names and annotations, ask a model to rediscover the claim with open tools, compare to the record.
6. Promotion: `reproduced` when an independent run on a different dataset gives the same direction under the pre-stated threshold; `verified` only with independent dataset reproduction plus limitations and a named next experiment (matches the promotion rule already drafted in proposals/promotion-rule.md).
7. Math domain: Lean kernel check plus axiom audit gives a harder gate than anything in the biology catalog (see local-foundations.md).
8. Honesty rails borrowed from their pages: per-evidence Limitations text; mark analyses exploratory vs pre-specified; hedged claim language; claims narrowed to evidence.

## 8. Unknowns and risks
- Whether the catalog has an official machine-readable status or API: not observed.
- The "Tested by Anthropic" label was seen on one page only; other labels may exist.
- Fetch-tool summaries of the site are secondhand; a human should open /32 and /1 to confirm field names before we copy them.
- Anthropic's filtering is dominated by internal models and human scientists we cannot replicate; our false-positive rate will differ and must be measured by our own blind controls.
- Prior-art and novelty claims are the weakest link everywhere (the page itself says some may already be known).
- Public-data derived entries may carry source database licences; check per accession before redistributing.
- Dual-use caution: biology of nucleases, phage modifications and similar. Discovery Lab should publish claims and analysis only, not protocols, and follow whatever policy the operator sets.
