# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-28T13:37:23.591113+00:00`
- **Factory Git SHA:** `4d28cd8`
- **Experiments Reviewed:** `54`
- **Intermediate Trace Steps Inspected:** `724`

## Executive Summary
Across 54 ledger experiments (724 trace steps) and 21 profiled models, Auto-Weight-Foundry shows bottlenecks across all three pillars: (1) Interpretability alignment averages only 0.1588 Spearman correlation between 01b saliency and 01c causal patching, with severe negative correlation on Qwen2.5-Math (-0.4336 to -0.5315) and early TinyLlama checkpoints (-0.3077), plus 0 causal circuits and inflated super-weight counts (148-193) on Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-Chat; (2) Merging relies almost exclusively on TIES (62.9% abort rate across 35 runs), while subspace_projected_ties remains unused and sp_lora_merge is unimplemented; (3) Surgical quantization yields only 1 promotion out of 54 runs (e0ab42e, KL=0.07997), as AWQ_W4A16 with outlier_smooth and knapsack_skill_alpha hits a KL plateau (0.12-0.30) on Llama-3.2 and Qwen2.5-1.5B-Instruct despite monotonic 8-bit expansion up to 92-150 layers and 100% canary/JSON retention. All 10 pending backlog models meet size (<7B) and recency criteria.

## Factory Version Comparisons (`factory_git_sha`)
- sha e0ab42e vs e7f5fb1 (best overall KL=0.07997, canary=0.625, VRAM=0.516 GB; e0ab42e achieved the sole promotion across 54 ledger runs).
- sha 1fddc5d / 2629308 / 63f063b / d4ba1b2 / ebb38e7 (alpha_only cluster: tightly reproducible KL=0.08306, canary=0.625, VRAM=0.528 GB, missing the 0.08 KL gate by 0.003).
- sha 3e02471 vs e7b1a5e on Llama-3.2-3B-Instruct (backward_atp in 3e02471 yielded alignment=-0.1049 and recommended 118 8-bit layers; Era 2 wanda_forward + 25% 01a cap in e7b1a5e improved alignment to +0.3846 and reduced 01a recommendation to 49 layers).
- sha 9092baf / df5cdb6 vs d307967-11a39f5 on Llama-3.2-3B-Instruct (9092baf started at 75 protected layers and hit BPW guardrail override est_bpw=6.03 >= 5.00 at KL=0.21223; d307967-11a39f5 started at 65 layers and reached KL=0.17004 at 87 layers before stalling at 0.17212 at 90 layers).
- sha 04c5874 / 28a14e0 / cbdc9fa / f97582f (catastrophic quantization regressions with KL=15.14237-15.19761 and canary=0.0 under knapsack_skill_alpha).

## Cross-Experiment Findings
### [INTERPRETABILITY] Low and Anti-Correlated Saliency-to-Causal Alignment Degrades Protection Targeting
- **Insight:** Mean localization_causal_alignment is 0.1588 across 18 patched models, dropping to -0.5315 on Qwen2.5-Math-1.5B-Instruct, -0.4336 on Qwen2.5-Math-1.5B, and -0.3077 on TinyLlama-1.1B-step-50K-105b. On Llama-3.2-3B-Instruct, backward_atp scored -0.1049 vs +0.3846 for wanda_forward, yet downstream knapsack_skill_alpha still fails to reach KL<=0.08. Furthermore, Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 exhibit 148-193 super weights alongside 0 causal critical circuits and null alignment, indicating threshold miscalibration when super-weight sharpness collapses.
- **Recommended Action:** Replace magnitude-only saliency in 01b with gradient-free or Hessian-weighted causal-circuit scoring, enforce dynamic quantile thresholding for super weights capped at <=25 per model, and implement HYP-SKILL-2026-001 (causal-circuit-weighted knapsack selector) so 01c patching directly drives keep_8bit selection.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.45 and eliminate null-circuit super-weight inflation, improving downstream KL per protected bit.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [QUANTIZATION] AWQ_W4A16 + outlier_smooth Hits a KL Plateau Above 0.08 Despite Full Canary Retention
- **Insight:** On Llama-3.2-1B-Instruct, Llama-3.2-3B-Instruct, and Qwen2.5-1.5B-Instruct, expanding keep_8bit_layers up to 92, 90, and 150 layers respectively achieves 100% canary and JSON retention relative to FP16, yet KL plateaus at 0.12175, 0.17212, and 0.28452-0.30139. Meanwhile, Llama-3.2-3B-Instruct with 75 protected layers already triggers the est_bpw=6.03 >= 5.00 guardrail override. This proves that layer selection alone cannot break the AWQ_W4A16 KL floor once outlier_smooth saturates.
- **Recommended Action:** Prioritize implementing and benchmarking weight transforms from open hypotheses—specifically HYP-WEIGHT-2026-001 (mse_weight_clip), HYP-WEIGHT-2026-003 (act_col_reorder), HYP-LIT-2612_30560 (grasp_transform), and HYP-QUANT-2026-011 (recon_err_knapsack)—before expanding keep_8bit layers past 5.0 avg bpw.
- **Expected Impact:** Break the 0.12-0.30 KL plateau on Llama-3.2 and Qwen2.5 instruct models while keeping average bit-width under 5.0 bpw.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] TIES Merge Suffers 62.9% Abort Rate While Subspace-Projected Operators Remain Unused
- **Insight:** Area 2 has tested ties (35 runs, 62.9% abort rate) and only 2 dare_ties runs, while registered subspace_projected_ties has 0 runs and sp_lora_merge remains an unimplemented HIGH-priority plugin gap. Concurrently, super_weight_only (15 ledger runs, 0 promotions; literature best_kl=4.86116) remains registered despite repeated falsification, and several knapsack_skill_alpha runs suffered catastrophic KL collapse (15.14-15.20, canary=0.0).
- **Recommended Action:** Deprecate super_weight_only immediately, run baseline evaluations of subspace_projected_ties on existing qwen2/llama pairs, and implement sp_lora_merge for functional subspace decomposition prior to arithmetic merging.
- **Expected Impact:** Cut merge abort rate below 25% and prevent catastrophic KL divergence spikes (>15.0) caused by subspace interference.
- **Evidence IDs:** `sha:cbdc9fa, sha:f97582f, sha:04c5874, sha:28a14e0`

