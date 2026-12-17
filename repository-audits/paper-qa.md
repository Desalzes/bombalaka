# paper-qa (PaperQA2)

## Upstream URL
https://github.com/Future-House/paper-qa

## Commit inspected and clone date
c692d0dfeac4a0296599f7fe21a253a58b7ac12a (main, commit dated 2026-10-25). Shallow clone 2026-12-17.

## Primary purpose
High-accuracy retrieval-augmented question answering over a local corpus of scientific PDFs/text: metadata lookup, chunking, embedding, evidence gathering with LLM re-ranking and summarisation, and a cited answer. Provides an agent (via aviary/ldp) that decides when to search papers, gather evidence, and answer.

## Scientific domain
General scientific literature; tuned on biomedicine (LitQA2 benchmark, WikiCrow, contradiction detection paper).

## Languages
Python (src about 11.7k lines), plus sub-packages for PDF readers (`packages/paper-qa-pypdf`, `-pymupdf`, `-docling`, `-nemotron`).

## License (from the file) and restrictions
Apache-2.0 (`LICENSE`, matches GitHub SPDX). No extra restrictions found. Compatible with Discovery Lab's Apache-2.0.

## Development activity
Created 2023-02-05; last push 2026-12-14; 9,790 stars, 170 open issues, 30 contributors. CalVer releases since Dec 2025. Maintained by FutureHouse / Edison staff; very active.

## Architecture
- `src/paperqa/docs.py` (`Docs`: add documents, `aget_evidence`, `aquery`), `core.py` (`map_fxn_summary` runs a summary LLM per chunk, returns a JSON `{summary, relevance_score}`; `llm_parse_json` is a long regex repair routine), `types.py` (`Doc`, `Text`, `Context` with `score` int, `PQASession`, `DocDetails` with `is_retracted`, citation counts).
- `src/paperqa/agents/`: `tools.py` (`PaperSearch`, `GatherEvidence`, `GenerateAnswer`, `Reset`, `Complete`, `ClinicalTrialsSearch`), `env.py` (aviary environment), `search.py` (tantivy full-text index with SQLite-backed manifest, saved to disk and reusable), `main.py`.
- `src/paperqa/clients/`: Crossref, Semantic Scholar, OpenAlex, Unpaywall, journal-quality, retraction lookup (Crossref Retraction Watch dataset).
- `src/paperqa/settings.py` (1267 lines): pydantic-settings config; bundled settings JSON in `src/paperqa/configs/` (`fast`, `wikicrow`, `contracrow`, `high_quality`...). "contracrow" is only a settings preset plus prompt that asks the LLM whether a claim is contradicted; no contradiction store.
- Persistence: the search index is on disk; `Docs` can be pickled (README "Can I save or load?"). Sessions are in-memory `PQASession` objects unless the caller saves them.

## Dependencies
fhaviary[llm], fhlmi, litellm, tantivy, pydantic, numpy, pybtex, tiktoken, httpx, paper-qa-pypdf. Optional heavy extras (docling, nemotron, sentence-transformers).

## Hardware requirements
CPU only by default; remote LLM and embedding APIs (OpenAI by default). Local embeddings optional via sentence-transformers.

## Dataset requirements
User-supplied PDFs; metadata fetched online. LitQA2 splits JSON included in `docs/`.

## Install complexity
Low to medium: `pip install paper-qa`; litellm pulls many transitive packages. Reproducing published numbers needs paid APIs.

## Tests and reproducibility
8 test files, about 170 test functions, VCR cassettes (47 files in `tests/cassettes`) for HTTP replay. In a cage with uv venv (Python 3.12) and `pip install -e .`: `import paperqa` works (version string 0.1.dev1 because shallow clone has no tags); `pqa --help` prints usage. `pytest -o addopts="" tests/test_utils.py tests/test_configs.py --record-mode=none`: **19 passed, 93 subtests passed** in 1 s. Failures: the default `addopts` needs `--typeguard-packages` (pytest plugin `typeguard` not in my minimal env, fixed by installing it); `tests/test_paperqa.py` could not be collected without `paperqa_docling` and `tests/test_model_config.py` without `ldp` (dev extras, docling pulls torch, so I did not install them). I did not run the live QA path (needs paid keys).

## Integration opportunities for Discovery Lab
- Direct dependency candidate for the "ask the corpus and return cited contexts" step: `Docs.aget_evidence` returns scored `Context` objects tied to `Doc` citations that a ledger could store as evidence rows.
- `clients/` (Crossref/OpenAlex/S2/retraction) are reusable metadata and retraction checks for provenance receipts.
- Tantivy index with manifest is a decent local literature cache.

## Limitations
- Answer faithfulness rests on LLM summarisation plus an LLM relevance score (0-10 int); there is no mechanical check that a quoted span exists in the source chunk and no entailment check. "Superhuman" claims come from the authors' papers, not from anything in the repo's tests.
- No hypothesis object at all: it answers questions, it does not generate or track claims. No negative-result or contradiction ledger; `contracrow` is a prompt preset.
- Session state is not durable by default; multi-run accumulation is up to the caller.
- Single-vendor-per-call (litellm routes to any model, but it does not cross-check answers between models).
- Heavy transitive dependency tree; litellm had a compromised release (pinned out in `pyproject.toml`), a supply-chain flag.

## Recommendation
Use as a library (optional dependency) for literature evidence retrieval and citation metadata; contribute upstream if we add provenance fields. Do not fork.

## Classification
Foundational infrastructure
