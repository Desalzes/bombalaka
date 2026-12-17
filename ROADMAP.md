# Roadmap

Proposed stages for Discovery Lab, 17 December 2026. Stage 0 is done. Nothing after it has started,
and nothing after it should start without the operator's go-ahead.

The ordering follows the operator's stated build order: schema and ledger first, then a
single-slice smoke test that proves failures get recorded, then a promotion rule gated by domain
checks. Each stage has an exit condition that can be checked, not a feeling of completeness.

---

## Stage 0: Survey. DONE

Establish the workspace and find out what already exists.

Delivered: 29 repository audits, four category catalogs, 31 databases probed live, the Claude
Conjectures methodology studied from its technical paper, local foundations mapped (Cairn,
Calc_Theory, Wingnut registry), a gap analysis with citations verified against the arXiv API, and
the conjecture record drafted as a JSON Schema with a passing negative control.

The survey's most important result is negative: **VeriLoop already publishes a claim ledger with
deterministic gates and cross-model auditing** (MIT, arXiv 2611.38363). The plan below is narrower
than it would have been a day ago, and the remaining novelty is in domain gates, cross-project
scope, and outside challengeability.

---

## Stage 1: Ledger and schema

Build the smallest durable store, before any heavy search runs.

- Finalise the record schema after reading VeriLoop's `claims.py` state transitions.
- Append-only store: one file per record version, committed to git, id as SHA-256 of canonical
  JSON, supersession instead of editing. Pattern from configctl, no dependency on it.
- A disposable SQLite index, rebuildable from the files, with filters on `status` and on
  `supporting_evidence[].ref_id`.
- Schema validation in CI, including the negative controls that must be rejected.

**Exit condition**: records can be appended and queried by status and ref_id; the index can be
deleted and rebuilt from files alone; CI rejects a `verified` record that has no artifact.

**Not in this stage**: agents, pipelines, data fetching.

---

## Stage 2: Single-slice smoke test

One scout pass and one critic pass on a slice small enough to be boring.

- Mathematics slice recommended first, because the gate is unambiguous: one narrow recurrence or
  identity family, with the Lean check deciding the outcome.
- Scout emits candidate records with thresholds stated up front. Critic runs on a different model
  family, in a fresh context, without the scout's reasoning, and appends `prior_art`,
  `artifact_check`, `blind_control` and `counterexample_hunt` entries.
- Deliberately include a claim that should fail, and a check that should come back inconclusive.

**Exit condition**: the failed run and the inconclusive run are both in the ledger with clear
reasons. If only successes appear, the system is broken and this stage has not passed.

---

## Stage 3: Promotion gates

Make `verified` mean something, and make it unavailable to the thing that produced the claim.

- Mathematics gate: Lean kernel check plus axiom audit, reusing Calc_Theory's script, banning
  `sorry`, `native_decide` and custom axioms. Artifact path recorded in the record.
- Biology gate: reproduction on an independent dataset, plus required limitations and a named next
  experiment. Never called experimental confirmation.
- Only a gate runner may append `verified`.

**Exit condition**: one record promoted to `verified` through the Lean gate, one refused by it, and
no path by which a scout can promote its own output.

---

## Stage 4: Receipts

Bind claims to the computations behind them, using existing standards.

- A conjecture-record profile over RO-Crate plus an in-toto predicate type, with SHA-256 receipts
  following Wingnut's `experiment-receipt-v1` conventions.
- Input slices pinned by accession list and content hash; code by commit; environment by lockfile.

**Exit condition**: a third party can take a `verified` record and re-run it from the receipt
alone. This is also the first thing worth proposing upstream (see gap 5 in
[RESEARCH_GAPS.md](RESEARCH_GAPS.md)).

---

## Stage 5: First real biology slice

Only after stages 1 to 4 hold.

- A few MGnify v2 analyses, taxonomy tables only, sizes checked with ENA `filereport` before any
  download. Reference data on the SATA drives, never in git.
- Both Kraken2 and MetaPhlAn where memory allows, treating their disagreement as a control.
- Dual-use policy agreed before this stage starts: claims and analysis published, protocols not.

**Exit condition**: a biology candidate survives a critic pass and an artifact check, with its
limitations recorded, and the documents describing it do not call it a discovery.

---

## Stage 6: Outside challenges

The genuinely open gap, attempted last because it needs something real to attack.

- A public, append-only path for an outsider to add a counter-check to any record, unable to
  overwrite it, arriving as a pull request under Wingnut's review rules.
- Refutations as citable as confirmations.
- Feed results outward: a Lean file to formal-conjectures, a negative result to a CAMI-style
  benchmark. **Do not build a challenge platform**; that space is solved.

**Exit condition**: one counter-check from someone outside this project is in the ledger, and one
result has been contributed upstream.

---

## Priorities, if time is short

1. **Stages 1 to 3.** The ledger with real gates is the foundation and the operator's stated step
   one. Without it nothing else has anywhere to go.
2. **Stage 4, the receipt profile.** Small, standards-shaped, and useful to people who use nothing
   else from this project.
3. **Stage 6, outside challenges.** The most original idea here, and the hardest, because it needs
   people rather than code.

Deliberately deprioritised: anything competing with VeriLoop, any new challenge platform, workflow
engine, retrieval library or provenance format, and protein structure prediction on this machine.

---

## Standing risks

- **Overclaiming.** The failure mode that would discredit the project fastest. Mitigated by the
  schema, the gates, and the vocabulary rules in [README.md](README.md).
- **Prior art.** The weakest link in every system surveyed, including Claude Conjectures, whose own
  pages note some entries may already be known. `prior_art` is a required check, not a nicety.
- **Metagenomic artifacts.** Chimeras, contamination and annotation errors manufacture surprising
  patterns. Hence the mandatory `artifact_check`.
- **Machine limits.** Reference databases, not the GPU, are the ceiling. Slices must stay small by
  construction.
- **Building before deciding.** The temptation is to start coding a platform. The build order
  exists to prevent that, and stage 2 is the honest test of whether the thing works at all.
