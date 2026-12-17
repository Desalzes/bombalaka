# Local foundations for Discovery Lab

Inspected 17 Dec 2026, read only. All repos below were read in place and not modified.

## 1. Cairn

"Cairn" names four different things on this machine. Do not treat them as one system.

### 1a. config-control-center / cairn-lab (`configctl`), the real code
- Paths: `~/projects/config-control-center`, `~/projects/cairn-lab` (the combined lab; same package plus `research/vcs-lab`). Package `src/configctl/` (about 5,700 lines of Python). README and `PROJECT_CONFIG.md` agree it is "Project Cairn / Config Control Center": a local, on-demand tool that gathers per-project state across ChatGPT, Claude Code and Codex. No daemon, no polling, no AI calls during refresh.
- Storage model (code, not description): a separate **state repo**, a plain local git repo (`src/configctl/staterepo.py`, `git init -b main`, commits as `configctl`), holding `projects/<id>/events/<name>.json`, one file per event, never edited; a rebuildable **SQLite index** (`src/configctl/store.py`: tables events, cursors, quarantine, source_health, releases, seen_marks, alerts). Event id = first 16 hex chars of sha256 over canonical JSON (`src/configctl/ids.py`). No jj, and no `refs/notes/ai` in the production code. A grep for `jj` and `refs/notes` hits only `research/vcs-lab/`.
- Event schema `cc-event/1`: `src/configctl/data/cc-event.schema.json`. Fields: project, producer{agent, surface, model}, session, created_at, kind (handoff, checkpoint, decision, blocker, note, prompt_proposal, observation), headline, parent, supersedes[], summary_md, next, blockers_opened/cleared, decisions, deadlines, metrics, verified[], unverified[], refs{commits, urls, files[name, sha256]}, rails. `additionalProperties: false`. Protocol: `docs/protocol.md` ("write one new file, never edit an earlier event; name parent; supersedes for replacement").
- Reducer `src/configctl/reduce.py` builds heads, forks and contradictions; the program, not the agents, assigns ids and order; AI text is untrusted data. `src/configctl/screen.py` screens for secrets and quarantines (hold and release by sha256). Collectors in `src/configctl/collectors/` (inbox, state_repo, local_repo; local repos read-only). Interfaces: CLI (`cli.py`), Tk GUI, local web page, an MCP server (`mcp_server.py`). Tests: `tests/` (README reports 369 passed, 18 display skips on 14 Dec in a cloud environment; I did not re-run them).
- Status per its own docs: phase 2 local readers implemented on a review branch; live Ubuntu rollout and phase 3 remote sync unverified or unbuilt. Not an agent runner.

### 1b. cairn-lab/research/vcs-lab and cc-cairn-provider (research only)
- `~/projects/cairn-lab/research/vcs-lab/` (copy in `~/projects/cc-cairn-provider/research/vcs-lab/`). README says "Research only. This lab does not migrate projects or install a production provider."
- `PROVIDER_CONTRACT.md` (draft v0): Reader, Workspace (create, checkpoint, restore), Task (ready, claim with expected_version, lease, submit, release), Verifier (receipts bind exact revision, check definition, environment, exit status, output hash), Integrator (atomic compare of expected head, no stale or unverified candidate advances the authoritative ref), Host (sync). Status codes OK, UNSUPPORTED, STALE, CONFLICT, DENIED, INVALID, FAILED; "never encode failure as OK".
- Implemented: only the Git reader (`git_provider.py`: capabilities, snapshot, diff, inspect; other operations return UNSUPPORTED), a jj adapter (`cairn_vcs_jj.py`, jj 0.48.0, needs Git 2.42 or later for colocated mode), a Git adapter, a grader (`grader.py`, 24/24 scripted trials claimed), a crash-safe checkpoint store (`checkpoint_store.py`, one immutable acknowledgement per private directory with a digest), packet pause/handoff/review modules, `concurrency.py`, `cairn_tasks_beads.py`. Workers in trials are scripts, not LLM agents. Authenticated identity, idempotency, verifier receipt gates and a production integration service are explicitly unimplemented.

