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
*Last synchronized:* `2026-12-27T06:55:30.754092+00:00`

| Metric | Count |
|---|---:|
| Validated Experiments | 143 |
| Profiled Models (Spectral / Skill Atlas) | 17 |
| Promoted Recipes | 5 |
| Official Benchmark Model Cards | 0 |
| Popperian Hypotheses (Open / Confirmed / Refuted) | 7 / 0 / 3 |
| Inconclusive / Superseded Hypotheses | 6 |

### Top Pareto Runs

| Experiment | Model | Stage | Method | KL vs FP16 | Canary | JSON | Peak VRAM (GB) | Outcome |
|---|---|---|---|---:|---:|---:|---:|---|
| `qwen__qwen2.5-coder-1.5b-instruc_p1quant_iter2` | `Qwen/Qwen2.5-Coder-1.5B-Instruct` | `quant` | `AWQ_W4A16` | 0.0447 | 75.00% | 100.00% | 1.63 | `PROMOTED` |
| `nousresearch__llama-3.2-1b_p1quant_iter4` | `NousResearch/Llama-3.2-1B` | `quant` | `AWQ_W4A16` | 0.0547 | 0.00% | 0.00% | 1.51 | `PROMOTED` |
| `qwen__qwen2.5-coder-0.5b-instruc_p1quant_iter2` | `Qwen/Qwen2.5-Coder-0.5B-Instruct` | `quant` | `AWQ_W4A16` | 0.0628 | 75.00% | 100.00% | 0.61 | `PROMOTED` |
| `hyp-quant-2026-005_qwen__qwen2.5-0.5b-i_treatment_iter5` | `Qwen/Qwen2.5-0.5B-Instruct` | `quant` | `GGUF_Q4_K_M` | 0.0640 | 62.50% | 80.00% | 0.53 | `PROMOTED` |
| `hyp-quant-2026-001_qwen__qwen2.5-0.5b-i_control_iter4` | `Qwen/Qwen2.5-0.5B-Instruct` | `quant` | `AWQ_W4A16` | 0.0862 | 62.50% | 100.00% | 0.70 | `PROMOTED` |
| `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `quant` | `AWQ_W4A16` | 0.0322 | 0.00% | 6.25% | 0.93 | `ABORTED` |
| `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1` | `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `quant` | `AWQ_W4A16` | 0.0350 | 0.00% | 6.25% | 0.91 | `EVALUATED` |
| `qwen__qwen2.5-coder-1.5b-instruc_p1quant_iter1` | `Qwen/Qwen2.5-Coder-1.5B-Instruct` | `quant` | `AWQ_W4A16` | 0.0579 | 75.00% | 100.00% | 1.57 | `EVALUATED` |
| `tinyllama__tinyllama-1.1b-interm_p1quant_iter2` | `TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T` | `quant` | `AWQ_W4A16` | 0.0627 | 5.56% | 0.00% | 0.93 | `ABORTED` |
| `nousresearch__llama-3.2-1b_p1quant_iter3` | `NousResearch/Llama-3.2-1B` | `quant` | `AWQ_W4A16` | 0.0627 | 0.00% | 0.00% | 1.46 | `EVALUATED` |

### Profiled Models (Spectral & Skill Atlas)

