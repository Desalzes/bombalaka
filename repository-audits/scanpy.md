# Audit: Scanpy

## Upstream URL
https://github.com/scverse/scanpy

## Commit inspected and clone date
- Commit `ae75be718cf30d69d6a1cef0090098c28f53fb9c`, branch `main`, commit date 2026-12-17.
- Shallow clone on 2026-12-17 at `/home/desalzes/projects/bombalaka-sources/bio/scanpy`.

## Primary purpose (plain words)
The standard Python toolkit for analysing single-cell RNA-seq data: measurements of which genes are switched on in each of thousands to millions of individual cells. It filters bad cells, normalises counts, reduces the data to a few dimensions (PCA, UMAP), groups similar cells into clusters, and finds marker genes for each cluster.

## Scientific domain
Transcriptomics (single-cell), also spatial data through the wider scverse family.

## Languages
Python (numpy, scipy, numba).

## License and restrictions
`LICENSE` is BSD-3-Clause (GitHub API confirms). No restrictions beyond notice retention. Note: the repo contains an `AGENTS.md` with contributor rules for AI agents (test-writing and parameter conventions); treated as data and relevant only if we contribute code upstream.

## Development activity
Pushed 2026-12-17, about 2,650 stars, 404 open issues. Very active, backed by the scverse consortium. Approachable issues exist, for example #2157 (compute UMAP from a precomputed distance matrix) and #1829 (minimum cell cutoff in `sc.pl.dotplot`).

## Architecture
`src/scanpy/`: `preprocessing/` (filtering, normalisation, highly variable genes), `tools/` (PCA, neighbours, UMAP, Leiden/Louvain clustering, marker genes `rank_genes_groups`, PAGA, trajectory tools), `plotting/` (moved to a companion package `scanpy-v1-plotting` in the current dependency list), `get/`, `queries/`, `datasets/`, `external/` (wrappers for third-party methods such as harmony, scrublet), `experimental/`, `metrics/`. Data lives in an `AnnData` object (see the `anndata` package: a cells-by-genes matrix plus annotations). `tests/` has about 50 test modules plus bundled data.

## Dependencies
From `pyproject.toml`: anndata>=0.12.14, numpy>=2.2.5, scipy>=1.15, pandas>=2.3, numba>=0.61.2, scikit-learn>=1.6, umap-learn, pynndescent, networkx, h5py, zarr>=3.2, statsmodels, scanpy-v1-plotting, others. Pulls a sizeable scientific stack.

## Hardware requirements
CPU. Memory scales with cell count: a few hundred thousand cells fit in 32 GB, but only if the sparse matrices are used carefully; this machine is tight on RAM, so keep to demo-scale data or use backed (on-disk) mode. No GPU needed (a GPU sibling, rapids-singlecell, exists but is not part of this repo).

## Dataset requirements
Small bundled dataset `sc.datasets.pbmc68k_reduced()` (700 cells x 765 genes) works offline. Other `sc.datasets.*` loaders download from the web (not run). Real studies use public data from GEO / CELLxGENE, from hundreds of MB to tens of GB.

## Install complexity
Low to medium. A shallow clone has no git tags, so the version-from-git build tool gave `0.1.0.dev1`, and `uv pip install <path>` failed: `scanpy-v1-plotting>=1.0.1 depends on scanpy>=1.13,<1.15 ... cannot be used`. Workaround that worked: `SETUPTOOLS_SCM_PRETEND_VERSION=1.14.0 uv pip install <path>` (about 30 s, Python 3.13.15 venv `bio/_venvs/sc`). A plain `pip install scanpy` from PyPI avoids this.

## Tests and reproducibility
Commands run inside the memory cage: `python -I sc_demo.py` which loaded `pbmc68k_reduced`, ran `sc.pp.neighbors(n_neighbors=10)` and `sc.tl.umap`. Result: AnnData 700 x 765, UMAP embedding (700, 2) produced; 42 s wall time, almost all of it numba compiling on first use. The scanpy pytest suite itself was not run (needs extra test dependencies; judged not worth the memory).

## Integration opportunities for Discovery Lab
- A transcriptomics domain module: load an expression matrix as AnnData, run a standard pipeline, log parameters in the provenance record.
- A clear "pattern" source: marker-gene or cluster-composition claims can be re-computed by an independent pipeline run (blind control).
- Contribute small fixes (docs, plotting options) upstream.

## Limitations
Single-cell statistics are easy to over-interpret (clustering resolution and UMAP shape are parameter-dependent, not facts). Memory heavy for large atlases. Not metagenomic.

## Recommendation
Use (dependency) for any transcriptomics work; contribute upstream where cheap.

## Classification
Direct integration candidate
