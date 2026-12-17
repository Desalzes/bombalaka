# Audit: COBRApy

## Upstream URL
https://github.com/opencobra/cobrapy

## Commit inspected and clone date
- Commit `327e9b6a744db452862b70f848e7818dca22641d`, branch `devel`, commit date 2026-11-12.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/cobrapy`.

## Primary purpose (plain words)
Models of the whole chemical network inside a cell (metabolism), as a table of reactions and chemicals. COBRApy runs flux balance analysis: given which nutrients are available, it finds the speeds of all reactions that let the cell grow fastest, which tells you what a microbe can eat, make, or survive without. It can simulate knocking out genes, find essential genes, and fill gaps in incomplete models.

## Scientific domain
Systems biology, microbial metabolism (constraint-based metabolic modelling).

## Languages
Python.

## License and restrictions
`LICENSE` is the GNU GPL v2 text; `setup.cfg` and `pyproject` metadata declare `LGPL-2.0-or-later OR GPL-2.0-or-later` (the README badge says LGPL). The file and metadata disagree slightly. This is copyleft: importing it as a library from an Apache-2.0 project is generally acceptable under the LGPL option, but copying its code into Discovery Lab would carry LGPL/GPL obligations. Have someone with license knowledge confirm before linking in a distributed product.

## Development activity
Pushed 2026-11-12, about 600 stars, 107 open issues. Maintained, moderate pace. "Good first issue" items are old (#923 from 2020, #838 from 2019, #617 documentation contribution from 2018), so triage is needed before contributing.

## Architecture
`src/cobra/`: `core/` (Model, Reaction, Metabolite, Gene, Group), `flux_analysis/` (FBA variants: `parsimonious.py`, `variability.py`, `deletion.py`, `gapfilling.py`, `moma.py`, `loopless.py`, `fastcc.py`, `phenotype_phase_plane.py`), `io/` (SBML, JSON, YAML, MATLAB), `medium/`, `sampling/`, `manipulation/`, `summary/`. Optimisation uses the `optlang` library with solvers (GLPK, optionally CPLEX or Gurobi).

## Dependencies
optlang, swiglpk, pandas, numpy, sympy, pydantic, rich, depinfo, ruamel.yaml, and others (installed automatically).

## Hardware requirements
CPU only, light: a bacterial genome-scale model has a few thousand reactions and solves in milliseconds to seconds. Community or large models and sampling need more but fit in 32 GB. No GPU. No reference databases required; models come from BiGG or BioModels (downloaded, small files).

## Dataset requirements
A metabolic model (SBML). A bundled `textbook` (E. coli core) model is available offline through `cobra.io.load_model("textbook")`. Real work uses curated models (BiGG, AGORA2 gut-microbe models) or draft models from tools such as CarveMe (separate projects).

## Install complexity
Low. `uv pip install <path>` into a venv worked after pinning a version (`SETUPTOOLS_SCM_PRETEND_VERSION=0.31.0`, since the shallow clone has no tags), about a minute.

## Tests and reproducibility
Commands run in the cage:
- Demo script (`python -I cb_demo.py`): loaded `e_coli_core` (95 reactions, 72 metabolites); `model.optimize()` gave growth rate 0.8739 (the well-known textbook value, about 0.874 per hour); `single_gene_deletion` returned a 137-row table with 5 lethal genes.
- `pytest tests/test_flux_analysis/test_deletion.py tests/test_core/test_model.py -q --benchmark-disable`: first run FAILED at collection with `NameError: name 'BenchmarkFixture' is not defined` until `pytest-benchmark` and `pytest-cov` were installed (undeclared test dependencies in the plain pytest path); then `73 passed, 8 skipped` in 8.8 s.

## Integration opportunities for Discovery Lab
- Systems biology module with exact, checkable answers (growth rate, essential genes), good for verifying "this organism could/could not do X" claims.
- Bridge from metagenomics: metagenome-assembled genomes become draft metabolic models, then community interaction questions (cross-feeding) can be tested in silico.
- A fast, deterministic test bed for Discovery Lab's candidate/critic loop.

## Limitations
Model quality limits everything (gaps, wrong biomass equations); GPL/LGPL ambiguity; draft-model generation is outside this repo.

## Recommendation
Use (as a pip dependency, not vendored); contribute upstream through docs or tests after checking issue triage.

## Classification
Direct integration candidate