### 1c. cairn-workspace (`fdt-cairn`)
- `~/projects/cairn-workspace/` has no git commits (`git log` reports an unborn master). It is a rclone-synced folder mirrored to a Google Drive remote (`cairn_sync.sh`), holding markdown handoffs in `handoffs/` named `YYYY-MM-DD-<agent>-<role>-<topic>.md`, role profiles, and futures-specific lab scripts. `CLAUDE.md` calls Cairn "Contained Agentic Inference & Research Nodes": a doc-based multi-session protocol with exposure tiers (`CLEAN_ROOM` vs `AUDIT_SCOPED`).
- `harness-lab/middleware_gate.py` (v2.1) is real code: Stage-0 deterministic validity gate, bubblewrap air-gap with `--unshare-net` and a git-archived clean-room copy, adapter manifest tier checks, blocks same-model self-judging, GPU lock. It is written for futures_daytrading; not generic.

### 1d. What Wingnut means by "Cairn jj"
`~/projects/wingnut/docs/ai-research-methodology.md` section 3 describes a four-stage Generate, Critique, Implement, Verify workflow "adapted from Project Cairn" with "workspace isolated via Cairn jj". Per the code above, jj isolation exists only as the research adapter (1b); it is aspirational, not an installed service.

### What Cairn gives a conjecture ledger
| Need | Provided by Cairn | Path |
|---|---|---|
| Append-only persistence | One new JSON file per event in a git repo, never edited; git history as audit trail | `src/configctl/staterepo.py`, `docs/protocol.md` |
| Stable ids | sha256 of canonical JSON, 16 hex chars | `src/configctl/ids.py` |
| Supersession instead of edit | `parent`, `supersedes[]` plus reducer for forks | `reduce.py` |
| Rebuildable query index | SQLite cache, dropped and rebuilt from files | `store.py` |
| Untrusted-input screening | secret screen, quarantine, held reports | `screen.py` |
| Provenance | `producer`, `refs.commits`, `refs.files[sha256]` | cc-event schema |
| Verified vs claimed | `verified[]` vs `unverified[]` fields; contract rule "self-reported checks remain claims" | schema, PROVIDER_CONTRACT.md |
| Agent isolation | only research prototypes (worktrees, jj, bwrap in the futures gate) | vcs-lab, middleware_gate.py |

### Gaps and risks for hosting a ledger
- No domain fields: cc-event has no status taxonomy for candidate, falsified, reproduced, verified, and no evidence or adversarial-log arrays. `additionalProperties: false` blocks extra fields, so a conjecture record needs its own schema (as already proposed in `~/projects/bombalaka/proposals/conjecture-record.schema.json`), not a cc-event extension.
- Query by `status` and `ref_id` does not exist; the SQLite index is event-oriented (project and head), so a new index is needed.
- Append-only is by convention (new filenames, git history), not enforced; nothing prevents editing a file. A ledger needs a hash chain or git-verified immutability check.
- Cairn core is read-oriented: it collects reports and does not run agents, claim tasks, or enforce isolation. Task leases, workspace isolation and verifier receipts are contract drafts with only a Git reader implemented.
- Live rollout unverified; review branch status and PR state unclear; a deferred-findings list in `config-control-center/README.md` includes reducer edge cases.
- Hold-and-quarantine screening assumes secret-bearing text; check it does not mangle bio sequences or accession text.
- Reuse recommendation: copy the pattern (one file per record, canonical-JSON hash id, SQLite as disposable cache, quarantine) in Discovery Lab's own small module; do not take a runtime dependency on configctl until its rollout is verified.

## 2. Calc_Theory (`~/projects/Calc_Theory`, private repo, branch master)

