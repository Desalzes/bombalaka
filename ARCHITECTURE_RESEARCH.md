# Architecture research

A proposal, not an implementation. Written 17 December 2026 from the survey in
[REPOSITORY_INDEX.md](REPOSITORY_INDEX.md) and the gap analysis in
[RESEARCH_GAPS.md](RESEARCH_GAPS.md).

The design question is not "how do we build a discovery platform". It is "what is the smallest
thing that is genuinely missing, given that paper-qa, openevolve, Snakemake, PROV, RO-Crate,
MMseqs2, Kraken2 and Lean already exist and work". The answer this survey supports: **a durable,
append-only, status-typed record of claims, with gates that the claim's author cannot open.**
Everything else should be borrowed.

---

## 1. Design constraints

1. **The ledger is the product.** Agents, pipelines and models are replaceable; the record of what
   was claimed, checked, refuted and verified is what accumulates value.
2. **Append-only, hash-identified.** No record is edited. A status change appends a new record.
   This follows configctl's working pattern (one JSON event per file in git, ids that are SHA-256
   of canonical JSON, supersession instead of editing) without depending on it.
3. **The generator never grades itself.** Wingnut's separation of powers, and the clearest
   shortfall in every AI discovery system inspected.
4. **Honest ceilings.** Mathematics can reach a machine-checked proof. Biology cannot: the
   strongest claim is "computationally verified", and the code should make overclaiming awkward.
5. **Small enough to finish.** One workstation, no cloud spend, no model weights, no reference
   databases larger than the machine.
6. **Boring storage.** Plain files in git, with any index rebuildable from them. If the project
   dies, the records are still readable.

---

## 2. Layers, and who provides them

| Layer | Decision | What provides it |
|---|---|---|
| Record schema | **Build.** Nothing covers claim status plus adversarial checks | `proposals/conjecture-record.schema.json` |
| Append-only store | **Build thin.** One file per record version in git | Pattern from configctl; DataLad and nanopub as references |
| Index and query | **Build thin, disposable.** SQLite rebuildable from the files | Calc_Theory's registry as the model |
| Receipts and provenance | **Integrate** | `prov` (PROV-JSON, round trip verified), `ro-crate-py`, CWLProv's BagIt layout as the shape, Wingnut's `experiment-receipt-v1` for conventions |
| Hashing | **Build (one function)** | SHA-256 over canonical JSON. RO-Crate adds no hashes; DVC uses md5 |
| Literature retrieval | **Integrate** | paper-qa (Apache-2.0) |
| Database access | **Integrate** | biopython for NCBI and UniProt; direct REST per [DATASETS.md](DATASETS.md) |
| Biology analysis | **Integrate** | MMseqs2, Kraken2, MetaPhlAn, HMMER, cobrapy |
| Pipeline execution | **Integrate** | Snakemake (verified working locally) |
| Verifier-driven search | **Integrate where a check is executable** | openevolve |
| Mathematics gate | **Integrate** | Calc_Theory's Lean audit: no `sorry`, no `native_decide`, no custom axioms, up to KERNEL_VERIFIED |
| Biology gate | **Build thin** | Reproduction on an independent dataset, plus required limitations and a named next experiment |
| Scout and critic roles | **Build thin** | Prompts and a runner over existing agent tooling |
| Cross-model auditing | **Study first, then integrate or borrow** | VeriLoop (MIT) already implements this. Read `claims.py` and the gate before writing any of it |
| Challenge platform | **Do not build** | Contribute to CAMI, Erdos problems, Equational Theories, formal-conjectures |
| Coordination layer | **Pattern only, no dependency** | configctl has no status or evidence fields and no agent runner; "Cairn jj" in Wingnut's docs is aspirational |

Roughly: four small things to build, everything else borrowed.

---

## 3. The record

Defined and validated in [proposals/conjecture-record.schema.json](proposals/conjecture-record.schema.json),
with the build order and gate definitions in [proposals/promotion-rule.md](proposals/promotion-rule.md).

Shape: `conjecture_id`, `domain` (`bio_metagenomics` or `calc_theory`), `status` (`candidate`,
`falsified`, `reproduced`, `verified`), `title`, `created_at`, `provenance`
(`agent_or_runner`, `code_commit`, `query_or_params`), `supporting_evidence[]`
(`source_type`, `ref_id`, `summary` with exact thresholds), `adversarial_log[]`
(`check_type` of `prior_art`, `blind_control`, `artifact_check` or `counterexample_hunt`,
`outcome` of `passed`, `failed` or `inconclusive`, `notes`), and `verification`
(`reproduced`, `domain_artifact`, `limitations[]`).

Two properties the schema already enforces mechanically:

- A `verified` record must have `reproduced: true`, a non-empty `domain_artifact`, at least one
  stated limitation, and at least one adversarial check. A negative control that claims
  verification with no proof and no reproduction is rejected, which was tested
  (`proposals/examples/INVALID-verified-without-artifact.json`).
- `falsified` and inconclusive outcomes are ordinary records, not failures to write.

What the schema cannot check, and the gate runner must: that the artifact is real, that the
thresholds were set before looking, and that the critic was a genuinely independent run.

---

## 4. Flow

