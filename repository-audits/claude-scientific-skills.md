# claude-scientific-skills (now K-Dense-AI/scientific-agent-skills)

## Upstream URL
https://github.com/K-Dense-AI/claude-scientific-skills (GitHub redirects; README and plugin.json now name `K-Dense-AI/scientific-agent-skills`)

## Commit inspected and clone date
157fc7be3a4b6784821be0b58fa19d69b26990e0 (main, 2026-12-14). Shallow clone 2026-12-17 (the clone is 287 MB because of bundled assets and images).

## Primary purpose
A library of 177 "Agent Skills" (SKILL.md files plus scripts, references and assets) that teach a coding agent how to use scientific libraries, databases and research workflows (bioinformatics, cheminformatics, clinical, physics, writing, etc.). Not an agent itself.

## Scientific domain
Broad: biology, chemistry, medicine, materials, physics, geospatial, ML, scientific communication, research methodology.

## Languages
Markdown skills; Python helper scripts (771 .py files, mostly under `skills/*/scripts` and `tests/`); a few TOML/JSON.

## License (from the file) and restrictions
MIT (`LICENSE.md`, Copyright 2025 K-Dense Inc.). Each skill also declares `license: MIT` in frontmatter, but individual skills describe third-party tools whose own licenses differ (e.g. commercial or non-commercial databases and APIs). `docs/security-report.md` notes upstream scanner findings.

## Development activity
Last push 2026-12-14, 60,844 stars, 111 open issues, 30 contributors, version 2.72.0. Extremely active, high attention, vendor-backed (K-Dense Inc.). Paper: arXiv 2609.00065.

## Architecture
- `skills/<name>/SKILL.md` (frontmatter: name, description, license, compatibility, metadata) with `scripts/`, `assets/`, `references/`. 177 skills.
- Research-method skills relevant to us: `skills/hypothesis-generation` (SKILL.md 290 lines; scripts `validate_hypothesis_schema.py` (1078 lines), `audit_evidence_ledger.py`, `check_falsification_controls.py`, `lint_causal_claims.py`, `validate_prediction_matrix.py`, `check_operationalization.py`, `generate_preregistration_scaffold.py`; templates for hypothesis record JSON, evidence ledger CSV, rival matrix, search boundary). Also `hypogenic`, `scientific-brainstorming`, `scientific-critical-thinking`, `peer-review`, `scholar-evaluation`, `literature-review`, `statistical-analysis`, `uncertainty-and-units`.
- `plugin.json` makes the repo an Agent Plugins package; `tests/` has one suite per skill plus `tests/_contract` (structure checks), `tests/_meta` (repo-wide guard), and `tests/run_all.py` (one pytest process per skill, optional `--isolated` uv env per skill from `tests/skill-requirements.toml`).
- `scan_skills.py` and `docs/security-report.md`: automated security scan of skills (cisco-ai-skill-scanner; 177 scanned, 32 critical findings, 159 deemed safe).

## Dependencies
Per skill. The method skills (hypothesis-generation) are Python standard library only and local-only (no network). Domain skills pull dozens of third-party packages (scanpy, rdkit, qiskit...), isolated per skill.

## Hardware requirements
None for the method skills. Some domain skills assume GPUs or large data, but those are opt-in.

## Dataset requirements
None bundled for method skills (synthetic example records). Domain skills reference external databases.

## Install complexity
Trivial to copy a skill directory into `.claude/skills`; full repo is large (287 MB).

## Tests and reproducibility
Ran in a cage with a uv venv (Python 3.12) plus pytest: `python tests/run_all.py hypothesis-generation hypogenic scientific-brainstorming`: **3 passed, 0 failed** (scientific-brainstorming suite showed 19 passed; the other two suites ran quietly). Ran `python3 skills/hypothesis-generation/scripts/validate_hypothesis_schema.py assets/hypothesis_record_template.json`: valid, emitted JSON counts (2 hypotheses, 2 null hypotheses, 3 operationalizations...). Note: invoking with `python3 -I` fails (`No module named '_common'`) because scripts rely on their own directory being on sys.path; plain `python3 script.py` works.

## Integration opportunities for Discovery Lab
- Highest value: the `hypothesis-generation` record schema and validators (hypothesis, rival hypothesis, prediction, falsification control, evidence ledger, search boundary, status vocabulary). Directly usable as a starting hypothesis-record schema for a Discovery Lab ledger (MIT, compatible with Apache-2.0 with attribution).
- Its "never automatically score, rank, accept or reject hypotheses" rule and "a search establishes what was searched, not absence" wording are good policy text to adopt.
- Skills can be shipped as Claude Code skills in Discovery Lab itself.
- `tests/_contract` pattern for validating skill structure.

## Limitations
- It is instructions plus helper scripts, not a system: nothing here runs an experiment, executes a literature search by itself, or persists state across runs (the ledger is a CSV template the agent is told to fill).
- Validators check structure and wording (schema, causal-language lint, required fields); they cannot tell whether a hypothesis is true or whether a cited source supports it. "Verification" is formal completeness, not scientific verification.
- Quality is uneven across 177 skills; many wrap third-party tools without independent validation. The repo's own security report lists 32 critical findings (mostly "skill can run shell or exfiltrate" patterns).
- Star count reflects marketing reach more than measured benefit; no benchmark of agent performance with and without skills inside the repo (a paper exists, not checked).

## Recommendation
Use selectively (copy or vendor the hypothesis-generation schema and validators with MIT notice); contribute upstream for ledger-related fields. Do not take the whole repo as a dependency.

## Classification
Direct integration candidate