### What exists
- Lean 4 library `CalcTheory/` (Basic, Carving, Counting, GRH, LeastNonResidue; about 900 lines) plus `CalcAudit.lean`, a custom `#audit_project Root strict` command that fails on `sorry` (via `sorryAx`), `native_decide`, custom axioms, or a proof whose type is not its statement; allowed axioms are only `propext`, `Quot.sound`, `Classical.choice`. Standing check: `scripts/lean-check` (lake build, re-elaborate root with the audit, audit fixtures; any `sorry` warning fails). Lean toolchain pinned in `lean-toolchain`, `lake-manifest.json`. I did not run it (memory rules, and it needs lake).
- `experiment_registry/` (`core.py` 402 lines, `__main__.py`, `catalog/phase4_historical.json`): SQLite WAL registry with CHECK constraints. `runs.status` in planned, running, completed, failed, aborted; `provenance` in executed, historical_report, external_report; also study, variant, seed, width_bits, target_set_id, trial and solved counts, metrics_json, source_ref, git metadata. Finishing a run in a terminal status is refused. No secrets stored (docstring). Tests: `registry_tests/test_registry.py` (160 lines). Output: `experiments/registry.sqlite`, `experiments/registry-report.md`. This records experiment outcomes (numbers), not claim verdicts.
- `schemas/problem-v1.schema.json`: problem capsule with status CONJECTURED, EMPIRICAL, PROOF_CANDIDATE, REFEREED, FORMAL_VERIFIED, REFUTED, UNRESOLVED; required fields schema_version, id, title, route, status, novelty, scope, statement, evidence[kind, path, commit, blob_sha, replayed], graph, next; plus `formal_audit{kernel_replayed, axioms_reviewed, independent_review}`.
- `schemas/cert-receipt-v1.schema.json`: Lean certificate receipt: verification_level in LITERATURE_CLAIM, STATIC_INSPECTION, EMPIRICAL_NUMERIC, KERNEL_VERIFIED, DUAL_KERNEL_VERIFIED; provenance{repo, commit (40 hex), lean_toolchain, mathlib_commit, source_pins, recorded_at}; verification{trust_mode (kernel_only, native_decide, static_only, empirical_only), kernels, axioms, zero_sorry, zero_prohibited_axioms, replayed_locally, replay_command, replay_exit_code}; witness{type, intervals ...}.
- `docs/research-protocol.md` (MW workflow): separate statement, hypothesis, candidate proof, experiments, referee verdict; search counterexamples and prior art; "never label empirical evidence as a proof; novelty is a separate verdict"; formal promotion needs original-statement alignment, strict Lean audit and dependency/axiom closure. `tools/research/*.mjs` (Node validators, 159 tests reported 13 Dec), `workflows/mw002-offline-pilot.json`, `docs/mw00x-*.md`. Rules in `AGENTS.md`, `CLAUDE.md`, `DECISIONS.md`, `PROJECT_CONFIG.md`, `SESSION_LOG.md`. Scope rail: synthetic instances only, no real keys or puzzles.

### Overlap with the conjecture record
| Conjecture record field | Calc_Theory counterpart |
|---|---|
| status candidate / falsified / reproduced / verified | problem-v1 status CONJECTURED / REFUTED / EMPIRICAL or PROOF_CANDIDATE / FORMAL_VERIFIED (richer, seven values) |
| provenance.code_commit | cert-receipt provenance.commit (40-hex), evidence[].commit and blob_sha |
| supporting_evidence[symbolic_check] | evidence[] and cert witness (interval enclosures) |
| adversarial_log[counterexample_hunt, prior_art] | protocol step 5 (counterexample and prior-art search) recorded in attempts; novelty field |
| verification.domain_artifact (Lean proof) | cert-receipt with KERNEL_VERIFIED and zero_sorry, plus `scripts/lean-check` |
| verification.reproduced | `replayed` flags, `replayed_locally`, `replay_exit_code` |
| limitations[] | `scope`, receipt witness summary (no dedicated limitations array) |

### Reusable for calc_theory
- The Lean promotion gate (`CalcAudit.lean`, `scripts/lean-check`) is the natural `verified` gate for math; pin toolchain and record `cert-receipt/v1` as the `domain_artifact`.
- Map `verified` only to KERNEL_VERIFIED or DUAL_KERNEL_VERIFIED with zero_sorry and zero_prohibited_axioms; EMPIRICAL_NUMERIC maps to `reproduced` at most; LITERATURE_CLAIM stays `candidate`.
- Keep the novelty verdict separate from truth (their rule; matches our adversarial prior_art check).
- Reuse the schema validators in `tools/research/` or port the JSON Schema to Python `jsonschema` (check whether installed).

### Gaps
- Registry is run-oriented SQLite (mutable status field on runs), not an append-only claim ledger; no claim-level verdict table, no adversarial log.
- No `domain` field or biology concepts; the problem capsule requires a proof-DAG `graph`, which is heavy for a lightweight candidate.
- Repo is private; any reuse by a public project needs a deliberate copy (clean, with licence), not a dependency. MW-006 (public preparation) is not authorised for release per its own doc.
- Lean needs `lake`, Mathlib and substantial RAM and disk; check `lake` availability and use a memory cage.
- "FORMAL_VERIFIED" is only as good as statement alignment; the protocol calls for human or independent review of statement fidelity, which an automated gate cannot supply.

