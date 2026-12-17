# Research gaps

Where the open-source scientific-discovery ecosystem has real holes, and where it does not.
Assessed 17 December 2026. Evidence is in `notes/gap-evidence.md` (with a citation-verification
addendum), `notes/catalog-ai-discovery.md` and the per-project audits.

**The bar for listing a gap here**: evidence that it is actually unfilled, from code read or a
primary source located, not from the absence of a search result. Several candidate gaps failed
that bar and are recorded below as already solved. A repository being AI-related does not make it
valuable, and a gap being appealing does not make it real.

All 17 arXiv identifiers cited across these notes were checked against the arXiv API and exist with
matching titles. That confirms the papers are real, not that their claims or the numbers quoted
from them are correct.

---

## Summary

| # | Candidate gap | Verdict | What Discovery Lab could add |
|---|---|---|---|
| 1 | Persistent hypothesis tracking across runs | Partly solved | An append-only, status-typed ledger that outlives any one run or system |
| 2 | Cross-agent / cross-model verification | **Partly solved, with published code** | Domain gates behind the cross-model critic; cite VeriLoop, do not reinvent it |
| 3 | Automated reproduction of published results | Partly solved | Store reproduction attempts, failures included, as durable records |
| 4 | Evidence and contradiction tracking | Partly solved | Typed contradicts/supports edges between records, carrying provenance |
| 5 | Standardized experiment receipts | Partly solved: standards exist, no claim-level profile | **A conjecture-record profile over RO-Crate plus in-toto. Best-defined contribution** |
| 6 | Open research challenge platforms | **Solved. Do not build one** | Feed results, including negative ones, into CAMI, Erdos, Equational Theories |
| 7 | Community hypothesis testing | **Open** | A public ledger where an outsider can append a counter-check that cannot be overwritten |
| 8 | Separating hypothesis from evidence as typed objects with gates | Partly solved | Status gates that a scout cannot set for itself |
| 9 | Negative-result recording | Partly solved in form, absent in practice | Failed and inconclusive runs as first-class records |
| 10 | Replay of a discovery run itself | Open, and hard | Pin model version, prompts and corpus snapshot in the provenance block |

---

## 1. Persistent hypothesis tracking: PARTLY SOLVED

Agent memory exists. EvoScientist (arXiv 2603.08127) has ideation and experimentation memory;
ARIA's Albert benchmark restricts memory per run on purpose. But in every system inspected, state
is scoped to one run and one system. The clearest evidence is in code: openscientist, the best
case, keys hypotheses to `job_id` with cascade delete
(`openscientist/src/openscientist/database/models/hypothesis.py`), so deleting a job deletes its
hypotheses. hypothesis-forge writes a JSON folder per run. Snakemake, DVC and DataLad all track
outputs and have no concept of a claim at all.

**Add**: a store whose unit is the claim, not the run, which no single system owns.

## 2. Cross-model verification: PARTLY SOLVED, AND SOMEONE SHIPPED IT

This was the most attractive gap and it is the one where prior art is strongest. **VeriLoop**
(arXiv 2611.38363, code at github.com/shangliy/VeriLoop, MIT) is a published harness with exactly
the shape proposed here: a deterministic claim ledger with states `proposed`, `supported`,
`unsupported`, `refuted`, `killed` and `waived`, numerical provenance binding logged numbers to
the written report, and read-only cross-model auditing, evaluated against a frozen SHA-256
benchmark. Also real: AutoVerifier (2604.02617) and DeepSciVerify (2605.27710), which found that
different models have different calibration biases, supporting the use of more than one. SPOT
(2505.11855) is the caution: LLM verifiers of research are weak and lose confidence when the same
check repeats.

Meanwhile, every discovery system inspected generates, critiques and ranks with a **single model
family**: hypothesis-forge's `llm/provider.py` is Gemini-only; AI-Scientist ensembles the same
model in `perform_review.py`.

**What is still missing**, by VeriLoop's own documentation: its shipped workflow is T0, local, and
it states plainly that the same user can replace the inputs and reports. Its T1 (isolated
execution, signed receipts) and T2 (independent replay by a separate runner) are marked
**proposed**, not built. And nothing behind the critic is a *domain* gate: no proof checker, no
independent dataset.

**Add**: domain gates (Lean kernel check; reproduction on a genuinely different dataset), and
cross-project scope. Cite VeriLoop prominently. Read its `claims.py` before writing a state machine.

## 3. Automated reproduction of published results: PARTLY SOLVED

Benchmarks are plentiful and moving fast: CORE-Bench (2409.11363) with a 2026 follow-up reporting
saturation (2606.26158), PaperBench (2504.01848, best agent about 21% against 41% for human
experts), REPRO-Bench (2507.18901, best agent 21.4%). Human processes exist: ReScience C publishes
replications, CODECHECK issues certificates after an independent re-run.

What none of them do is **accumulate outcomes about real papers over time**. A benchmark measures
an agent; it does not leave behind a durable record that paper X's figure 3 did not reproduce in
December 2026, with the receipt attached.

**Add**: reproduction attempts as ledger records, failures included.

## 4. Contradiction tracking: PARTLY SOLVED

Only prototypes. Nanopublication contradiction work (Asif, Tiddi, Gray) shows provenance helps
explain conflicts. ORKG has structured comparisons but no contradiction detection found, and a 2025
evaluation reports quality problems such as empty cells. SciFact has not been pushed since 2023.
Traxia (2606.08256) proposes contradiction detection in a knowledge graph and is a single-author
preprint describing a system under development. scite.ai is closed and commercial. In the
inspected tools, paper-qa's "contracrow" is a settings preset that asks a model whether a claim is
contradicted (`src/paperqa/configs/contracrow.json`), with no structure that remembers the answer.

