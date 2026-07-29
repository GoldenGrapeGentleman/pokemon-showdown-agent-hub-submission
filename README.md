# ROCm AI Developer Hub — Pokémon Showdown agent tutorial (submission bundle)

Reviewer-ready package for AMD AI Developer Hub publication.

## Authors

- **Yue Yuan** (yueyuan@amd.com)
- **Bill He** (bill.he@amd.com)

## Reviewers

Add these reviewers on the `gpuaidev-internal` PR (in addition to the authors above):

| Reviewer | GitHub (if applicable) |
|----------|------------------------|
| **Eda Zhou** | — |
| **Mahdi Ghodsi** | [Mahdi-CV](https://github.com/Mahdi-CV) — required reviewer per Hub guidelines |
| **Tanina Obasi** | — |

Per Hub guidelines, also notify **Tanina Obasi** and **Mahdi Ghodsi** by email when submitting.

## Repository layout

| Item | Path |
|------|------|
| Notebook (sole Hub artifact) | [`docs/notebooks/fine_tune/pokemon_llm_agent_unsloth_rocm.ipynb`](docs/notebooks/fine_tune/pokemon_llm_agent_unsloth_rocm.ipynb) |
| Sphinx TOC update | [`docs/sphinx/_toc.yml.in`](docs/sphinx/_toc.yml.in) |
| Companion scripts (separate public repo) | https://github.com/GoldenGrapeGentleman/pokemon-showdown-agent-scripts |

## Merge into `ROCm/gpuaidev-internal`

1. Branch: `tutorial/pokemon-showdown-agent-unsloth`
2. Add notebook → `docs/notebooks/fine_tune/pokemon_llm_agent_unsloth_rocm.ipynb`
3. Merge TOC entry under **Fine-tuning tutorials** from `docs/sphinx/_toc.yml.in`
4. Add README table row for *Pokémon Showdown agent with Unsloth on ROCm*
5. Open PR to `main`; add reviewers listed above
6. After merge, docs team mirrors to public [`ROCm/gpuaidev`](https://github.com/ROCm/gpuaidev)

## Hugging Face assets

- [`GoldenGrapeGentleman1/pokemon-showdown-agent-full-sft`](https://huggingface.co/GoldenGrapeGentleman1/pokemon-showdown-agent-full-sft)
- [`GoldenGrapeGentleman1/pokemon-showdown-agent-battle-grpo`](https://huggingface.co/GoldenGrapeGentleman1/pokemon-showdown-agent-battle-grpo)

## Tested environment

- Docker: `goldengrapegentleman/unsloth-rocm:2026.1.4-rocm7.1`
- GPU: AMD Instinct MI300 (ROCm 7.1)
