# AI-Scientist (v1)

## Upstream URL
https://github.com/SakanaAI/AI-Scientist

## Commit inspected and clone date
22eb79b747d6df6cef821d495b5e99996c9771ee (main, 2026-12-09 merge of PR #258 "fix chktex shell injection"). Shallow clone 2026-12-17.

## Primary purpose
Template-driven end-to-end automated ML research: generate ideas, check novelty against Semantic Scholar, have an aider coding agent modify a template `experiment.py`, run up to 5 runs, write a LaTeX paper, then produce an LLM review score.

## Scientific domain
Machine learning only (templates: nanoGPT, 2d_diffusion, grokking, seir, mobilenetV3, MACE, earthquake-prediction, probes, sketch_rnn, tensorf).

## Languages
Python (core package about 2k lines; templates much larger), LaTeX.

## License (from the file) and restrictions
"The AI Scientist Source Code License" v1.0, Dec 2025, a custom Responsible-AI-style license (GitHub reports NOASSERTION; not OSI-approved). Grants copy/derivative/distribution rights but Section 3.2 forbids certain uses, including Section 3.2(e): you must prominently disclose machine generation for any manuscript, paper or technical report generated or disseminated, and Section 3.3 requires these restrictions to be passed down in any legal agreement governing derivatives. Termination clause allows the licensor to demand destruction of copies. Incompatible with simply relicensing code as Apache-2.0.

## Development activity
Created 2024-08-12; last push 2026-12-09; 15,151 stars, 124 open issues, 22 contributors. Maintained mainly by security fixes recently (shell-injection patches); research energy moved to v2.

## Architecture
- `launch_scientist.py` orchestrates per idea: `ai_scientist/generate_ideas.py` (`generate_ideas`, `check_idea_novelty`, writes `ideas.json`), `perform_experiments.py` (`run_experiment` runs `python experiment.py --out_dir=run_i` via `subprocess` with 7200 s timeout, feeds stderr back to aider; `MAX_RUNS=5`, `MAX_ITERS=4`), `perform_writeup.py` (LaTeX, citation search), `perform_review.py` (ensemble LLM reviewer, 1-10 score, "Accept/Reject").
- `ai_scientist/llm.py`: multi-provider client (OpenAI, Anthropic, Gemini, DeepSeek, Bedrock).
- `review_iclr_bench/`: reviewer evaluation against ICLR decisions.
- State is files in a results folder per idea; no database.

## Dependencies
aider-chat, openai, anthropic, google-generativeai, torch, transformers, datasets, wandb, matplotlib, pypdf, pymupdf4llm; LaTeX toolchain (pdflatex, chktex) required for papers.

## Hardware requirements
NVIDIA GPU needed for the ML templates; Linux. Paper authors used multiple GPUs; the README targets "nanoGPT_lite" for small tests.

## Dataset requirements
Template-specific (e.g. Shakespeare, enwik8, text8 downloaded by `prepare.py`).

## Install complexity
Medium to high (torch, LaTeX, API keys, optional S2 key).

## Tests and reproducibility
One test file (`tests/test_utils.py`, 5 tests). `python3 -m unittest tests.test_utils` in a cage: **5 tests OK** (idea-name validation and chktex wrapper). Did not run `launch_scientist.py` (needs paid LLM keys and GPU templates). README states the authors' success rate depends on model and template and recommends Claude Sonnet 3.5; the reviewer is best on GPT-4o ("positivity bias" otherwise).

## Integration opportunities for Discovery Lab
- Study only: the idea novelty loop (LLM drafts S2 queries for up to 10 rounds) and the ensemble-reviewer prompts are reference designs.
- Cautionary reference for LLM-written code executing without a sandbox (README says to use Docker).

## Limitations
- License encumbrance (disclosure clause, flow-down) makes reuse in an Apache-2.0 project non-trivial.
- Validation is weak by design: the "review" is an LLM scoring an LLM's paper; novelty is a keyword-driven literature check; experiment correctness depends on the coding agent. Independent evaluations (outside this repo) reported fabricated or flawed results in some outputs, but I did not verify those here.
- Results are per-idea files with no cross-run hypothesis registry; failed ideas are discarded rather than recorded as negative results (`ideas.json` keeps a `novel` flag only).
- Executes LLM-generated code via `subprocess` with host privileges (no built-in sandbox).
- Narrow domain: ML experiments on tiny templates.

## Recommendation
Study only. Do not copy code because of the license.

## Classification
Research reference