| Model | Family | Mean WeightWatcher $\alpha$ | Baseline Promoted | Atlas |
|---|---|---:|---|---|
| `NousResearch/Llama-3.2-1B` | `llama` | 2.4089 | Yes | [`models/nousresearch__llama-3.2-1b/`](models/nousresearch__llama-3.2-1b/) |
| `Qwen/Qwen2.5-0.5B` | `qwen2` | 2.7352 | No | [`models/qwen__qwen2.5-0.5b/`](models/qwen__qwen2.5-0.5b/) |
| `Qwen/Qwen2.5-0.5B-Instruct` | `qwen2` | 2.7403 | No | [`models/qwen__qwen2.5-0.5b-instruct/`](models/qwen__qwen2.5-0.5b-instruct/) |
| `Qwen/Qwen2.5-1.5B` | `qwen2` | 2.7581 | No | [`models/qwen__qwen2.5-1.5b/`](models/qwen__qwen2.5-1.5b/) |
| `Qwen/Qwen2.5-1.5B-Instruct` | `qwen2` | 2.7581 | No | [`models/qwen__qwen2.5-1.5b-instruct/`](models/qwen__qwen2.5-1.5b-instruct/) |
| `Qwen/Qwen2.5-Coder-0.5B` | `qwen2` | 2.7070 | No | [`models/qwen__qwen2.5-coder-0.5b/`](models/qwen__qwen2.5-coder-0.5b/) |
| `Qwen/Qwen2.5-Coder-0.5B-Instruct` | `qwen2` | 2.7052 | Yes | [`models/qwen__qwen2.5-coder-0.5b-instruct/`](models/qwen__qwen2.5-coder-0.5b-instruct/) |
| `Qwen/Qwen2.5-Coder-1.5B-Instruct` | `qwen2` | 2.7587 | Yes | [`models/qwen__qwen2.5-coder-1.5b-instruct/`](models/qwen__qwen2.5-coder-1.5b-instruct/) |
| `Qwen/Qwen2.5-Math-1.5B` | `qwen2` | 2.7626 | No | [`models/qwen__qwen2.5-math-1.5b/`](models/qwen__qwen2.5-math-1.5b/) |
| `Qwen/Qwen2.5-Math-1.5B-Instruct` | `qwen2` | 2.7596 | No | [`models/qwen__qwen2.5-math-1.5b-instruct/`](models/qwen__qwen2.5-math-1.5b-instruct/) |
| `Qwen/Qwen3-0.6B` | `qwen2` | 2.2469 | No | [`models/qwen__qwen3-0.6b/`](models/qwen__qwen3-0.6b/) |
| `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | `llama` | 2.4943 | No | [`models/tinyllama__tinyllama-1.1b-chat-v1.0/`](models/tinyllama__tinyllama-1.1b-chat-v1.0/) |
| `TinyLlama/TinyLlama-1.1B-intermediate-step-1195k-token-2.5T` | `llama` | 2.4952 | No | [`models/tinyllama__tinyllama-1.1b-intermediate-step-1195k-token-2.5t/`](models/tinyllama__tinyllama-1.1b-intermediate-step-1195k-token-2.5t/) |
| `TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T` | `llama` | 2.4936 | No | [`models/tinyllama__tinyllama-1.1b-intermediate-step-1431k-3t/`](models/tinyllama__tinyllama-1.1b-intermediate-step-1431k-3t/) |
| `TinyLlama/TinyLlama-1.1B-step-50K-105b` | `llama` | 2.4084 | No | [`models/tinyllama__tinyllama-1.1b-step-50k-105b/`](models/tinyllama__tinyllama-1.1b-step-50k-105b/) |

### Popperian Hypotheses

| ID | Status | Claim |
|---|---|---|
| `HYP-LIT-2611_39201` | `Open` | Replicating NestMSQ: Nested Multi-State Quantization for Fast and Accurate LLM Prefill and Decoding (arXiv:2611.39201) as modular plugin `ne |
| `HYP-LIT-2612_21533` | `Open` | Replicating Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization (arXiv:2612.21533) as modular plugin `sink_rou |
| `HYP-LIT-2612_26269` | `Inconclusive` | Replicating SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning (arxiv:2612.26269) as modular plugin |
| `HYP-LIT-2612_30560` | `Open` | Replicating GRASP: Target-Aware Nullspace Selection via Generalized Rayleigh Quotients For Concept Erasure (arxiv:2612.30560) as modular plu |
| `HYP-LIT-2612_30663` | `Inconclusive` | Replicating Gated Task Arithmetic: Controlling Task-Specific Input Information Flow in Model Merging (arXiv:2612.30663) as modular plugin `g |
| `HYP-LIT-2612_37744` | `Inconclusive` | Replicating Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE (arxiv:2612.37744) as modular plugin `nested_m |
| `HYP-MERGE-2026-004` | `Inconclusive` | Using subspace_projected_ties as the merge operator with density 0.7 yields a higher canary pass rate than standard ties when merging multip |
| `HYP-MERGE-2026-005` | `Inconclusive` | At default_density=0.5 without post-merge quantization, dare_ties outperforms standard ties by at least 0.10 in canary pass rate while maint |
| `HYP-QUANT-2026-001` | `Refuted` | Applying outlier_smooth weight transformation prior to AWQ_W4A16 quantization reduces KL divergence versus FP16 and improves canary pass rat |
| `HYP-QUANT-2026-002` | `Inconclusive` | Applying outlier smoothing prior to AWQ W4A16 quantization significantly increases canary pass rate and json schema compliance compared to b |
| `HYP-QUANT-2026-003` | `Refuted` | Using the super_weight_only layer selector with outlier smoothing prevents catastrophic KL divergence spikes compared to knapsack_skill_alph |
| `HYP-QUANT-2026-004` | `Open` | Selecting 8-bit protected layers with knapsack_skill_alpha achieves lower KL divergence and higher canary pass rate than alpha_only under AW |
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
