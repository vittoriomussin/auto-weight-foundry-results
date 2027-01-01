# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2027-01-01T13:42:31.914521+00:00`
- **Factory Git SHA:** `611307b`
- **Experiments Reviewed:** `78`
- **Intermediate Trace Steps Inspected:** `787`

## Executive Summary
Across 78 logged experiments and 787 trace steps (228 trace-backed runs across 22 profiled models), only 1 run (sha e0ab42e, KL=0.07997, canary=0.625, VRAM=0.516GB) achieved promotion while 23 ledger runs aborted. Across all three research pillars, three systemic bottlenecks dominate: (1) Area 1 Interpretability shows weak mean localization-causal alignment (0.1601 across 19 patched models, with negative correlations on Math and early TinyLlama models and 3 models showing 148-193 uncalibrated super weights with 0 causal critical circuits), while backward_atp underperforms wanda_forward on Llama-3.2-3B-Instruct (-0.1049 vs +0.3846) and localizer usage is unlogged in the strategy matrix; (2) Area 2 Merging relies exclusively on ties (18 runs, 94.4% abort rate) with dare_ties and subspace_projected_ties at 0 runs, leaving subspace interference unresolved; (3) Area 3 Quantization hits a structural AWQ_W4A16 KL plateau (0.1217-0.3014) on Llama-3.2-1B/3B-Instruct and Qwen2.5-1.5B-Instruct even when expanding keep_8bit_count to 90-150 layers and breaching the 5.0 bpw guardrail, while hadamard_rotation caused catastrophic KL spikes (>15.1). Backlog hygiene review of the 7 pending models finds all 7 are recent (<7B) general base, instruct, or coding models (Qwen3, Llama-3.2, Qwen2.5-Coder, Gemma-3, SmolLM3, Phi-4-mini), though unsloth/Llama-3.2-1B duplicates already-profiled NousResearch/Llama-3.2-1B.