## 3. Wingnut (`~/projects/wingnut`, public, branch main per its git)
- `schemas/experiment-receipt-v1.schema.json` "Wingnut Experiment Verification Receipt v1". Required: schema_version, receipt_id, experiment_id, hypothesis_id, track, evidence_tier, timestamp_utc, environment, matched_baseline, metrics, negative_controls (array, each with name, `expected_failure_detected`, detail), falsification_evaluation{criterion, outcome in SUPPORTED_IN_TIER, PARTIALLY_SUPPORTED, FALSIFIED, INCONCLUSIVE, notes}, artifacts. Optional git_commit. `evidence_tier` is a strict hierarchy: LITERATURE_CLAIM, ANALYTICAL_MODEL, SOFTWARE_TRACE_SIM, CYCLE_ACCURATE_RTL_SIM, SYNTHESIS_PNR_ESTIMATE, FPGA_MEASURED, SILICON_MEASURED.
- `wingnut_registry/core.py` (258 lines): zero-dependency SQLite WAL registry with hypotheses, runs and artifacts tables; `register_hypothesis`, `record_run` (hashes artifacts, creates `rcpt-<16 hex>` receipt id), `verify_artifacts` (re-hash and report sha256 mismatches), `list_runs`. Enforces matched-condition comparisons.
- `wingnut_formal/` (Lean 4.37 `bv_decide` kernel layer, `trust_gate.py` axiom auditor that bans `axiom`, `opaque`, `native_decide`, `ofReduceBool`, `extern`, runs `#print axioms`; Amaranth plus Yosys k-induction layer with a mutant "non-vacuity canary"). `capsules/` and `formal_capsules/` (CAP-001 to CAP-006), `tests/` (including `test_holdout_gate.py`, `test_wingnut_formal_seed.py`).
- `docs/ai-research-methodology.md`: Generate, Critique, Implement, Verify with independent models; mandatory prior-art diff table ("if the delta reduces to textbook design it is an engineering baseline, not a research discovery"); mandatory negative controls that must fail if the test is hollow; held-out calibration versus evaluation seeds; claims classified by tier. Its outcome vocabulary is close to our adversarial_log outcome (passed, failed, inconclusive).
- Wingnut has no domain for biology and no `claim` object; it is hardware-experiment specific. Verified-this-session: files and field lists above were read directly. Not run: its tests, registry, Lean or yosys (memory).
- Note from memory: CAP-005 champion 126 does not reproduce (119); native yosys is needed. Treat any Wingnut tool depending on yosys as unavailable until installed.

### Reusable pieces for the ledger
1. Negative-controls-must-fail pattern, mapped to `adversarial_log` check_type `blind_control` with explicit `expected_failure_detected`.
2. Evidence-tier hierarchy idea (software model is never hardware truth), mapped to a biology tier ladder (literature, in-silico reanalysis, independent-dataset reproduction, wet lab) and a math ladder (literature, numeric, kernel-verified).
3. Artifact re-hash (`verify_artifacts`) for ledger integrity.
4. Receipt id = hash of stable content, same pattern as Cairn's `event_id`.
5. Trust gate for Lean (axiom allow-list) as an independent second implementation to compare with `CalcAudit.lean`.

## 4. Suggested composition (for the Discovery Lab build order)
1. Own schema: `proposals/conjecture-record.schema.json` (already in this repo). Add a `record_hash` and `prev_hash` or a per-file sha256 so append-only is checkable, a `supersedes` link (Cairn style) instead of in-place status edits, and a `domain` field.
2. Storage: one JSON file per record version under `ledger/<domain>/`, committed to git, with a rebuildable SQLite index keyed on `status` and `ref_id` (pattern from `staterepo.py` plus `store.py`; Calc registry shows how to use CHECK constraints for the enums).
3. Smoke test: one scout and one critic on a tiny slice; assert that records with outcomes `failed` and `inconclusive` still append, which Cairn's contract already phrases as "failure is never OK".
4. Promotion function per domain: math uses the `cert-receipt/v1` fields (KERNEL_VERIFIED, zero_sorry) plus `lean-check`; biology uses independent-dataset reproduction plus `limitations` and `next_test`, with the Claude Conjectures rule that human judgment is the gate for anything labelled beyond candidate.
5. Do not take runtime dependencies on private repos (Calc_Theory) or on unrolled-out Cairn services.
