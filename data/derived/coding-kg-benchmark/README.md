# Coding KG-Agent Benchmark

Public data artifacts for the coding knowledge graph agent benchmark experiment.

## Experiment

**585 recorded attempts** across nine distinct task designs. Three models ran four approaches; GLM-5.2 ran only the direct-prompting baseline.

- **Models and recorded attempts:**

  | Model | Conditions | Tasks | Attempts per task and condition | Recorded attempts |
  |---|---|---:|---:|---:|
  | qwen2.5:7b (Ollama) | B0, KG, KG-NL, MA+KG | 9 | 5 | 180 |
  | mistral:7b (Ollama) | B0, KG, KG-NL, MA+KG | 9 | 5 | 180 |
  | llama3.1:8b (Ollama) | B0, KG, KG-NL, MA+KG | 9 | 5 | 180 |
  | GLM-5.2 (DeepInfra) | B0 baseline only | 9 | 5 | 45 |
  | **Total** | | | | **585** |
- **Conditions:** B0 = direct prompting; KG = graph navigation; KG-NL = natural-language representation of graph context; MA+KG = multi-agent workflow using the graph. Stable identifiers are `b0`, `kg`, `kg-nl`, `ma-kg`, and `frontier-b0`.
- **Tasks:** 9 code tasks across generation, repair, and completion on a 4-module Python codebase
- **Attempt design:** 5 attempts per evaluated model–condition–task combination. The 585 recorded attempts are not 585 distinct tasks or successful solutions.
- **Metric:** Mean fraction of tests passed (per attempt). For each recorded attempt, use `pass / total` when `total > 0`, otherwise 0; then take the arithmetic mean across all recorded attempts in the displayed group. This is not pooled test pass rate or full-task success rate.

## Files

### Data

| File | Description |
|---|---|
| `code-graph.json` | Knowledge graph: 178 nodes, 348 edges, 4 convention nodes |
| `tasks.json` | 9 task definitions with prompts, modules, and test file paths |
| `full-qwen2-57b-mqur77ed.json` | qwen2.5:7b results (180 recorded attempts: 4 conditions × 9 tasks × 5 attempts) |
| `full-mistral7b-mquvar1s.json` | mistral:7b results (180 recorded attempts: 4 conditions × 9 tasks × 5 attempts) |
| `full-llama3-18b-mquzge6s.json` | llama3.1:8b results (180 recorded attempts: 4 conditions × 9 tasks × 5 attempts) |
| `frontier-b0.json` | GLM-5.2 direct-prompting baseline-only reference (45 recorded attempts: 9 tasks × 5 attempts); no graph conditions were run for this model |

### Source Code

| Path | Description |
|---|---|
| `src/extract_code_kg.py` | AST-based graph extractor — builds the knowledge graph from a Python codebase |
| `src/code_kg_agent.js` | Single-agent KG pipeline (seed → decompose → navigate → reason → synthesize) |
| `src/ma_kg_agent.js` | MA+KG pipeline with directional reasoning, anti-regression guard, and syntax fix |
| `src/run_full_experiment.mjs` | Experiment runner for three small models × four conditions × nine tasks × N attempts; GLM-5.2 is run separately with B0 only |

### Example Codebase

| Path | Description |
|---|---|
| `example-repo/src/payments.py` | Payments module (Payment class, Subscription, payment processing) |
| `example-repo/src/user_service.py` | User service module (User class, registration, profile management) |
| `example-repo/src/notifications.py` | Notifications module (email sending, notification queue) |
| `tasks/tests/test_*.py` | Pytest suites for each of the 9 tasks |

## Result Format

Each JSON file contains an array of recorded attempt results with:

```json
{
  "task_id": "gen-cancel-subscription",
  "task_type": "generation",
  "model": "qwen2.5:7b",
  "condition": "ma-kg",
  "run": 0,
  "pass": 3,
  "total": 4,
  "pass_rate": 0.75,
  "llm_calls": 15,
  "tokens_in": 45000,
  "tokens_out": 3000,
  "duration_ms": 65000,
  "generated_code": "...",
  "kg_visited_nodes": ["..."],
  "kg_reasoning_gaps": []
}
```

The `3 / 4 = 0.75` values above are illustrative: that attempt earns 0.75 for the metric. They do not mean that the task was fully solved. Archived zero-test attempts contribute zero to the mean; failed and zero-test rows are not dropped.

## Mean fraction of tests passed (per attempt)

| Condition | qwen 7B | mistral 7B | llama 8B | GLM-5.2 baseline-only reference |
|---|---:|---:|---:|---:|
| B0 (direct prompting) | 28.1% | 19.8% | 45.9% | 83.9% |
| KG | 16.9% | 19.3% | 24.5% | — |
| KG-NL | 15.4% | 20.2% | 16.9% | — |
| MA+KG | 22.3% | 30.4% | 42.9% | — |

The GLM-5.2 value is a baseline-only reference, not a matched comparison across graph conditions. A dash means “not run,” not zero. Means are arithmetic means of per-attempt fractions, rounded to one decimal; the denominator is all 45 recorded attempts in each displayed model–condition group.

## Reproduction

```bash
# Build the knowledge graph from the example codebase
python3 src/extract_code_kg.py example-repo/ code-graph.json

# Run the full experiment
LLM_PROVIDER=ollama LLM_MODEL=qwen2.5:7b node src/run_full_experiment.mjs --runs 5
LLM_PROVIDER=ollama LLM_MODEL=mistral:7b node src/run_full_experiment.mjs --runs 5
LLM_PROVIDER=ollama LLM_MODEL=llama3.1:8b node src/run_full_experiment.mjs --runs 5

# GLM-5.2 direct-prompting baseline-only reference
LLM_PROVIDER=deepinfra LLM_MODEL=deepinfra/zai-org/GLM-5.2 \
  DEEPINFRA_API_KEY=*** node src/run_full_experiment.mjs --frontier --runs 5
```

Two-minute overview and full analysis: https://00n.ai/research/coding-kg-agent-benchmark/
