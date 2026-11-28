# 00n.ai RepoLoc Benchmark

Public research benchmark for structured repository knowledge trees, code localization, and evidence-grounded requirement tracing.

### Start here: Coding-agent evaluation

This benchmark tests how agents implement, repair, and complete code in a small Python repository. Sheraz Mahmood designed nine evaluation tasks and directed AI coding agents as they implemented the harness and pytest graders. Start with the [two-minute project overview](https://00n.ai/research/coding-kg-agent-benchmark/) or open the [benchmark package](data/derived/coding-kg-benchmark/) for prompts, test suites, and recorded results. The package records 585 attempts; three models ran four approaches and a fourth ran the baseline only.

## Contents
- `data/derived/oss-method-repoloc-bench/` — current pilot dataset package
- `data/derived/itrust-traceability-benchmark/` — iTrust requirement-to-code benchmark package
- `data/derived/multi-agent-framework-benchmark/` — public multi-agent framework benchmark artifacts and freshness question pack
- `data/derived/coding-kg-benchmark/` — coding knowledge graph agent benchmark (585 recorded attempts across nine task designs; three models ran four approaches and GLM-5.2 ran the direct-prompting baseline only)
- `research/benchmark-package-review-100.md` — benchmark review summary
- `research/reproduction/benchmark_package_review_100/` — fuller reproduction bundle
- `research/scripts/analyze_benchmark_package.py` — benchmark review analyzer
- `research/scripts/build_repoloc_pilot_dataset.py` — reproducible pilot package builder

## Claim boundary
- Primary branch: original requirement text
- Auxiliary branch: LLM-imputed requirement text for sensitivity analysis only
- Gold links: traces with `goldfinal == 'T'`
- Test-localization ground truth is not yet included in this first release

## Use
Start with the pilot package manifest:
- `data/derived/oss-method-repoloc-bench/manifest.json`

For the multi-agent framework benchmark, start with:
- `data/derived/multi-agent-framework-benchmark/README.md`
- `data/derived/multi-agent-framework-benchmark/manifest.json`

For the coding KG benchmark, start with:
- `data/derived/coding-kg-benchmark/README.md`
- `data/derived/coding-kg-benchmark/manifest.json`