```text
  slice definition (dataset + accessions, or an identity family)
        |
        v
  SCOUT  reads the slice with existing tools, emits candidate records
        |  (status=candidate; thresholds stated; no self-grading)
        v
  CRITIC  different model family, fresh context, no access to the scout's reasoning
        |  runs prior_art, artifact_check, blind_control, counterexample_hunt
        |  appends adversarial_log entries: passed, failed OR inconclusive
        v
  +-- failed ---> append status=falsified, with the reason. Kept forever.
  |
  +-- survives --> REPRODUCTION: independent run, different dataset or runner
        |                     |
        |                     +-- differs ---> falsified or inconclusive, appended
        v
      DOMAIN GATE (the only writer of status=verified)
        calc_theory: Lean kernel check + axiom audit -> artifact path recorded
        bio_metagenomics: independent-dataset reproduction + limitations + next test
        |
        v
      status=verified, meaning computationally verified. In biology, never
      "experimentally confirmed": that needs a wet lab, outside this system.
```

Each arrow writes a record. Nothing overwrites. The second step of the build order is a smoke test
whose only pass condition is that the failed and inconclusive paths wrote their records too.

---

## 5. What a receipt is here

A receipt binds a claim to the computation behind it:

- the input slice, by accession list and SHA-256 of the fetched bytes,
- the code, by git commit,
- the environment, by a pinned lockfile,
- the outputs, by hash,
- the claim record id.

PROV and RO-Crate express the first four already, and cwltool demonstrates the packaging. The
missing piece is the fifth, which is gap 5 in [RESEARCH_GAPS.md](RESEARCH_GAPS.md) and the clearest
candidate for an upstream-shaped contribution: a conjecture-record profile over RO-Crate plus an
in-toto predicate type.

---

## 6. Local compute, as measured

From the biology survey, on this machine (RTX 5060 Ti 16 GB, Ryzen 5 7600X, 32 GB RAM):

**Runs now**: biopython, MMseqs2 (20,000 sequences clustered in 25 s), Kraken2, MetaPhlAn,
scanpy (700-cell demo in 42 s), cobrapy, Snakemake, prov, ro-crate-py, cwltool, Lean.

**The real limit is RAM and reference databases, not the GPU**: Kraken2's standard database needs
about 29 GB or more, nf-core/mag's CAT_nr about 200 GB, GTDB-Tk about 110 GB, AlphaFold-style
databases hundreds of GB. Shared data belongs on the SATA drives (`hdd catalog` before fetching
anything), never in this repository.

**Needs care or cloud**: OpenFold pins CUDA 12.4 and PyTorch 2.5 with Blackwell support unverified;
DeepVariant is a multi-GB TensorFlow stack. Neither was run.

**Design consequence**: the first slices must be small by construction, a few accessions or one
identity family. Marker-gene profiling (MetaPhlAn) over k-mer profiling (Kraken2) where memory is
tight, and running both for disagreement is a cheap built-in control. Protein structure prediction
is out of scope locally; use AlphaFold DB's existing predictions instead of computing new ones.

---

## 7. Multiple providers

The cross-model critic is the point of using more than one provider, and DeepSciVerify's finding
that models differ in calibration supports it. Practically: the critic must run as a different
model family, in a fresh context, without the scout's reasoning, and every disagreement is stored
rather than resolved silently. SPOT's finding that LLM verifiers of research are weak is the reason
a model is never the final gate: that is what the Lean kernel and independent datasets are for.

No API keys, accounts or paid calls were used in this survey, and none should be committed.

---

## 8. Human review and community contribution

Claude Conjectures' promotion rule is a human one: a lead becomes a conjecture when at least one
scientist judges it well supported and worth testing. There is no substitute for that, and no
intention to pretend otherwise.

What this project can add is the opposite direction, which is gap 7, the one genuinely open gap:
an outsider can append a counter-check to a record, it cannot be overwritten or quietly dropped,
and a successful refutation is as citable as a confirmation. Mechanically that means contributions
arrive as pull requests appending records, under Wingnut's existing review rules.

---

## 9. What this architecture refuses to do

- Compete with VeriLoop on cross-model auditing of ML workspaces.
- Build another challenge platform, workflow engine, retrieval library or provenance format.
- Call anything in biology a discovery.
- Hold large datasets or third-party source trees in git.
- Depend on an unfinished local coordination layer.
- Build the platform before the ledger and the smoke test exist.

---

## 10. Open questions for the operator

1. May a scout ever append a `verified` record, or only a gate runner? (Recommendation: only a
   gate runner.)
2. Should records carry the previous record's hash, forming a chain, so tampering is visible?
3. For biology, does `reproduced` require a different dataset, or is a same-data rerun enough?
   (Recommendation: different dataset; a same-data rerun is an `artifact_check`.)
4. Dual-use policy for biology. Claude Conjectures' lab-supported entries include nucleases, and
   one carries a patent application. Recommendation: publish claims and analysis, never protocols,
   and set the policy before the first biology slice runs.
5. Which upstream contribution to attempt first: the receipt profile, or one of the approachable
   issues listed in [REPOSITORY_INDEX.md](REPOSITORY_INDEX.md)?
