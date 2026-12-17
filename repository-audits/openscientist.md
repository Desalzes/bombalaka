# openscientist

## Upstream URL
https://github.com/openscientist-io/openscientist

## Commit inspected and clone date
8eeb900db768064830b0f25bc1d8a159559eacd3 (main, 2026-12-16 13:04 -0500). Shallow clone 2026-12-17. (Found via `gh search repos "AI co-scientist"`; not in the original brief.)

## Primary purpose
Self-hostable web platform where an agent (Claude Agent SDK or Codex backend) iterates on a research question over user data: plans, runs analyses in a container, searches PubMed, records hypotheses and findings in a database, writes a report. README cites a Nature Medicine paper (s41591-026-04808-6) and a Berkeley Lab data lakehouse integration.

## Scientific domain
Data-driven science, with domain skills for genomics, metabolomics, structural biology (Phenix), and general data science.

## Languages
Python (about 158k lines including generated and webapp code), NiceGUI web UI, SQL migrations (Alembic), Dockerfiles, Markdown skills.

## License (from the file) and restrictions
Apache-2.0 (`LICENSE`). Note the README only says "See LICENSE"; no additional restrictions found. Some domain dependencies (Phenix) carry their own terms.

## Development activity
Created 2025-11-15; last push 2026-12-17 (the day of inspection); 196 stars, 113 open issues, 8 contributors. Very active, institutional backing.

## Architecture
- Services: web app (`src/openscientist`), executor (`src/openscientist_executor`), launcher (`src/openscientist_launcher`), MCP tool server (`src/openscientist_tools`: `knowledge.py`, `pubmed.py`, `code_exec.py`, `document.py`), PostgreSQL via SQLAlchemy/Alembic, Docker containers per job (`container_manager.py`, `exec_broker.py`, LLM proxy with metering and air-gap option).
- Data model: `database/models/hypothesis.py` (`Hypothesis`: job_id, iteration, text, status active/tested/disproved/merged/spawned, confidence, priority, rationale, test_strategy, supporting_evidence JSONB), `finding.py`, `finding_hypothesis.py` (link table), `literature.py`, `analysis_log.py`.
- `knowledge_state.py`: in-memory structure persisted to DB; hypotheses are dicts with status pending/testing/supported/rejected, `result`, `spawned_hypotheses`; `add_finding` validates citations; `validate_citation` returns `verified`, `verified_normalized`, `mismatch` or `unchecked` by comparing the quoted snippet to the stored PubMed abstract.
- `skills/workflow/` Markdown skills: `null-first` (show the pattern does not appear in null data before reporting), `hypothesis-generation`, `prioritization`, `result-interpretation`, `stopping-criteria`, `report-rules`.
- `orchestrator/` (iteration, discovery, report, provenance: provenance here means stamping software versions into the job record, not evidence provenance).

## Dependencies
Heavy: nicegui, sqlalchemy+asyncpg, docker SDK, claude-agent-sdk, openai-codex, weasyprint, boto3, google-cloud-bigquery, azure-identity, mcp, linkml-store[dremio], and more. Needs Docker and PostgreSQL.

## Hardware requirements
Docker host; GPU not required. Model inference is remote via providers (Anthropic, OpenAI, Bedrock, Vertex, Azure).

## Dataset requirements
User data; optional local PubMed mirror ingest (`pubmed_mirror/`, large).

## Install complexity
High: `uv run openscientist` runs a setup wizard that builds a Docker stack at localhost:8080 and needs provider credentials.

## Tests and reproducibility
303 test files. Full suite not run: `tests/conftest.py` imports `testcontainers.postgres`, i.e. requires Docker plus Postgres containers (not available here under memory limits). Instead I ran a targeted check with a minimal uv venv (Python 3.12; sqlalchemy, asyncpg, pydantic-settings, pandas, numpy, pytest, pyyaml, httpx) via `PYTHONPATH=src python -c` against `KnowledgeState`: new hypothesis got status `pending`; `validate_citation` returned `verified` for a snippet contained in the stored abstract, `mismatch` for a snippet not in it, and `unchecked` for an unknown PMID. First attempt failed with `TypeError: add_literature() got an unexpected keyword argument 'authors'` (my call used the wrong signature, corrected to `add_literature(pmid, title, abstract)`).

## Integration opportunities for Discovery Lab
- Best available reference for a hypothesis/finding schema with a lifecycle (active, tested, disproved, merged, spawned) and a link table to findings; adapt as our ledger design (Apache-2.0).
- Citation snippet validation against stored abstract is a small, mechanical verification we can port or call.
- The workflow skills (`null-first`, `stopping-criteria`) are reusable policy text.
- MCP tool server pattern (knowledge tools exposed over MCP) to give any agent ledger access.

## Limitations
- Hypotheses and findings are scoped to a single `job_id` (`Hypothesis.job_id` foreign key with `ondelete=CASCADE`): deleting a job deletes its hypotheses; no cross-job registry, no global dedupe or "already refuted elsewhere" check.
- Status vocabularies differ between code layers (DB model comments: active/tested/disproved/merged/spawned; `knowledge_state.py`: pending/testing/supported/rejected; prompt: supported/refuted/partially_supported/inconclusive), a consistency risk.
- Single-model agent loop: the same agent proposes, tests and judges; no second-model cross-check of findings.
- Verification of claims is statistical (p_value, effect_size recorded by the agent) and prompt-enforced (null-first); nothing independently re-runs analyses.
- Large, deployment-heavy stack; web-app focused, not a library. Provenance is software versions, not data lineage.

## Recommendation
Study closely and borrow the schema and citation validator; contribute upstream if we add negative-result and cross-run features. Do not adopt the platform as a dependency.

## Classification
Research reference