**Add**: typed edges between records, so a contradiction is stored rather than re-asked.

## 5. Claim-level experiment receipts: PARTLY SOLVED, AND THE BEST FIT

The standards are mature and were verified locally: W3C PROV round-tripped through the `prov`
library; cwltool's `--provenance` produced a BagIt bag with sha256 manifests and PROV in six
formats; ro-crate-py wrote a valid crate; Workflow Run RO-Crate profiles are published and
implemented by several workflow systems; in-toto and SLSA with Sigstore sign attestations over a
digest.

They all answer "what ran, on which inputs". **None has a profile for a claim**: no status, no
adversarial checks, no evidence strength. in-toto has no predicate type for a scientific claim.
RO-Crate adds no file hashes by default, and DVC hashes with md5.

**Add**: a conjecture-record profile (JSON Schema, an RO-Crate profile, an in-toto predicate type)
with SHA-256 receipts, reusing Wingnut's receipt conventions. This is small, concrete, standards-
shaped, and useful to people who will never use anything else from this project.

## 6. Open research challenge platforms: SOLVED. DO NOT BUILD ONE

CAMI I and II are the established blind benchmarks for metagenomics, with simulators (CAMISIM)
giving ground truth. DREAM Challenges run on Synapse. On the mathematics side: the Erdos problems
site, the Equational Theories Project (2512.07087, all implications among 4,694 laws settled in
Lean), DeepMind's formal-conjectures with Lean statements, and Epoch's FrontierMath open problems
with verifier programs.

Building another venue would be duplicated effort and would attract nobody.

**Add**: contribute into these. A Lean file to formal-conjectures. A negative result or a blind
control to a CAMI-style benchmark.

## 7. Community hypothesis testing: OPEN

The one gap with no counterexample found. Existing venues test *algorithms* against fixed gold
standards (CAMI, DREAM) or solve *fixed lists* of problems (Erdos, Equational Theories). None is a
place where an outside party can take a machine-generated candidate pattern and attack it with
their own controls, with the attack recorded whatever its outcome.

Claude Conjectures is the nearest thing and it is one-directional: the catalog publishes 270
conjectures with evidence and invites grant applications, but outsiders cannot append a
counter-check to an entry, and rejected leads are not published at all (about 2.3 million leads
became 270 conjectures; the funnel's contents are not released). Publication Authority
(2609.17631) frames independent challengeability as an open problem, which suggests the need is
recognised and unmet.

**Add**: a public append-only ledger where anyone can append a `prior_art`, `artifact_check` or
`counterexample_hunt` entry linked to a record, unable to overwrite it, and where a successful
refutation is as citable as a confirmation. This is the most original thing on this list, and the
hardest, because it needs people, not code.

## 8. Typed objects with status gates: PARTLY SOLVED

The best existing attempts are claude-scientific-skills' `hypothesis-generation` schema (distinct
objects, a status enum, validators, rival hypotheses, an evidence ledger, MIT) and openscientist's
hypotheses-versus-findings split with a real `validate_citation` returning `verified`,
`verified_normalized`, `mismatch` or `unchecked`. openscientist's status vocabulary differs across
its own code layers.

The missing piece is **who may set the status**. In every inspected system the generator can mark
its own work good.

**Add**: `verified` writable only by a gate runner, never by a scout. Drafted in
`proposals/promotion-rule.md` and partly enforced by the schema already.

## 9. Negative-result recording: PARTLY SOLVED IN FORM, ABSENT IN PRACTICE

Wingnut already requires first-class negative results, and Claude Conjectures' entry pages carry
Limitations sections. But no inspected system has a store for refuted claims.
AI-Scientist-v2's `is_buggy` flag (`ai_scientist/treesearch/journal.py`) marks failed *executions*
inside one run, not refuted *claims*. Everything else is prose advice.

**Add**: make this mechanical. The build order's second step is a smoke test that passes only if
failed and inconclusive runs land in the ledger with their reasons.

## 10. Replay of a discovery run: OPEN AND HARD

No inspected system pins model version, prompts and the retrieved corpus snapshot together so a
discovery run can be replayed. data-to-paper's recorded-response replay comes closest and exists
only for its tests. Model providers deprecate versions, so perfect replay may be impossible.

**Add**: record what can be recorded (model identity, prompt hash, corpus snapshot id, parameters)
in the provenance block, and state plainly that re-running the agent is not guaranteed. Honesty
about this limit is worth more than a false guarantee. Note that Claude Conjectures does not
publish its prompts, agent code or model identities either, so its own funnel is not replayable
from outside.

---

## Candidate gaps that turned out not to be gaps

- **Another challenge platform**: see 6. Solved.
- **A workflow engine for science**: Snakemake and Nextflow are mature. Use them.
- **A literature retrieval system**: paper-qa exists and is well maintained.
- **A provenance format**: PROV and RO-Crate exist and were verified working locally.
- **An evolutionary search engine with verifiers**: openevolve exists, 183 tests passing.
- **A claim ledger with cross-model audit**: VeriLoop shipped it. This was the biggest correction
  of the survey.

## Where to start

1. **The receipt profile** (gap 5): smallest, most concrete, standards-shaped, useful to others.
2. **The ledger with domain gates** (gaps 1, 8, 9): the foundation everything else needs, and the
   operator's stated step one.
3. **Community counter-checks** (gap 7): the genuinely open gap, attempted only after 1 and 2 work,
   because it needs something real for people to attack.

Deliberately not first: anything that competes with VeriLoop, any new challenge platform, and any
new workflow engine.
