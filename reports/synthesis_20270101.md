# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2027-01-01T12:55:10.301245+00:00`
- **Factory Git SHA:** `2ea819b`
- **Experiments Reviewed:** `72`
- **Intermediate Trace Steps Inspected:** `769`

## Executive Summary
Across 72 logged experiments and 769 trace steps, only 1 run (sha=e0ab42e, KL=0.07997, canary=0.625, VRAM=0.516GB) achieved promotion, while 22 runs aborted and 70 of 72 runs focused on qwen2. Area 1 Interpretability is a primary bottleneck: mean localization-to-causal alignment across 18 patched models is only 0.1442, with backward_atp trailing wanda_forward (-0.1049 vs +0.3846 on Llama-3.2-3B-Instruct) and Super Weight detection losing sharpness on three small/base models (148-193 super weights and zero causal circuits). Area 2 Layer Merging relies exclusively on ties (94.4% abort rate across 18 runs) with dare_ties and subspace_projected_ties unused. Area 3 Surgical Quantization confirms outlier_smooth with knapsack_skill_alpha as the best current path, whereas hadamard_rotation caused catastrophic KL spikes (>15.1, canary=0.0) and uncalibrated layer expansion hits the 5.0 bpw guardrail or MAX_ITERATIONS=5 before clearing the 0.08 KL gate. All 8 pending backlog models are recent sub-7B general base, instruct, or coding models, so none require skipping.

## Factory Version Comparisons (`factory_git_sha`)
- e0ab42e vs d4ba1b2/1fddc5d/2629308/63f063b: e0ab42e (knapsack_skill_alpha + outlier_smooth) achieved the sole promoted run with mean_kl=0.07997, mean_canary=0.625, and 0.516GB VRAM, narrowly beating the alpha_only cluster at mean_kl=0.08306 (0.528GB VRAM).
- 04c5874/28a14e0/cbdc9fa/f97582f vs e0ab42e: hadamard_rotation revisions regressed severely to mean_kl=15.14-15.20 and mean_canary=0.0 versus 0.07997 and 0.625 on e0ab42e.
- 3e02471 vs e7b1a5e (Llama-3.2-3B-Instruct): switching 01b skill_localizer from backward_atp (3e02471) to wanda_forward (e7b1a5e) improved localization_causal_alignment from -0.1049 to +0.3846 and reduced recommended_keep_8bit_count from 118 to 49.
- 9092baf/df5cdb6 vs d307967/11a39f5 (Llama-3.2-3B-Instruct quant): 9092baf hit the est_bpw=6.03 >= 5.00 guardrail abort at 75 protected layers (kl=0.21223), whereas 11a39f5 reached 90 layers and lower kl=0.17212 before hitting MAX_ITERATIONS=5.
- cb4149f/15d5ec7 vs 2e3cf58/ef649de: mean_canary remained 0.875 while mean_kl improved from 0.49357 (6.037GB VRAM) to 0.18908-0.20957 (3.267GB VRAM), demonstrating steady VRAM and KL optimization without yet clearing the 0.08 KL gate.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low localization-to-causal alignment undermines knapsack layer protection
- **Insight:** Mean Spearman alignment between 01b localization and 01c causal patching across 18 models is 0.1442, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-1.1B-step-50K-105b (-0.3077). On Llama-3.2-3B-Instruct, backward_atp produced -0.1049 alignment and recommended 118 8-bit layers, whereas wanda_forward achieved +0.3846 with 49 layers; consequently knapsack_skill_alpha often protects uninformative layers and stalls above KL 0.12-0.30.
- **Recommended Action:** Set wanda_forward as default over backward_atp where alignment is negative, fuse 01c causal circuit scores directly into layer selection (HYP-SKILL-2026-001), and log active skill_localizer runs in the technique usage matrix.
- **Expected Impact:** Higher localization-causal alignment (>0.40) and more accurate 8-bit protection under strict bpw budgets.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [INTERPRETABILITY] Super Weight detection loses sharpness and misses causal circuits on sub-1B and early chat models
- **Insight:** Three of 21 profiled models exhibit an order-of-magnitude inflation in super_weights_count (162 on Qwen2.5-0.5B, 193 on Qwen3-0.6B, 148 on TinyLlama-1.1B-Chat-v1.0 versus 9-20 on all other models) alongside causal_critical_count=0 and null localization_causal_alignment, indicating uncalibrated outlier thresholding and failed 01c patching.
- **Recommended Action:** Normalize Super Weight detection via per-layer robust z-score or quantile-ratio gating (capped at top-k per model) and require 01c causal patching retry/fallback before phase-1 quantization.
- **Expected Impact:** Eliminates diffuse super-weight bloat and ensures every profiled model has valid causal circuit coverage.
- **Evidence IDs:** `Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama/TinyLlama-1.1B-Chat-v1.0`

### [MERGE] TIES merge suffers a 94.4% abort rate while alternative subspace operators remain untested
- **Insight:** All 18 recorded merge runs used ties, yielding 1 promoted outlier (KL=0.07997) but a 94.4% abort rate, while dare_ties and subspace_projected_ties have 0 runs. Without nullspace or orthogonality-aware projection, parameter interference degrades ESD alpha stability and pushes post-merge KL above 0.08.
- **Recommended Action:** Run controlled A/B sweeps with subspace_projected_ties, dare_ties, and GRASP nullspace selection (HYP-LIT-2612_30560) with tighter ties trim/density bounds and post-merge ESD delta gates.
- **Expected Impact:** Substantially lower merge abort rates and preserved ESD heavy-tail exponents across merged checkpoints.
- **Evidence IDs:** `e0ab42e, literature_strategy_summary:ties`