### [EFFICIENCY] R2 Quantization Traces Drop VRAM Estimates and Early Base Checkpoints Waste Budget
- **Insight:** When storage=cloudflare_r2 is active in 05_surgical_quant, estimated_vram_gb is logged as 0.0 (e.g., Llama-3.2-3B-Instruct and Qwen2.5-1.5B-Instruct traces) even though 05b_fast_eval measures 6.10 GB and 2.93 GB peak VRAM. Additionally, early/mid-training checkpoints like TinyLlama-step-50K-105b and 1195k achieve low KL (0.03217-0.06266) but abort with 0.0-0.0556 canary and 0.0-0.0625 JSON compliance because the FP16 base lacks those skills.
- **Recommended Action:** Fix estimated_vram_gb computation in the cloudflare_r2 branch of 05_surgical_quant, log strategy usage accurately so wanda_forward is not reported as UNUSED (run_count=0), and gate canary/JSON failure aborts on relative retention vs FP16 rather than absolute pass rate for non-instruct base models.
- **Expected Impact:** Restore pre-eval VRAM telemetry accuracy and eliminate false-positive abort loops on base/intermediate checkpoints.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [REGRESSION] Knapsack Selector Exhibits High Variance and Worse Mean KL Than Alpha-Only Baseline
- **Insight:** In ledger analytics, knapsack_skill_alpha (34 runs) achieved the sole promotion (sha=e0ab42e, KL=0.07997) but suffered 13 aborts and a mean KL of 2.07725 (skewed by KL=15.14-15.20 failures), whereas alpha_only (5 runs) maintained a stable mean KL of 0.08306 (just 0.00306 above gate) and 0.625 canary at 0.528 GB VRAM.
- **Recommended Action:** Audit why knapsack_skill_alpha produces KL>15 failures on specific checkpoints (likely unsmoothed attention/MLP norm mismatch or missing super-weight anchoring) and benchmark fisher_diag_knapsack and recon_err_knapsack directly against alpha_only.
- **Expected Impact:** Eliminate 15+ KL outliers and reduce quantization abort rate from 38.2% to under 15%.
- **Evidence IDs:** `sha:e0ab42e, sha:1fddc5d, sha:04c5874, sha:cbdc9fa`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement causal_circuit_knapsack (HYP-SKILL-2026-001) and recon_err_knapsack (HYP-QUANT-2026-011) in the layer_selector registry to replace pure skill-alpha heuristics.
- Implement weight_transform plugins grasp_transform (HYP-LIT-2612_30560), mse_weight_clip (HYP-WEIGHT-2026-001), and act_col_reorder (HYP-WEIGHT-2026-003) to overcome the AWQ_W4A16 + outlier_smooth KL floor.
- Implement sp_lora_merge (HIGH-priority pending plugin) and run subspace_projected_ties on existing model pairs to reduce the 62.9% TIES abort rate.
- Fix super-weight detection in 01b_skill_localization to use adaptive per-model outlier sharpness (MAD/z-score) with a sanity cap so Qwen2.5-0.5B/Qwen3-0.6B/TinyLlama-Chat do not emit 148-193 super weights with 0 causal circuits.
- Fix telemetry in 05_surgical_quant when storage=cloudflare_r2 so estimated_vram_gb is computed from layer bit-widths rather than logged as 0.0, and synchronize technique_usage_matrix logging so wanda_forward runs are counted.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate and block super_weight_only in the layer_selector policy so compute is no longer spent on a falsified selector.
- Require 01c_causal_patching alignment >= 0.25 or fallback to fisher/recon_err_knapsack when localization_causal_alignment is negative or null.
- Update 06_supervisor_decision quantization gate to allow promotion on base models using relative canary/JSON retention >= 0.90 vs FP16 rather than absolute canary/JSON thresholds, and abort early (at iter 2-3) if KL delta < 0.015 per step or est_bpw approaches 4.8.
- Enforce a hard block on further keep_8bit expansion when avg_bpw >= 4.75, routing the experiment to alternative weight_transform plugins instead of wasting iterations 4-5.

### Priority Model Families to Discover Next
`smollm (HuggingFaceTB/SmolLM3-3B and SmolLM3-3B-Base for modern <4B GQA architectures outside Llama/Qwen2.5-Qwen3).`, `gemma2 (unsloth/gemma-3-1b-it to test GeGLU and Gemma-3 outlier dynamics under surgical quantization).`, `phi3 (microsoft/Phi-4-mini-instruct to evaluate fused QKV/MLP projections under layer merging and AWQ_W4A16).`