## Factory Version Comparisons (`factory_git_sha`)
- sha e0ab42e vs e7f5fb1: Both achieved the lowest KL in the foundry (0.07997, canary=0.625, VRAM=0.516GB) using outlier_smooth + knapsack_skill_alpha on Qwen2, with e0ab42e securing the sole ledger promotion.
- sha d4ba1b2/1fddc5d/2629308/63f063b/ebb38e7 vs e0ab42e: Mean KL=0.08306 with identity/alpha_only (canary=0.625, VRAM=0.528GB), narrowly missing the 0.080 KL gate that outlier_smooth cleared in e0ab42e.
- sha 04c5874/28a14e0/cbdc9fa/f97582f vs baseline: Severe regression where hadamard_rotation spiked mean_kl to 15.14237-15.19761 and dropped mean_canary to 0.0.
- sha 9092baf/df5cdb6 vs cb4149f/15d5ec7 (Llama-3.2-3B-Instruct): KL improved from 0.49357 (canary=0.875) to 0.21223 (canary=0.75), but df5cdb6 triggered est_bpw=6.03 >= 5.00 guardrail override at keep_8bit=75.
- sha 3f61ad1/5c06abc/af31506/b838e71/8c3445b/dc30f2b: Recent high-VRAM (~3.356GB) runs lowered KL to 0.11398-0.14198, yet canary_pass_rate regressed sharply to 0.125-0.25 compared to 0.625-0.875 in earlier runs.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-Causal Alignment and Super Weight Threshold Collapse
- **Insight:** Mean Spearman alignment between 01b skill localization and 01c causal patching is only 0.1601 across 19 models, with strong negative alignments on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-1.1B-step-50K (-0.3077). Direct A/B evidence on Llama-3.2-3B-Instruct shows backward_atp yields -0.1049 alignment whereas wanda_forward yields +0.3846. Furthermore, 3 models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) have 148-193 super weights and 0 causal critical circuits (null alignment), indicating fallback super-weight inflation when causal patching fails or is skipped, while skill_localizer runs are recorded as 0 in technique_usage_matrix.
- **Recommended Action:** Set wanda_forward as default skill_localizer, fix ledger telemetry to log skill_localizer per run, calibrate super-weight sharpness using relative z-score/kurtosis gating capped at <=24 weights per model, and evaluate HYP-SKILL-2026-001/002 (causal-circuit and wanda-circuit knapsack selectors).
- **Expected Impact:** Raises mean localization-causal alignment above 0.40, eliminates 150+ false-positive super-weight protections, and improves downstream 8-bit layer targeting.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [MERGE] TIES Merge Operator Suffers 94.4% Abort Rate Without Subspace Protection
- **Insight:** All 18 merge runs tested ties exclusively, yielding a 94.4% abort rate and only 1 promoted run (sha e0ab42e), while dare_ties and subspace_projected_ties remain completely untested (0 runs). Without orthogonal subspace projection or ESD alpha-matched dampening before merging, task vector interference degrades post-merge spectra and forces downstream quantization into unrecoverable KL and canary failures.
- **Recommended Action:** Enable dare_ties and subspace_projected_ties in the experiment scheduler, enforce pre-merge orthogonality and ESD alpha-preservation gates, and run controlled A/B merge benchmarks against ties on Qwen2.5 and Llama-3.2 families.
- **Expected Impact:** Reduces merge abort rate from 94.4% toward <30% and preserves post-merge spectral stability for downstream W4A16 quantization.
- **Evidence IDs:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5`

### [QUANTIZATION] AWQ_W4A16 KL Floor Plateaus Despite Aggressive 8-Bit Layer Expansion
- **Insight:** Across 48 runs, knapsack_skill_alpha averaged KL=1.56491 (17 aborts) compared to alpha_only at KL=0.08306 (5 runs, 1 abort). In Llama-3.2-1B-Instruct (68 to 92 layers, KL 0.2187->0.1218), Llama-3.2-3B-Instruct (65 to 90 layers, KL 0.1968->0.1721, plus sha df5cdb6 hitting est_bpw=6.03 >= 5.00), and Qwen2.5-1.5B-Instruct (115 to 150 layers, KL 0.4241->0.3014), monotonically adding 8-bit layers fails to breach the 0.08 KL gate. Weight-level distortion within 4-bit layers cannot be solved by layer selection alone.
- **Recommended Action:** Prioritize direct reconstruction-error and Fisher-diagonal knapsack selectors (HYP-QUANT-2026-009/011) paired with per-channel MSE weight clipping, activation column reordering, and outlier channel splitting (HYP-WEIGHT-2026-001/003/005), and implement the pending adaptive_fusion_quant plugin.
- **Expected Impact:** Breaks the 0.12-0.30 KL plateau under <=5.0 avg bpw without wasting 5 iterations of 8-bit expansion.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter4, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Hadamard Rotation Causes Catastrophic KL Collapse (>15.1) and Zero Canary Retention
- **Insight:** By-SHA analytics reveal four revisions (04c5874, 28a14e0, cbdc9fa, f97582f) suffered catastrophic KL divergence spikes of 15.14237-15.19761 with 0.0 canary pass rate, corresponding to the 100% abort rate on hadamard_rotation in technique_usage_matrix. Additionally, early TinyLlama checkpoints (step-50K and 1195k) passed KL<=0.08 (0.032-0.063) while collapsing to 0.0-0.0556 canary retention and 0.0-0.0625 JSON compliance.
- **Recommended Action:** Hard-deprecate hadamard_rotation in the weight_transform registry and add a fast-eval composite gate requiring both KL<=0.08 and canary/JSON retention >=0.75 before retry escalation.
- **Expected Impact:** Eliminates catastrophic KL>15 runs and prevents low-KL/zero-capability models from consuming retry iterations.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [EFFICIENCY] Zero-VRAM Telemetry Bug on R2 Storage and Unbounded Retry Plateaus
- **Insight:** All 05_surgical_quant steps using storage=cloudflare_r2 report estimated_vram_gb=0.0 instead of real footprint (actual peak_vram_gb=2.93-6.18GB in 05b_fast_eval). Meanwhile, 5-iteration quant loops continue even when marginal KL improvement stalls (<0.015 per step) or reverses (iter 4->5 KL rose 0.1700->0.1721 on Llama-3.2-3B and 0.2845->0.3014 on Qwen2.5-1.5B).
- **Recommended Action:** Compute estimated_vram_gb directly from tensor bitwidths before R2 upload and add an early-abort diminishing-returns rule in the supervisor when delta_KL < 0.015 or KL regresses.
- **Expected Impact:** Restores accurate VRAM budgeting for R2-backed runs and cuts wasted GPU quantization retries by ~30-40%.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter4, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Remove or hard-disable hadamard_rotation in the weight_transform plugin registry to prevent KL>15 failures.
- Implement and register adaptive_fusion_quant in quant_solver (transformers runtime) and mse_weight_clip / recon_err_knapsack / fisher_diag_knapsack plugins to break the AWQ_W4A16 KL plateau.
- Switch default skill_localizer from backward_atp to wanda_forward, log skill_localizer and merge_operator metrics consistently into ledger/technique_usage_matrix, and cap super-weight outlier detection with a calibrated percentile+kurtosis threshold when causal patching is unavailable.
- Fix 05_surgical_quant to compute estimated_vram_gb from quantized parameter sizes regardless of storage=cloudflare_r2 vs local_fs.
- Add early-stopping check in 06_supervisor_decision when consecutive quant iterations show delta_KL < 0.015, KL regression, or projected avg_bpw > 4.75.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprioritize further AWQ_W4A16 layer-expansion retries on models that fail to drop below KL=0.12 by iteration 2 unless a weight_transform or recon_err_knapsack solver is active.
- Mandate A/B scheduling of dare_ties and subspace_projected_ties on all merge experiments until merge abort rate drops below 35%.
- Require 01c_causal_patching completion (causal_critical_count > 0) before allowing super_weight_only or knapsack_skill_alpha selectors to protect >24 layers.
- Deduplicate model mirrors during auto-discovery (e.g., skip unsloth/Llama-3.2-1B when NousResearch/Llama-3.2-1B is already profiled unless testing distinct chat templates or weights).
- Retire early training checkpoints (e.g., TinyLlama-step-50K/1195k) and math-only specialists from general quantization promotion queues.

### Priority Model Families to Discover Next
`qwen2`, `llama`, `gemma2`, `smollm`, `phi3`
