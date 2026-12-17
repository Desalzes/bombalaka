# hypothesis-forge

## Upstream URL
https://github.com/Niedharsan/hypothesis-forge

## Commit inspected and clone date
4d2415504a62e037fac12f974e1813a271fdb62e (main, 2026-09-07 "Clarify AI agent roles in scientific workflow"). Shallow clone 2026-12-17.

## Primary purpose
FastAPI app that runs a checkpointed 9-stage workflow (axes, subtopics, literature retrieval, synthesis, hypothesis generation, proximity clustering, reflection, evolution, ranking) with LLM "agents" to produce literature-grounded hypotheses. Loosely modelled on Google's AI co-scientist (generate, reflect, rank, evolve).

## Scientific domain
Domain-agnostic in intent; retrieval layer is biomedical-leaning (PubMed, EuropePMC, OpenAlex, Crossref, Semantic Scholar, optional PubTator).

## Languages
Python (about 9.5k lines in the top-level packages), static HTML/JS UI, Markdown prompts under `prompts/v31/` (27 prompt files).

## License (from the file) and restrictions
No LICENSE file in the repository and no license declared on GitHub (API returns empty). The README does not state a license. Legally this means all rights reserved: it cannot be copied, forked into Apache-2.0 code or redistributed without the author's written permission. README describes it as "local-first research/portfolio software".

## Development activity
Created 2026-09-04, last push 2026-09-07 (3 days of history, single commit visible in a shallow clone). 0 stars, 1 open issue, 3 contributors. Effectively a one-person portfolio project, no maintenance track record.

## Architecture
- `app/main.py`, `app/orchestrator.py` (495 lines): FastAPI endpoints `POST /runs`, `/runs/{id}/stage`, `/selection`, `/focus-seed`, `GET /artifacts`. Stage order is hard-coded (`_STAGE_ORDER`, `app/models.py`). Each stage writes numbered JSON artifacts (e.g. `11_candidate_ranking.json`) under `data/runs/<run_id>/`.
- `agents/literature_agent.py` (1693 lines) is the bulk: query families, retrieval, synthesis. Other agents are thin wrappers that render a prompt and call `ask_llm_json` (e.g. `agents/reflection_agent.py`).
- `mcp_server/`, `mcp_client/`: in-process MCP server exposing five search tools (pubmed, europepmc, openalex, crossref, semantic scholar); verified by `tests/test_mcp_server.py`.
- `schemas/evidence_packet.py`, `paper_record.py`; `utils/evidence_memory.py` keeps a per-run paper memory with stable IDs (PMID > DOI > PMCID > OpenAlex).
- `llm/provider.py` wraps Gemini only (`llm/gemini_client.py`); `llm/mock_client.py` (536 lines) is a deterministic dry-run provider; global per-run LLM call budget enforced in `provider.py`.
- Ranking (`_run_candidate_ranking`) is a single LLM call, not a tournament; reflection output has a `supporting_evidence_ids_or_papers` field (prompt `reflection_supervisor_guided_batch.md`) but nothing in code checks those IDs against retrieved papers.

## Dependencies
google-genai, FastAPI, uvicorn, httpx, PyYAML, json-repair, requests, mcp>=2.1.1,<3, pytest. All light.

## Hardware requirements
None beyond CPU; no local models. Needs `GEMINI_API_KEY` for live runs.

## Dataset requirements
None; pulls abstracts and metadata from public literature APIs at run time.

## Install complexity
Low. venv + `pip install -r requirements.txt`.

## Tests and reproducibility
10 test files, 35 test functions. Ran in a cage (`systemd-run --user --scope -p MemoryMax=3G -p MemorySwapMax=0 nice -n 15`): venv via uv (Python 3.12), `pip install -r requirements.txt`, then `python -m pytest -q -x -p no:cacheprovider` in the repo: **35 passed in 5.46 s**. Tests use the mock LLM and fixture HTTP; no network or key needed. Generated hypotheses are not reproducible (live LLM, no seed handling or recorded fixtures for real runs).

## Integration opportunities for Discovery Lab
- Study the stage-checkpoint/select-save-reject UI model and the artifact-per-stage layout as a pattern for a human-gated pipeline.
- The MCP literature-tool layer is a reasonable template for provider-neutral search tools.
- Dry-run mock provider plus global call budget is a good testing pattern to copy (re-implement, since no license).

## Limitations
- No license: cannot be reused in code. Only ideas can be taken.
- Hypothesis vs evidence separation is by prompt convention only. A hypothesis card carries an LLM-written rationale and "supporting evidence" strings; there is no check that cited papers exist in the retrieved set, no claim-level entailment, no negative-result store.
- Rejected cards are retained in run state, but state is per run: no cross-run hypothesis registry, no dedupe against earlier runs.
- Single LLM vendor (Gemini), single-model critique (reflection and generation use the same model family), so no cross-model verification.
- Prior-art novelty is not checked beyond retrieved abstracts; README itself says outputs need scientific review.
- Very young and unproven; no evaluation or benchmark results are shipped.

## Recommendation
Study only (ideas for pipeline staging and MCP tool boundary). Do not fork or vendor until a license is added; could open an upstream issue asking for one.

## Classification
Research reference
