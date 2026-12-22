# Auto-Weight-Foundry — Public Research Results

> **Open-science lab notebook and live experimental archive** automatically published by **Auto-Weight-Foundry**, a closed-loop autonomous LLM weight-engineering laboratory.

Every artifact in this repository is generated and verified by automated experimental pipelines studying how **spectral weight diagnostics**, **forward-only skill localization**, **surgical mixed-precision quantization**, and **subspace-aware model merging** interact across open-weight language model families.

---

## Live Interactive Dashboard

Once GitHub Pages is enabled for `/docs` on `main`, the interactive scientific dashboard (Pareto frontiers, spectral $\alpha$ distributions, per-experiment traces, and hypothesis tracker) will be published at:

- **Dashboard URL:** `https://vittoriomussin.github.io/auto-weight-foundry-results/`

---

## Research Pillars

1. **Data-Free Spectral Interpretability & Skill Localization**
   - Empirical Spectral Density (ESD) auditing via Heavy-Tailed Self-Regularization (HTSR / Random Matrix Theory: power-law exponent $\alpha$, `stable_rank`, correlation traps).
   - Forward-only skill localization (Wanda-style activation-weight saliency across diverse capability probes: coding, structured JSON/tool-calling, symbolic math, logical reasoning, instruction following, long-context retrieval, world knowledge, and multilingual generalization).
   - Causal tracing / activation patching on anomalous layers.

2. **Surgical Mixed-Precision Quantization**
   - 4-bit compression (`AWQ_W4A16`, `NVFP4`, `GGUF Q4_K_M`) with knapsack-budgeted 8-bit/FP16 protection (`keep_8bit_layers`) focused on layers with critical $\alpha < 2.3$, high stable rank, super-weights, or high skill sensitivity.
   - Pre-quantization weight transforms (e.g., outlier smoothing) applied directly in-memory before low-bit rounding.
   - Engineered for a strict **24 GB VRAM / 128 GB RAM** deployment envelope (`peak_vram_gb <= 16.0` to preserve KV-cache headroom).

3. **Interpretability-Guided Model Merging**
   - Task-vector orthogonality & sign-conflict auditing ($\Delta W = W_{\text{ft}} - W_{\text{base}}$) before merging.
   - Layer-granular merging (`TIES`, `DARE-TIES`, `SLERP`, subspace-projected variants) gated against single-model quantization baselines so merges are only promoted when they genuinely beat the Pareto frontier.

4. **Popperian Hypothesis Falsification & Literature Replication**
   - Autonomous generation and cross-family falsification of falsifiable hypotheses about weight geometry and quantization stability.
   - Structured triage and replication attempts inspired by recent arXiv research in post-training quantization, model merging, and mechanistic interpretability.

---

## Latest Results & Leaderboard

<!-- LEADERBOARD_START -->
*Last synchronized:* `2026-12-22T13:08:51.084356+00:00`

| Metric | Count |
|---|---:|
| Validated Experiments | 64 |
| Profiled Models (Spectral / Skill Atlas) | 8 |
| Promoted Recipes | 0 |
| Official Benchmark Model Cards | 0 |
| Popperian Hypotheses (Open / Confirmed / Refuted) | 5 / 0 / 0 |

### Top Pareto Runs

