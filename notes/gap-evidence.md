# Gap evidence (category D), 2026-12-17

Method: web searches on 2026-12-17 plus local inspection of 7 tools. Search result snippets were not all verified by opening the primary page; items marked (unverified) rest on a search snippet or my prior knowledge. arXiv identifiers beginning with 26xx come from search results and should be confirmed before citing in public documents.

Verdict key: SOLVED, PARTLY SOLVED, OPEN.

## Summary

| Gap | Verdict | Strongest evidence | Small original contribution |
|---|---|---|---|
| (a) Persistent hypothesis tracking across agent runs | PARTLY SOLVED | Agent memory systems exist (EvoScientist, AutoSci SciMem, ARIA Albert), none is an append-only, status-typed, adversarially logged claim ledger | Ledger schema + append-only store with status transitions and a query filter |
| (b) Cross-agent / cross-model verification | PARTLY SOLVED | VeriLoop (dual-model audit gates), AutoVerifier, DeepSciVerify | Independent-model critic protocol whose disagreements are stored as ledger entries |
| (c) Automated reproduction of published results | PARTLY SOLVED | CORE-Bench, PaperBench, REPRO-Bench, SciReplicate-Bench; CODECHECK and ReScience C are human processes | Reproduction outcomes written as ledger records, including failed ones |
| (d) Evidence and contradiction tracking across papers | PARTLY SOLVED | Nanopublication contradiction work, ORKG Comparisons, SciFact; scite closed | Contradiction edges between ledger records with provenance |
| (e) Standardized experiment receipts | PARTLY SOLVED (standards exist, no claim-level profile) | Workflow Run RO-Crate, CWLProv, W3C PROV, in-toto/SLSA + Sigstore | A conjecture-record profile (RO-Crate + in-toto predicate) with SHA-256 receipts |
| (f) Open research challenge platforms | SOLVED for benchmarks; PARTLY for AI-vs-open-problem | CAMI I and II, DREAM, Erdos problems site, Equational Theories Project, FrontierMath Open Problems, AI for Math Fund | Contribute verified/failed negative results and blind controls to existing platforms |
| (g) Community hypothesis testing | OPEN | No general venue where outsiders submit counter-checks against a machine-generated candidate | Public ledger with an adversary-submission path |

## (a) Persistent hypothesis tracking across agent runs: PARTLY SOLVED

- ARIA "Albert" benchmark (June 2026): a multi-agent loop that proposes, selects and tests hypotheses with a raw log and a compressed summary. https://aria.org.uk/insights/can-an-ai-scientist-really-discover-knowledge. Memory is deliberately restricted per run, so it is not a cross-run store.
- EvoScientist (arXiv 2603.08127) with ideation and experimentation memory modules; AutoSci (May 2026) with SciMem persistent research memory (as reported by search; unverified in detail). Memory is internal to a system, free-form, and not auditable by third parties.
- Agent-Native Research Artifacts (arXiv 2604.24658) and the Agentic Publication Protocol (arXiv 2606.27386, unverified): move toward executable, machine-readable research packages.
- Evidence of absence: the search for "hypothesis ledger" or "falsification log" found no dedicated project. Not a proof of absence.
- Local tool evidence: Snakemake stores per-output metadata, DVC stores dvc.lock, DataLad stores run records in Git; none has a claim/status concept.
- Small contribution: a status-typed (candidate, falsified, reproduced, verified), append-only record with failed and inconclusive runs preserved, as drafted in the Discovery Lab schema.

## (b) Cross-agent / cross-model verification: PARTLY SOLVED