### [QUANTIZATION] AWQ W4A16 layer expansion hits KL plateau and 5.0 bpw guardrail without solving reconstruction error
- **Insight:** Expanding keep_8bit_layers across 5 iterations lowered KL monotonically but stalled well above 0.08 (0.17212 at 90 layers on Llama-3.2-3B-Instruct, 0.30139 at 150 layers on Qwen2.5-1.5B-Instruct, 0.12175 at 92 layers on Llama-3.2-1B-Instruct) and triggered the est_bpw=6.03 >= 5.00 guardrail override at 75 layers on Llama-3.2-3B-Instruct.
- **Recommended Action:** Implement and test recon_err_knapsack (HYP-QUANT-2026-011), fisher_diag_knapsack (HYP-QUANT-2026-009), and mse_weight_clip (HYP-WEIGHT-2026-001) with outlier_smooth instead of blind keep_8bit expansion.
- **Expected Impact:** Breaks the 0.12-0.30 AWQ W4A16 KL plateau while keeping average bitwidth below 5.0 bpw.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5, unsloth__llama-3.2-1b-instruct_p1quant_iter5`

### [REGRESSION] Hadamard rotation weight transform causes catastrophic KL divergence and canary collapse
- **Insight:** All 4 factory revisions running hadamard_rotation produced catastrophic KL divergence (15.14237 and 15.19761) and 0.0 canary pass rate, matching the 1.0 abort rate reported in the literature strategy matrix.
- **Recommended Action:** Immediately deprecate and blocklist hadamard_rotation in the weight_transform registry and supervisor proposal space.
- **Expected Impact:** Prevents guaranteed quantization failures and eliminates wasted GPU evaluation cycles.
- **Evidence IDs:** `04c5874, 28a14e0, cbdc9fa, f97582f`

### [EFFICIENCY] Family coverage imbalance and wasted retries on zero-capability checkpoints
- **Insight:** 70 of 72 ledger runs targeted qwen2 versus only 2 on llama (and 0 on gemma2, smollm, or phi3), and quant iterations were wasted on immature checkpoints like TinyLlama-1.1B-step-50K-105b where KL passed (0.03217) yet canary=0.0 and JSON=0.0625. Additionally, skill_localizer runs are missing from technique_usage_matrix (run_count=0).
- **Recommended Action:** Gate phase-1 quantization on a minimum FP16 baseline canary/JSON floor, enforce cross-family quota scheduling (llama, gemma2, smollm, phi3), and fix telemetry logging for skill_localizer.
- **Expected Impact:** Higher experimental yield per GPU-hour and balanced cross-architecture validation.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Remove or disable hadamard_rotation in weight_transform registry and supervisor action schemas.
- Fix 01b_skill_localization telemetry so wanda_forward and backward_atp execution counts, abort rates, and best_kl populate technique_usage_matrix.
- Calibrate Super Weight detection in 01b_skill_localization using layer-wise MAD/z-score normalization and a per-model cap so small/base models do not emit 148-193 diffuse super weights.
- Implement causal_circuit_knapsack (HYP-SKILL-2026-001), recon_err_knapsack (HYP-QUANT-2026-011), fisher_diag_knapsack (HYP-QUANT-2026-009), and mse_weight_clip (HYP-WEIGHT-2026-001) plugins.
- Enable dare_ties, subspace_projected_ties, and GRASP nullspace projection (HYP-LIT-2612_30560) in the merge pipeline with post-merge ESD alpha-delta logging.
- Ensure estimated_vram_gb is computed consistently when storage=cloudflare_r2 (currently logged as 0.0 in 05_surgical_quant traces).

### Policies & Declarative Config (`config/foundry.yaml`)
- Require valid 01c causal patching (causal_critical_count > 0 and non-null alignment) before advancing a model to phase-1 quantization, and auto-fallback from backward_atp to wanda_forward when alignment < 0.
- Abort early after iteration 1 if FP16 baseline canary_pass_rate < 0.25 or KL > 0.10 without >= 20% relative KL improvement per iteration, saving wasted 5-iteration loops.
- Mandate outlier_smooth (and forbid unprotected identity or hadamard_rotation) as the default AWQ_W4A16 weight transform, while testing GGUF_Q4_K_M and NVFP4 on llama and new families.
- Restrict ties merge runs to bounded trim/density hyperparameter grids and prioritize A/B evaluation of subspace_projected_ties and dare_ties to reduce the 94.4% merge abort rate.
- Enforce balanced backlog scheduling quotas across llama, gemma2, smollm, and phi3 so experiments are not concentrated 97% in qwen2.

### Priority Model Families to Discover Next
`gemma2 (via unsloth/gemma-3-1b-it for cross-architecture Gemma-3 coverage under 7B on the pending backlog).`, `smollm (via HuggingFaceTB/SmolLM3-3B and HuggingFaceTB/SmolLM3-3B-Base for modern 3B base/instruct generalization).`, `phi3 (via microsoft/Phi-4-mini-instruct for recent 3.8B dense instruct quantization and merge benchmarking).`, `llama (expand Llama-3.2 quantization and GGUF_Q4_K_M/NVFP4 coverage beyond the current 2 ledger runs).`
