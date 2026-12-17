# VeriLoop (audit)

- **Upstream:** https://github.com/shangliy/VeriLoop (paper: arXiv 2611.38363, "VeriLoop: Deterministic Evidence Gates and Path-Isolated Cross-Model Auditing for Autonomous ...")
- **Commit inspected:** b28232e (last commit 2026-12-17), shallow clone 2026-12-17
- **License:** MIT (LICENSE file). Repo has 0 stars at inspection; it is the paper's code release.
- **Classification:** Research reference (closest prior art to the Discovery Lab ledger). Also a possible direct integration candidate for its gate code.
- **Inspection depth:** shallow. I read KERNEL.md and the file layout, and grepped the claim-state vocabulary. I ran no tests (machine memory was critical at the time).

## What it is

A governance harness for autonomous LLM research agents (ML experiments, built on the ARIS skill set for Claude Code, Codex and others). The paper describes a stdlib-only deterministic core: a claims ledger, signed numerical provenance, Python AST gates, and binding of logged numbers to the LaTeX report. Read-only cross-model auditing sits on top, and a frozen SHA-256 benchmark of sixteen workspaces is used for evaluation.

## Code seen

- `veriloop`: a single executable Python script (CLI: `gate`, `export-manifest`).
- `tools/evidence_ledger.py`, `tools/verifiable_gate.py`, `tools/evidence_binding.py`, `tools/evidence_check.py`, `tools/research_wiki.py`.
- `skills/research-loop/scripts/claims.py`: claim states found in code are `proposed`, `supported`, `unsupported`, `refuted`, `killed` and `waived`.
- `hooks/veriloop_write_guard.py`: a write guard hook for agent sessions.
- `tests/`: 84 entries, including `tests/verifiable/test_milestone_dual_audit.py`.

## Its own stated trust limits (KERNEL.md)

- The shipped workflow is **T0, local**: digest comparison, ledger-transition checks and frozen replays. It says "The same user can replace the inputs and reports."
- **T1** (isolated execution with signed receipts) and **T2** (independent replay by a separate runner and credentials) are marked **proposed**.
- A mechanical pass does not promote a claim. A verified export needs a supported, unwaived claim plus matching hashes.

## What this means for Discovery Lab

- A per-project claim ledger with deterministic gates and a second-model audit is **already published**. Discovery Lab must not present that idea as new.
- What VeriLoop does not cover: a ledger **shared across many contributors and runs** (it is per workspace), **domain gates** (a Lean kernel check, or reproduction on an independent biological dataset), and the T2 independent replay that it leaves as proposed.
- Reuse: study `claims.py` state transitions and `evidence_binding.py` before writing our own. Check whether its gate can run as a library on our records. An upstream contribution could be a T2 replay runner, if the maintainer wants one.

## Not checked

- Tests not run. Python version requirements not checked. Paper results (for example "71.4% of defective workspaces blocked") not reproduced.