- VeriLoop (arXiv 2611.38363): deterministic evidence gates and path-isolated cross-model auditing with a frozen SHA-256 benchmark. This is the closest published design to the Discovery Lab idea; read it before building. Search-reported, unverified.
- AutoVerifier (arXiv 2604.02617): intra-document and cross-source verification. DeepSciVerify (arXiv 2605.27710): found different LLMs have distinct calibration biases, which supports using multiple models.
- Spot (arXiv 2505.11855): LLM verifiers of research are weak; confidence falls when the same check is repeated, a caution for LLM-only gates.
- Formal verification is the stronger gate in math: Lean proofs are checked by a kernel, not a model. Example: Erdos problem 728 write-up of an autonomous AI Lean proof (arXiv 2601.07421).
- Small contribution: a protocol where the critic runs on a different model family and every disagreement is stored; promotion to verified only through a domain gate (Lean check, or independent dataset).

## (c) Automated reproduction of published results: PARTLY SOLVED

- CORE-Bench (arXiv 2409.11363): 270 tasks from 90 papers; initial best agent 21% on the hardest level. A 2026 follow-up (arXiv 2606.26158) reports saturation, with the top agent at 100% after relabeling and a v1.1 refresh. Shows the capability is moving fast; benchmarks measure agents, they do not accumulate reproduction outcomes about real papers.
- PaperBench (arXiv 2504.01848, ICML 2025): 20 ICML 2024 papers, 8,316 gradable subtasks; best agent about 21% (announcement), human experts 41%.
- REPRO-Bench (ACL Findings 2025, arXiv 2507.18901): 112 social science tasks; best agent 21.4% accuracy at assessing reproducibility. SciReplicate-Bench (COLM 2025): 100 NLP algorithm tasks.
- Human processes: ReScience C (https://rescience.github.io) publishes replications with open review; CODECHECK (https://codecheck.org.uk, register at https://github.com/codecheckers/register) issues a certificate after an independent re-run.
- Papers with Code: I recall it was shut down in 2025 and redirected to Hugging Face (unverified in this session).
- Small contribution: record each reproduction attempt, success or failure, as a ledger entry with a receipt, so negative reproductions are not lost.

## (d) Evidence and contradiction tracking across papers: PARTLY SOLVED

- Asif, Tiddi, Gray, "Using Nanopublications to Detect and Explain Contradictory Research Claims" (https://research.vu.nl/en/publications/using-nanopublications-to-detect-and-explain-contradictory-resear/): provenance helps explain why claims conflict. Research prototype.
- ORKG Comparisons (https://orkg.org): structured tables across papers; a 2025 CEUR paper (https://ceur-ws.org/Vol-4348/paper23.pdf) reports quality problems such as empty cells. No built-in contradiction detection found.
- SciFact (https://github.com/allenai/scifact, last push 2023): claim verification dataset, not a live system.
- Traxia (arXiv 2606.08256, single-author preprint, June 2026): proposes signed agent identities, staking and real-time contradiction detection; self-described as under development.
- scite.ai: closed, commercial, now under Research Solutions (from memory, unverified).
- Small contribution: typed contradicts / supports edges between ledger records, each carrying evidence references, exported as nanopublications.

## (e) Standardized experiment receipts: PARTLY SOLVED

- Workflow Run RO-Crate: Process Run, Workflow Run and Provenance Run profiles (PLOS ONE 2024, Leo et al.; https://www.researchobject.org/workflow-run-crate/profiles/). Implemented by several workflow systems.
- CWLProv: verified locally. cwltool produced a BagIt bag with sha1/sha256/sha512 manifests and PROV in 6 formats for a one-step tool.
- W3C PROV: verified locally with the prov library (PROV-JSON round trip equal).
- in-toto Statement/predicate + SLSA provenance + Sigstore (https://github.com/in-toto/attestation): signed attestations over a SHA-256 subject digest; used in software supply chain, and I found no predicate for scientific claims.
- Gap: standards cover "what ran, on which inputs"; they do not cover claim status, adversarial checks, or evidence strength.
- Small contribution: a conjecture-record profile (JSON schema + RO-Crate profile + in-toto predicate type), reusing the SHA-256 receipts convention from Wingnut.

## (f) Open research challenge platforms: SOLVED for benchmarking, PARTLY for open conjectures

- CAMI I (Nature Methods 2017, doi 10.1038/nmeth.4458; 215 submissions, 25 programs) and CAMI II (2022, doi 10.1038/s41592-022-01431-4; 5,002 results, 76 programs). Simulators at https://github.com/CAMI-challenge/CAMISIM give ground truth for blind controls.
- DREAM Challenges on Synapse (https://sagebionetworks.org/community/dreamchallenges): over 60 challenges. Kaggle is the commercial analog.
- Erdos problems site (erdosproblems.com, Thomas Bloom): about 1,179 problems, 483 solved at one paper's snapshot (search-reported); ~100 moved to solved since October 2025 with AI help (Scientific American, Feb 2026, per search). Lean statements at https://github.com/google-deepmind/formal-conjectures.
- Equational Theories Project (arXiv 2512.07087; repo https://github.com/teorth/equational_theories): all implications among 4694 laws determined, formalized in Lean. Proof that crowd + automation + Lean works for a closed family.
- Epoch FrontierMath: Open Problems (https://epoch.ai/frontiermath/open-problems), expanded to 50 problems; verifier programs check answers. FrontierMath Erdos: 68 open Erdos problems in Lean.
- AI for Math Fund (https://www.renaissancephilanthropy.org/ai-for-math-fund): $35.1M pledged by one report; sources disagree on rounds.
- Polymath (Gowers, 2009): crowd mathematics, from memory, unverified here.
- Small contribution: do not build a platform; feed ledger-verified results into these (a Lean file to formal-conjectures, a negative result to a CAMI-style benchmark).

## (g) Community hypothesis testing: OPEN

- Existing venues test algorithms against fixed gold standards (CAMI, DREAM) or solve fixed lists (Erdos, ETP). I found no general venue where outside parties challenge an AI-generated candidate pattern with their own blind controls. Related: arXiv 2609.17631 ("Making AI-Assisted Claims Independently Challengeable", search-reported, unverified) frames the same need as a publication protocol, which suggests the gap is recognized but unfilled.
- Small contribution: a public append-only ledger where anyone can append a counter-check (prior art, artifact, counterexample) that is linked to the record and cannot overwrite it.

## Caveats

- Several 2026 arXiv items were seen only in search snippets. Confirm them before relying on specifics.
- "Not found" means not found in a handful of searches.

## Citation verification addendum (added by the coordinating session, 2026-12-17)

Every arXiv identifier cited above was checked against the arXiv API in one batch query
(`https://export.arxiv.org/api/query?id_list=...`, raw response saved at
`/home/desalzes/projects/bombalaka-sources/local/arxiv-check.xml`). All 17 exist and their titles
match the use made of them here, so the "unverified, from a search snippet" warnings on the
identifiers themselves are withdrawn. Confirmed: 2409.11363 CORE-Bench, 2504.01848 PaperBench,
2505.11855 SPOT, 2505.13400 Robin, 2507.18901 REPRO-Bench, 2512.07087 Equational Theories Project,
2601.07421 Erdos Problem #728, 2603.08127 EvoScientist, 2604.02617 AutoVerifier,
2604.24658 Agent-Native Research Artifacts, 2605.27710 DeepSciVerify,
2606.08256 Traxia, 2606.26158 Life After Benchmark Saturation,
2606.27386 Agentic Publication Protocol, 2609.00065 Scientific Agent Skills,
2609.17631 Publication Authority (PAC-2026), 2611.38363 VeriLoop.

What this check does NOT establish: that the papers' claims are correct, that they are
peer reviewed, or that the numbers quoted above (such as agent scores) are accurately
transcribed from them. Abstracts were read for the seven closest items only.

VeriLoop's code was then located and shallow-cloned (github.com/shangliy/VeriLoop, MIT, commit
b28232e): see `repository-audits/VeriLoop.md`. It changes gap (b) from "nothing exists" to "a
published design exists, with code". Discovery Lab must cite it rather than claim the idea.
