# robin

## Upstream URL
https://github.com/Future-House/robin

## Commit inspected and clone date
4a5cce310f3bc7663a67117db88af43b84733ffe (main, 2026-04-21). Shallow clone 2026-12-17.

## Primary purpose
FutureHouse's Robin: multi-agent pipeline for therapeutic hypothesis generation: propose disease-relevant assays, run literature agents, generate therapeutic candidates, rank them with LLM pairwise "tournaments" and a Bradley-Terry fit, then analyse experimental data via Edison platform agents. Authors report a dry age-related macular degeneration repurposing hypothesis (arXiv 2505.13400); example output folders for dry AMD and glaucoma are checked in.

## Scientific domain
Biomedical, drug repurposing.

## Languages
Python (about 3.5k lines), Jupyter notebooks (`robin_demo.ipynb`, `robin_full.ipynb`, 8 disease example notebooks), checked-in outputs in `robin_output/` and `examples/example_outputs`.

## License (from the file) and restrictions
Apache-2.0 (`LICENSE`).

## Development activity
Last push 2026-04-21; 772 stars, 6 open issues, 4 contributors. Low maintenance cadence (about 8 months silent at inspection time); essentially a research release.

## Architecture
- `robin/assays.py` (`experimental_assay`): LLM proposes assays, searches literature through Edison agents, runs pairwise comparisons (`choix.ilsr_pairwise`, line 232), ranks.
- `robin/candidates.py` (`therapeutic_candidates`, 548 lines): generate candidates per assay, pairwise games, `choix.ilsr_pairwise(...)` ranking (line 469), saves `ranked_therapeutic_candidates_*.csv`.
- `robin/analyses.py` (`data_analysis`): sends data to Edison platform agents (platform-dependent, hosted).
- `robin/configuration.py` (`RobinConfiguration`), `prompts.py` (835 lines of prompt text), `multitrajectory_runner.py`, `utils.py`.
- Stateless between runs apart from output folders.

## Dependencies
anthropic, openai, fhaviary, fhlmi, edison-client, choix, pandas, pydantic. Hosted Edison platform required for literature agents and data analysis (paid credits).

## Hardware requirements
None locally.

## Dataset requirements
None bundled for the generation part; users supply experimental data for analysis.

## Install complexity
Low to install (`pip install -e .` in a Python 3.12 uv venv succeeded in the cage; `import robin` exposes `RobinConfiguration`, `data_analysis`, `experimental_assay`, `therapeutic_candidates`), but running anything needs `EDISON_API_KEY` and an LLM key. README says only hypothesis and experiment generation can run without Edison data analysis; literature agents still need Edison.

## Tests and reproducibility
No tests directory. Import check only (above). Example outputs are included for inspection, but reproducing them needs paid keys and the runs are stochastic.

## Integration opportunities for Discovery Lab
- Study the tournament design: LLM pairwise comparison plus Bradley-Terry (via `choix`) gives a ranking with a statistical model rather than an unexplained LLM-picked order. We could add this for candidate prioritisation (explicitly as triage, not as verification).
- Structure of "assay then candidate then experiment" mirrors a hypothesis-to-test loop.

## Limitations
- Tied to the Edison hosted platform for the evidence step (not open); core claims rely on a wet-lab follow-up that is not reproducible from the repo.
- Ranking is LLM preference, not evidence; no verification that cited literature supports the claim.
- No tests, no ledger of rejected candidates (only CSV/outputs per run), no cross-run state.

## Recommendation
Study only (ranking pattern, prompt structure).

## Classification
Research reference
