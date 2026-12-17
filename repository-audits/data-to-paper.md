# data-to-paper

## Upstream URL
https://github.com/Technion-Kishony-lab/data-to-paper

## Commit inspected and clone date
81df14c4b9600466e645c3b2b336cc54daa3df3a (main, 2025-07-19). Shallow clone 2026-12-17.

## Primary purpose
Guided pipeline from a raw dataset to a manuscript: data exploration, literature search, hypothesis/analysis planning, LLM-written analysis code, results interpretation and a LaTeX paper, with "data-chaining": numbers in the text are hyperlinked back to the code lines and outputs that produced them, plus human copilot GUI.

## Scientific domain
Domain-agnostic statistical analysis of tabular data (examples: diabetes health indicators, medical datasets, social science).

## Languages
Python (308 files; `src/data_to_paper`), LaTeX.

## License (from the file) and restrictions
MIT (`LICENSE`).

## Development activity
Created 2023-06-17; last push 2025-07-19 (about 17 months stale at inspection); 835 stars, 10 open issues, 7 contributors. Academic project accompanying a NEJM AI paper (doi 10.1056/AIoa2400555); maintenance is low.

## Architecture
- `src/data_to_paper/research_types/` (hypothesis_testing and scientific research flows), `base_steps/` (step runners with LLM conversation and automated checks), `run_gpt_code/` (executes LLM code with checks), `code_and_output_files/` (`referencable_text.py`, `ref_numeric_values.py`: tracks numeric values with hypertargets so each number in the paper maps to the code/output), `latex/` (compile and number-to-source linking), `conversation/` (conversation manager, replay, recorded responses), `interactive/` (PySide6 copilot app), `servers/` (OpenAI and literature APIs).
- Automated code checks (e.g. DataFrame validity, p-value presence) before accepting an analysis step.

## Dependencies
Hard pins from 2023: openai==0.27.8, numpy~=1.25.1, pandas==2.0.3, PySide6==6.5.2, PyMuPDF~=1.23.20, regex==2023.6.3, scipy, statsmodels, sklearn, etc. Python >=3.9 declared. The openai==0.27.8 pin means it cannot talk to the current OpenAI SDK without porting.

## Hardware requirements
CPU; LLM via OpenAI API.

## Dataset requirements
User-supplied tabular data; examples in docs.

## Install complexity
High on a modern Python (old pins, PySide6 GUI).

## Tests and reproducibility
61 test files (functional and integration with recorded conversation responses). In a cage (uv venv Python 3.11, `--no-deps` editable install plus current-version numpy/pandas/scipy/statsmodels/sklearn/etc. instead of the pins): `PYTHONPATH=src pytest tests/functional/utils tests/functional/base_products`: **168 passed (0.16 s)**. `tests/functional/run_gpt_code`, `research_types` and others failed to collect: `ModuleNotFoundError: No module named 'PySide6'` (not installed; GUI dependency). Full replay of a recorded run was not attempted.

## Integration opportunities for Discovery Lab
- The data-chaining concept (every numeric claim carries a pointer to producing code and output) is the closest existing implementation of provenance receipts; reimplement the idea (MIT licence allows code reuse with notice) for ledger entries rather than adopting the whole framework.
- Recorded-response replay of LLM conversations is a good deterministic-test pattern.

## Limitations
- README itself states the process is not error-proof and needs human vetting.
- Traceability shows where a number came from, not that the analysis is valid (p-hacking, multiple testing, inappropriate tests are only partly checked by prompts and automated checks).
- Stale pins, no recent activity, GUI coupling, OpenAI-only.
- No cross-run hypothesis tracking; each run is one project folder.

## Recommendation
Study (and port ideas). Fork only if we need the number-to-source linking in LaTeX; likely cheaper to reimplement the concept.

## Classification
Research reference
