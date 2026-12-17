# openevolve

## Upstream URL
https://github.com/codelion/openevolve

## Commit inspected and clone date
3bbae63ca87276e072eef475fbd13a38d9cc3ae0 (main, 2026-12-16). Shallow clone 2026-12-17.

## Primary purpose
Open-source AlphaEvolve-style evolutionary coding agent: an LLM ensemble proposes diffs to a program, a user-supplied evaluator scores it, and a MAP-Elites plus island database keeps and resamples the best programs.

## Scientific domain
Domain-agnostic optimisation of code against a numeric evaluator; examples include circle packing, symbolic regression, signal processing, kernel optimisation, math problems (`examples/alphaevolve_math_problems`).

## Languages
Python (core about 15.5k lines), example projects in Python and Rust.

## License (from the file) and restrictions
Apache-2.0 (`LICENSE`). Same license as Discovery Lab; no restrictions found.

## Development activity
Created 2025-05-15; last push 2026-12-16; 8,050 stars, 106 open issues, 30 contributors. Active, community-driven (single maintainer plus many contributors).

## Architecture
- `openevolve/controller.py` (751 lines; `OpenEvolve` class) runs the loop; `process_parallel.py` (1655 lines) worker pool; `database.py` (3019 lines): `Program` dataclass (id, code, parent_id, generation, metrics dict, artifacts, embedding, prompts, metadata) and `ProgramDatabase` (MAP-Elites feature grid plus islands, best-program tracking, checkpoint save/load); `evaluator.py` (1127 lines; sandbox-less subprocess evaluation with timeout, cascade stages, artifact capture); `prompt/sampler.py` builds prompts from parent plus top and diverse programs; `llm/` (OpenAI-compatible, `claude_code.py`, `codex_app_server.py`, `copilot_cli.py`, `ensemble.py`); `evolution_trace.py` (JSONL traces of state, action and reward, for RL); `compat/alphaevolve*.py` (bundle import/export for AlphaEvolve-format experiments); `coevolution.py`; `cli.py` (`openevolve-run`).
- Evaluation is ground truth: programs are scored by executable code, which is the only component in this category with a real verifier.

## Dependencies
openai, pyyaml, numpy, tqdm, flask (visualizer), dacite, cloudpickle. Light.

## Hardware requirements
CPU for the framework; model calls via API or a local OpenAI-compatible server (e.g. Ollama/vLLM) that we would provide ourselves. The user's evaluator decides the compute.

## Dataset requirements
None; per-example.

## Install complexity
Low: `pip install -e .`.

## Tests and reproducibility
152 test files under `tests/`. In a cage (uv venv, Python 3.12, `pip install -e . pytest`): `openevolve-run --help` works; `pytest tests/test_checkpoint_resume.py test_artifacts.py test_boolean_metrics.py test_code_utils.py test_coevolution.py`: **127 passed, 55 subtests passed (7.9 s)**; `pytest tests/test_database.py test_evaluator_timeout.py test_alphaevolve_bundle.py`: **56 passed, 24 subtests passed (42 s)**. No LLM calls required. Not run: end-to-end evolution (needs an LLM endpoint). Reproducibility: `random_seed` config exists, but LLM output is non-deterministic.

## Integration opportunities for Discovery Lab
- Direct reuse (Apache-2.0) for computational conjectures with an executable verifier: evolve constructions/counterexample searchers whose score is machine-checked (the calc_theory domain, math constructions, bounds).
- `Program` record plus checkpoints plus JSONL trace is a ready append-only lineage format to pattern a ledger on.
- AlphaEvolve bundle compat might let us exchange problems with other tools.

## Limitations
- Only as good as the evaluator: reward hacking of weak evaluators is a known risk (the repo has `test_example_evaluator_integrity.py` and `*_evaluator_*` tests addressing specific examples, but no general guard).
- Evolves code toward a metric; it has no concept of a hypothesis, evidence, or a negative result as a first-class record (failed programs stay in the DB as low-scoring entries and artifacts, not as claims).
- Evaluator runs as an ordinary subprocess; no sandboxing of model-written code.
- Biology/literature work is out of scope entirely.
- Database module is a 3k-line single file, hard to extend safely.

## Recommendation
Use (as an optional engine) for the formal/computational track; contribute upstream if needed. Do not fork.

## Classification
Direct integration candidate
