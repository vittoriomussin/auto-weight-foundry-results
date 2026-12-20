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
*Awaiting first synchronized experimental run from the private foundry.*

Once the automated publisher syncs its first batch of verified experiments, this section will automatically display:
- Promoted models & benchmark scores (`ifeval`, `gsm8k`, `mmlu`)
- Best Pareto quantization recipes (lowest `kl_divergence_vs_fp16` within the `<= 16.0 GB` VRAM target)
- Confirmed and refuted Popperian hypotheses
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
