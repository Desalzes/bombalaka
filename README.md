# Discovery Lab

An open research workspace for AI-assisted scientific discovery, under the
[Wingnut](https://github.com/Desalzes/wingnut) project.

Wingnut's mission is open-source hardware that makes compute cheaper and more accessible.
Discovery Lab applies the same philosophy (AI-assisted research, existing work, community
contributions) to a second question: can agents and humans together find real scientific
results, and prove it to a sceptic?

**Status: research only. Nothing is built yet.** This repository currently holds the findings of
a survey of existing open-source projects, databases and methods, carried out on 17 December 2026,
plus a proposed schema and build order. No discovery platform exists here. No scientific claim has
been made here.

## The one rule

A hypothesis a machine wrote is not a discovery. This repository keeps three things apart and will
never let the weaker one be presented as the stronger:

| Level | What it means | What it is not |
|---|---|---|
| **Hypothesis** | A pattern an agent proposed. | Evidence of anything. |
| **Computational evidence** | A check ran and the pattern held, with the thresholds recorded. | Proof, and in biology not a discovery either. |
| **Confirmed discovery** | Mathematics: a proof a proof-checker accepted. Biology: an experiment in a lab. | Something software alone can produce. |

Discovery Lab can reach level 2 by itself. For mathematics it can reach level 3, because a proof
checker is software. For biology it cannot: the strongest honest word is "computationally
verified", and the documents here must say so every time.

## What is in this repository

| Path | What it holds |
|---|---|
| [README.md](README.md) | This file. |
| [ROADMAP.md](ROADMAP.md) | Proposed stages and priorities. |
| [REPOSITORY_INDEX.md](REPOSITORY_INDEX.md) | Catalog of the projects found and inspected. |
| [FIELD_GUIDE.md](FIELD_GUIDE.md) | Plain-language guide to the fields and jargon. Start here if biology is new to you. |
| [ARCHITECTURE_RESEARCH.md](ARCHITECTURE_RESEARCH.md) | Proposed architecture, and what should be reused instead of built. |
| [DATASETS.md](DATASETS.md) | 31 public databases and APIs, with access rules, licences and live probe results. |
| [RESEARCH_GAPS.md](RESEARCH_GAPS.md) | Where the ecosystem has real holes, with the evidence. |
| [repository-audits/](repository-audits/) | 29 detailed per-project assessments. |
| [notes/](notes/) | Working notes, catalogs, source lists, the Claude Conjectures study, gap evidence. |
| [proposals/](proposals/) | The conjecture record schema, examples and the promotion rule. |
| [experiments/](experiments/) | Empty. Future smoke tests go here. |

Third-party source code is **not** committed here. Clones live outside the repository in
`~/projects/bombalaka-sources/`, recorded with their upstream URL, commit, licence and clone date
in `notes/sources-*.tsv`.

## Planned domains

- **`bio_metagenomics`**: metagenomics, which studies DNA collected from whole microbial
  communities (pond water, soil, a gut) rather than from one cultured organism.
- **`calc_theory`**: mathematics checkable by the Lean proof assistant, drawing on existing local
  work.

Two domains, deliberately: one where software can finish the job (mathematics) and one where it
cannot (biology). The contrast is the point.

## Ground rules

1. Prefer existing open-source tools. Do not rewrite mature projects.
2. Verify repositories by reading their code, not their descriptions.
3. Record failed and inconclusive runs. A ledger that fills only with successes is broken.
4. Preserve upstream attribution and licences. Keep large datasets and third-party trees out of
   this repository's history.
5. No unsupported scientific claims, and no claim of novelty without a prior-art search.
6. No secrets, API keys or private datasets in the repository.
7. Wingnut's contribution rules apply: feature branches, no direct merges to `main`, explicit
   evidence tiers, negative controls, and disclosure of which work was AI-assisted.

## Licence

Apache-2.0 for code (see [LICENSE](LICENSE)). Documentation here is intended for CC-BY-4.0, to
match Wingnut's convention, once that is formally added.
