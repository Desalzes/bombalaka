# Proposal: ledger build order and promotion rule

Status: proposal, not implemented. Source: operator's build order of 17 Dec 2026.
Schema: [conjecture-record.schema.json](conjecture-record.schema.json), with examples in
[examples/](examples/).

## The three steps, in order

1. **Schema and ledger first.** An append-only store of conjecture records, plus a query filter
   on `status` and on `supporting_evidence[].ref_id`, exists before any heavy search runs.
   Records are never edited: a status change appends a new record with the same
   `conjecture_id` and a later `created_at`. The current status of a conjecture is the status of
   its latest record.
2. **Single-slice smoke test.** One scout pass and one critic pass on a tiny slice (a few
   accessions from one repository, or one narrow recurrence or identity family). The test
   passes only if failed and inconclusive runs also land in the ledger with clear reasons. A
   ledger that only fills up with successes is broken.
3. **Promotion rule.** A record becomes `verified` only when its domain gate passes.

## Status meanings

| Status | Means | Does NOT mean |
|---|---|---|
| `candidate` | A pattern a scout produced, with evidence attached. | That anything is true. |
| `falsified` | A check refuted it. Kept forever so nobody repeats it. | That the record was a waste. |
| `reproduced` | A second, independent run (other agent or model family, fresh context) got the same computational result. | That the result is real outside the computation. |
| `verified` | The domain gate passed (below). | In biology: that it is an experimentally confirmed discovery. |

## Domain gates

- **calc_theory:** a Lean proof (or a checkable certificate) that compiles against a pinned
  toolchain and mathlib, with an axiom audit showing no `sorry` and no extra axioms. The path to
  the proof goes in `verification.domain_artifact`.
- **bio_metagenomics:** reproduction on an independent dataset (different study, not a resample
  of the original), plus explicit `limitations` and a named next test. Even then, `verified`
  means "computationally verified", the strongest claim software can make. An experimentally
  confirmed biological discovery needs wet-lab work outside this ledger, and the docs must
  never say otherwise.

The schema enforces the minimum mechanically: `verified` requires `reproduced: true`, a
non-empty `domain_artifact`, at least one limitation and at least one adversarial check
(see `examples/INVALID-verified-without-artifact.json`, a negative control the schema rejects).
It cannot check that the artifact is real; the gate runner must.

## Open questions

- Who may append a `verified` record: only a gate runner, never a scout? (Recommended: yes.)
- Should records carry a hash of the previous record for tamper evidence (a simple hash chain)?
- Is `reproduced` allowed for biology when the second run used the same dataset?
  (Recommended: no; same-data reruns are recorded as an `artifact_check`.)
