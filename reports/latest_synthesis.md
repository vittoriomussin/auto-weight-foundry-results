# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T10:48:11.652497+00:00`
- **Factory Git SHA:** `a63d495`
- **Experiments Reviewed:** `170`
- **Intermediate Trace Steps Inspected:** `540`

## Executive Summary
Across 170 logged experiments (540 trace steps) on 19 profiled models exclusively in the llama and qwen2 families, only 7 runs were promoted (4.1% promotion rate) while 30 aborted, with mean KL divergence heavily skewed by qwen2 outliers (mean KL 1.81705 vs llama 0.11235). Pillar 1 (Interpretability) is the primary upstream bottleneck: mean localization-to-causal alignment is only 0.1123 across 16 patched models, 3 models lack causal patching entirely with anomalous 148-193 super weight counts, and the newer backward_atp localizer yields near-zero or negative alignment (-0.1049 on Llama-3.2-3B-Instruct, 0.0559 on Qwen2.5-1.5B-Instruct). Pillar 2 (Merging) remains under-explored and fragile, with TIES suffering a 62.9% abort rate over 35 runs and subspace_projected_ties sitting unused despite sp_lora_merge being a high-priority plugin gap. Pillar 3 (Surgical Quantization) hits a persistent AWQ W4A16 KL floor (>0.08 gate) on Llama-3.2-1B-Instruct (0.12175), Llama-3.2-3B-Instruct (0.17004), and Qwen2.5-1.5B-Instruct (0.28452) even after protecting 90-150 layers in 8-bit, underscoring the need for Fisher-diagonal knapsack selection, MSE weight clipping, and GRASP nullspace transforms. All 10 pending backlog models are recent general base, instruct, or coding models under 7B and should be retained to break the llama/qwen2 monoculture.