| Experiment | Model | Stage | Method | KL vs FP16 | Canary | JSON | Peak VRAM (GB) | Outcome |
|---|---|---|---|---:|---:|---:|---:|---|
| `qwen__qwen2.5-0.5b-instruct_20261220_224407_iter1` | `Qwen/Qwen2.5-0.5B-Instruct` | `merge` | `AWQ_W4A16` | 0.0000 | 33.33% | 25.00% | 1.15 | `EVALUATED` |
| `qwen__qwen2.5-0.5b_20261221_081423_iter1` | `Qwen/Qwen2.5-0.5B` | `merge` | `AWQ_W4A16` | 0.0000 | 28.57% | 20.00% | 1.15 | `EVALUATED` |
| `qwen__qwen3-0.6b_20261221_110328_iter1` | `Qwen/Qwen3-0.6B` | `merge` | `AWQ_W4A16` | 0.0000 | 33.33% | 44.44% | 1.39 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1` | `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | `merge` | `AWQ_W4A16` | 0.0000 | 8.33% | 0.00% | 2.56 | `EVALUATED` |
| `qwen__qwen2.5-1.5b-instruct_20261221_131232_iter1` | `Qwen/Qwen2.5-1.5B-Instruct` | `merge` | `AWQ_W4A16` | 0.0000 | 43.75% | 46.15% | 3.59 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `quant` | `AWQ_W4A16` | 0.0322 | 0.00% | 6.25% | 0.93 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `quant` | `AWQ_W4A16` | 0.0322 | 0.00% | 6.25% | 0.93 | `ABORTED` |
| `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1` | `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `quant` | `AWQ_W4A16` | 0.0350 | 0.00% | 6.25% | 0.91 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-interm_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T` | `quant` | `AWQ_W4A16` | 0.0627 | 5.56% | 0.00% | 0.93 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-interm_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T` | `quant` | `AWQ_W4A16` | 0.0627 | 5.56% | 0.00% | 0.93 | `ABORTED` |

### Profiled Models (Spectral & Skill Atlas)

| Model | Family | Mean WeightWatcher $\alpha$ | Baseline Promoted | Atlas |
|---|---|---:|---|---|
| `Qwen/Qwen2.5-0.5B` | `qwen2` | 2.7352 | No | [`models/qwen__qwen2.5-0.5b/`](models/qwen__qwen2.5-0.5b/) |
| `Qwen/Qwen2.5-0.5B-Instruct` | `qwen2` | 2.7403 | No | [`models/qwen__qwen2.5-0.5b-instruct/`](models/qwen__qwen2.5-0.5b-instruct/) |
| `Qwen/Qwen2.5-1.5B` | `qwen2` | 2.7581 | No | [`models/qwen__qwen2.5-1.5b/`](models/qwen__qwen2.5-1.5b/) |
| `Qwen/Qwen2.5-1.5B-Instruct` | `qwen2` | 2.7581 | No | [`models/qwen__qwen2.5-1.5b-instruct/`](models/qwen__qwen2.5-1.5b-instruct/) |
| `Qwen/Qwen3-0.6B` | `qwen2` | 2.2469 | No | [`models/qwen__qwen3-0.6b/`](models/qwen__qwen3-0.6b/) |
| `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | `llama` | 2.4943 | No | [`models/tinyllama__tinyllama-1.1b-chat-v1.0/`](models/tinyllama__tinyllama-1.1b-chat-v1.0/) |
| `TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T` | `llama` | 2.4936 | No | [`models/tinyllama__tinyllama-1.1b-intermediate-step-1431k-3t/`](models/tinyllama__tinyllama-1.1b-intermediate-step-1431k-3t/) |
| `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `llama` | 2.4084 | No | [`models/tinyllama__tinyllama-1.1b-step-50k-105b/`](models/tinyllama__tinyllama-1.1b-step-50k-105b/) |

### Popperian Hypotheses

| ID | Status | Claim |
|---|---|---|
| `HYP-LIT-2612_21533` | `PROPOSED` | Replicate arXiv:2612.21533 — Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Q |
| `HYP-MERGE-2026-004` | `PROPOSED` | Subspace-Projected TIES Merging Preserves Downstream Task Performance Better than Standard TIES |
| `HYP-QUANT-2026-001` | `PROPOSED` | Outlier Smoothing Preserves Task Performance under Low-Bit AWQ Quantization |
| `HYP-QUANT-2026-002` | `PROPOSED` | Outlier Smoothing Mitigates Task Degradation under AWQ W4A16 Quantization |
| `HYP-QUANT-2026-003` | `FALSIFIED` | Super-Weight-Only Layer Selection Prevents Catastrophic KL Divergence Spikes in AWQ W4A16 Quantization |
<!-- LEADERBOARD_END -->

---

## Repository Structure

```text
auto-weight-foundry-results/
├── docs/                  # Static interactive HTML dashboards (served via GitHub Pages)
│   ├── index.html         # Global Pareto frontier, family overview & hypothesis tracker
│   └── experiments/       # Per-experiment diagnostic pages
├── model_cards/           # Auto-generated Model Cards with official lm_eval benchmarks
├── recipes/               # Reproducible YAML configs for promoted quant/merge runs
├── models/                # Per-model spectral (WeightWatcher) & skill localization atlases
├── hypotheses/            # Popperian hypothesis cards (open / confirmed / refuted)
├── reports/               # Meta-Reviewer cross-experiment synthesis reports
├── literature/            # Triaged arXiv papers & replication notes
├── circuits/              # Discovered layer/circuit interpretability notes
└── ledger.jsonl           # Machine-readable log of all valid experimental runs
```

---

## Quality & Reproducibility Gates

Promoted models published here must satisfy all verification thresholds:
- **KL Divergence vs FP16:** `<= 0.08`
- **Canary Suite Pass Rate:** `>= 0.85`
- **Structured JSON Compliance:** `1.00`
- **VRAM Ceiling:** `<= 16.0 GB` (inside a 24 GB GPU target)
- **Official Benchmarks:** Verified via `lm_eval` (`ifeval`, `gsm8k`, `mmlu`)

---

## Scope & Transparency

- **What is published:** Validated scientific measurements, reproducible recipes, spectral/skill maps, model cards, hypotheses, and static visualization dashboards.
- **What is excluded:** Raw model weight binaries (`*.safetensors`, `*.gguf`, `*.pt`), invalidated debug runs, private orchestration/agent internals, operational API telemetry, and security audit artifacts.
