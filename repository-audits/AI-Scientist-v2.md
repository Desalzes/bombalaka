# AI-Scientist-v2

## Upstream URL
https://github.com/SakanaAI/AI-Scientist-v2

## Commit inspected and clone date
e248f3b4cc49bf583d675087da232282754b1bdc (main, 2026-12-09 merge of PR #139 chktex shell-injection fix). Shallow clone 2026-12-17.

## Primary purpose
Template-free successor to v1: agentic best-first tree search (BFTS) over experiment code with a parallel agent manager, VLM review of figures, and manuscript writing (workshop-level papers, including one accepted at an ICLR workshop per the authors).

## Scientific domain
Machine learning research (generalised, no human templates).

## Languages
Python (about 12.9k lines under `ai_scientist/`), LaTeX templates.

## License (from the file) and restrictions
Same text as v1: `diff -q LICENSE ../AI-Scientist/LICENSE` printed no difference. The AI Scientist Source Code License v1.0 (custom, disclosure clause 3.2(e), flow-down 3.3). README repeats the licence statement.

## Development activity
Created 2025-04-08; last push 2026-12-09; 7,647 stars, 82 open issues, 9 contributors.

## Architecture
- `launch_scientist_bfts.py`, `bfts_config.yaml` (4 parallel workers, per-stage iteration caps, exec timeout 3600 s).
- `ai_scientist/perform_ideation_temp_free.py` (ideas as JSON from a Markdown topic brief), `ai_scientist/treesearch/` : `agent_manager.py` (1221 lines, 4 stages), `parallel_agent.py` (2368 lines), `journal.py` (`Node` dataclass with `is_buggy`, `is_buggy_plots`, metric, parent link; `Journal.good_nodes`, `get_best_node`), `interpreter.py` (runs generated code), `log_summarization.py`, `journal2report.py`.
- `perform_writeup.py`, `perform_icbinb_writeup.py`, `perform_llm_review.py`, `perform_vlm_review.py` (figure review).
- Node-level record keeping is the interesting part: buggy nodes stay in the journal, so failed attempts are retained inside a run.

## Dependencies
`requirements.txt`: anthropic, openai, boto3/botocore, transformers, datasets, wandb, matplotlib, pymupdf4llm, python-igraph, omegaconf, jsonschema, and others; torch is installed separately per README. No aider dependency (own agent code). LaTeX toolchain for papers.

## Hardware requirements
GPU recommended; README warns the codebase executes LLM-written code and must run in a sandbox (Docker).

## Dataset requirements
Whatever the generated experiment downloads.

## Install complexity
High (conda, LaTeX, poppler, API keys, sandbox).

## Tests and reproducibility
No tests directory. Nothing run beyond reading code; no key-free entry point (all entry points start with LLM calls). Reproducibility depends on the model and on stochastic tree search.

## Integration opportunities for Discovery Lab
- Reference for a journaled search tree (`journal.py` node/edge model) as a pattern for experiment lineage.
- Ideation prompt and VLM figure-review prompts as ideas.

## Limitations
- Same licence encumbrance as v1.
- No tests, and the executor (`treesearch/interpreter.py`) runs arbitrary model-written code with host rights.
- Evidence of correctness is LLM review plus a metric on a buggy/not-buggy flag; no independent re-execution or cross-model verification step in the repo.
- Journal is per run (`logs/` and `workspaces/`), no persistent hypothesis registry or cross-run negative-result store.

## Recommendation
Study only.

## Classification
Research reference