## Factory Version Comparisons (`factory_git_sha`)
- Promoted revisions f71f9bb (KL=0.04472, canary=0.75, 1.632GB), b2595c0 (KL=0.05468, canary=0.0, 1.508GB), 6aeaac2 (KL=0.05789, canary=0.25, 2.093GB), 617ab26 (KL=0.06177, canary=0.5, 2.094GB), ecab1b9 (KL=0.06279, canary=0.75, 0.612GB), e731742 (KL=0.06405, canary=0.625, 0.526GB), and 73fe9b8 (KL=0.08622, canary=0.625, 0.704GB) demonstrate that outlier_smooth plus knapsack_skill_alpha can meet or approach the 0.08 KL gate on smaller/older models.
- Catastrophic regression revisions 9654b79 (KL=30.64146), 7d9a525 (KL=23.37887), 172c2c6/d354ecd (KL=15.16615), 4ab6036 (KL=14.80087), 615eb43 (KL=13.41326), e61b806 (KL=10.40094), cdfdcef/de4818f (KL=9.69539), and e2bea33 (KL=8.36012) suffered complete model collapse (0.0 canary).
- Recent localizer/R2 revisions 3e02471/d7148e9 improved 01b_skill_localization throughput by >10x (13-40s vs 419-686s) via backward_atp, but localization_causal_alignment dropped sharply (-0.1049 and 0.0559 vs 0.37-0.50 with wanda_forward) and 05_surgical_quant SHAs d307967..fdd32b3 and 18b03d5..fe38962 logged estimated_vram_gb=0.0 while failing the 0.08 KL gate across all 5 iterations.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak and Negative Localization-to-Causal Alignment Undermines Downstream Protection
- **Insight:** Mean localization-causal Spearman alignment across 16 models is 0.1123, with severe negative correlations on math specialists (Qwen2.5-Math-1.5B at -0.4336, Qwen2.5-Math-1.5B-Instruct at -0.5315) and checkpoints (TinyLlama-step-50K at -0.3077). Although backward_atp cut 01b runtime from 419-686s to 13-40s, its alignment degraded to -0.1049 on Llama-3.2-3B-Instruct and 0.0559 on Qwen2.5-1.5B-Instruct while patching only 7 of 8 localized skills, whereas wanda_forward reached 0.4965 on Llama-3.2-1B-Instruct and 0.4755 on Qwen2.5-Coder-0.5B.
- **Recommended Action:** Audit backward_atp gradient/hook scaling and missing 8th skill in 01c_causal_patching; combine Wanda saliency with empirical Fisher-diagonal sensitivity and causal-circuit weights (HYP-SKILL-2026-001) instead of relying on uncalibrated forward or backward scores alone.
- **Expected Impact:** Raise mean_localization_causal_alignment above 0.45 and prevent knapsack_skill_alpha from misallocating 8-bit protection budgets to non-causal layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1`

### [INTERPRETABILITY] Super Weight Detection Spikes and Missing Causal Patching on Three Models
- **Insight:** Three of 19 profiled models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) have causal_critical_count=0, null localization_causal_alignment, and 148-193 detected super weights compared to 9-20 across all other 16 models. Meanwhile, super_weight_only selection was falsified with 4.92335 mean KL and 0.0 canary pass rate.
- **Recommended Action:** Fix super-weight outlier thresholding (use relative per-layer z-score/kurtosis spike detection instead of an unnormalized threshold), backfill 01c_causal_patching for the 3 missing models, and deprecate super_weight_only selector.
- **Expected Impact:** Eliminate false-positive super weight inflation and ensure complete interpretability coverage across all profiled models.
- **Evidence IDs:** `Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama/TinyLlama-1.1B-Chat-v1.0, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3`

### [QUANTIZATION] AWQ W4A16 Hits a Persistent KL Floor Above 0.08 Despite Massive 8-Bit Layer Protection
- **Insight:** Recent instruct runs achieved 100% canary and JSON retention relative to FP16 but repeatedly aborted at MAX_ITERATIONS=5 due to KL divergence exceeding 0.08: Llama-3.2-1B-Instruct stalled at KL=0.12175 (92 protected layers), Llama-3.2-3B-Instruct stalled at KL=0.17212 (90 protected layers), and Qwen2.5-1.5B-Instruct stalled at KL=0.30139 (150 of 196 layers protected). Simply expanding keep_8bit_count via knapsack_skill_alpha exhibits diminishing returns because quantization error in unclipped/untransformed 4-bit layers and vocabulary/output projections dominates KL.
- **Recommended Action:** Implement and evaluate HYP-WEIGHT-2026-001 (per-channel mse_weight_clip), HYP-QUANT-2026-009 (fisher_diag_knapsack), HYP-QUANT-2026-008 (8-bit vocab/lm_head projection protection), and grasp_transform (HYP-LIT-2612_30560) before escalating keep_8bit_count beyond 50% of layers.
- **Expected Impact:** Break the 0.12-0.30 KL floor on Llama-3.2 and Qwen2.5 Instruct models while keeping keep_8bit_count below 40% for higher compression.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] High TIES Merge Abort Rate and Unexercised Subspace Projection Operators
- **Insight:** Across 35 TIES merge runs, the abort rate is 62.9% despite achieving a best KL of 0.03217 on llama, indicating severe sign/subspace interference and ESD alpha degradation across heterogeneous checkpoints. DARE-TIES was tested only twice (best KL 0.15134), subspace_projected_ties has 0 runs, and sp_lora_merge remains unimplemented.
- **Recommended Action:** Implement sp_lora_merge as a transformers merge_operator plugin, activate subspace_projected_ties experiments comparing ESD alpha preservation and orthogonality against ties, and run cross-family merge baselines beyond llama and qwen2.
- **Expected Impact:** Reduce merge abort rate from 62.9% below 25% while preserving ESD heavy-tail exponents (alpha between 2.0 and 4.0) and task-vector orthogonality.
- **Evidence IDs:** `ties_aggregate_35_runs, dare_ties_aggregate_2_runs`

### [REGRESSION] Catastrophic KL Divergence Spikes in Historical Qwen2 Quantization Revisions
- **Insight:** Several factory revisions produced catastrophic KL divergence (8.36 to 30.64) with 0.0 canary pass rate, inflating qwen2 mean KL to 1.81705 across 132 experiments. Additionally, alpha_only underperformed (best KL 0.30526, 50% abort) and early TinyLlama quant runs aborted with 0.0 canary even when KL was 0.03217-0.06266 (KL-canary decoupling on small base checkpoints).
- **Recommended Action:** Add an automated pre-eval sanity check (logit NaN/Inf and perplexity bound) and enforce pre-quant weight_transform (outlier_smooth or grasp_transform) in the supervisor policy; calibrate canary prompts separately for non-instruct base models so 0.0 FP16 canary baselines do not trigger false failures.
- **Expected Impact:** Prevent wasted evaluation cycles on collapsed 0-canary checkpoints and stabilize qwen2 mean KL below 0.25.
- **Evidence IDs:** `sha:9654b79, sha:7d9a525, sha:172c2c6, sha:d354ecd, sha:4ab6036, sha:615eb43`

### [EFFICIENCY] Cloudflare R2 Storage Zeroes Out Estimated VRAM Telemetry During Quantization
- **Insight:** In all recent runs using storage=cloudflare_r2 (shas d307967 through fdd32b3 and 18b03d5 through fe38962), step 05_surgical_quant logged estimated_vram_gb=0.0, whereas 05b_fast_eval measured peak_vram_gb=6.10GB (Llama-3.2-3B) and 2.93GB (Qwen2.5-1.5B). Also, unsloth/Llama-3.2-1B duplicates NousResearch/Llama-3.2-1B and unsloth/gemma-3-1b-it is tagged as family gemma2 in backlog metadata.
- **Recommended Action:** Fix VRAM estimation in 05_surgical_quant to compute tensor footprint from model state_dict metadata rather than local disk file size when storage=cloudflare_r2, and fix Gemma-3 family classification in auto-discovery.
- **Expected Impact:** Restore accurate pre-eval VRAM budget enforcement for remote R2 artifacts and clean family-level analytics for Gemma-3.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix backward_atp in 01b_skill_localization to normalize per-layer gradient magnitudes and ensure all 8 skills are included in 01c_causal_patching (currently skills_patched=7.0 vs skills_count=8.0), and implement hybrid Fisher-Wanda-Causal scoring.
- Normalize Super Weight detection thresholds per-layer (median + k*MAD) and run missing 01c_causal_patching for Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, and TinyLlama/TinyLlama-1.1B-Chat-v1.0.
- Implement high-priority literature plugins: grasp_transform (weight_transform via target-aware nullspace selection), mse_weight_clip (per-channel MSE clipping), fisher_diag_knapsack (layer_selector), and sp_lora_merge (merge_operator).
- Fix estimated_vram_gb=0.0 bug in 05_surgical_quant when storage=cloudflare_r2 by computing parameter byte sizes directly from quantized tensor shapes/dtypes.
- Fix model family mapping in auto-discovery so unsloth/gemma-3-1b-it is registered under gemma3 rather than gemma2.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only and alpha_only layer selectors in supervisor policy; require knapsack_skill_alpha or fisher_diag_knapsack with mandatory outlier_smooth or grasp_transform.
- Update Quantization Retry Policy to trigger weight_transform switches (outlier_smooth + mse_weight_clip or grasp_transform) and explicit 8-bit protection of embed_tokens/lm_head after iteration 2 if KL stays >0.12, rather than blindly expanding keep_8bit_count up to 150 layers.
- Enforce a supervisor fast-fail rule on Merge experiments: schedule subspace_projected_ties or sp_lora_merge whenever ties aborts or pre-merge ESD pct_alpha_lt_2 exceeds 30%.
- Require relative canary retention >=0.90 vs FP16 baseline (rather than raw canary pass rate) on base pre-trained checkpoints where FP16 canary pass rate is near 0.0.
- Temporarily halt new llama/qwen2 backlog additions and prioritize non-llama/qwen2 architectures (gemma3, smollm3, phi4/phi3) to satisfy cross-family coverage.

### Priority Model Families to Discover Next
`gemma3`, `smollm3`, `phi3`, `qwen3`
