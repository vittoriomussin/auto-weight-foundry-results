# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-26T19:13:23.400666+00:00`
- **Factory Git SHA:** `b856676`
- **Experiments Reviewed:** `131`
- **Intermediate Trace Steps Inspected:** `430`

## Executive Summary
Across 131 experiments and 430 trace steps spanning llama (26 runs, 1 promoted, mean KL 0.10653) and qwen2 (105 runs, 4 promoted, mean KL 1.75655), all three research pillars exhibit actionable bottlenecks. In Area 1 (Interpretability), mean localization-to-causal alignment across 12 patched models is only 0.1702, with negative Spearman alignment on Qwen2.5-Math-1.5B (-0.4336) and early TinyLlama checkpoints (-0.3077), while 3 models lack causal patching entirely and show inflated super-weight counts (148-193 vs 9-16). In Area 2 (Layer Merging), TIES suffers a 62.9% abort rate while subspace_projected_ties remains unused (0 runs) and sp_lora_merge is unimplemented; trace logs also reveal 03_ortho_plan reporting 0.0 conflict/interference and recommending dare_ties while 04_merge ignores the recommendation and collapses canary pass rate to 0.0833 despite 0.0 KL. In Area 3 (Surgical Quantization), outlier_smooth clearly reduces KL on Llama-3.2-1B-Instruct (0.21868 to 0.12175) but was omitted on Qwen3-0.6B (aborted at KL 0.27628), while severe numerical regressions in recent Qwen2 SHAs pushed KL to 5.16-30.64 and promotion gates behaved inconsistently (promoting b2595c0 at 0.0 canary and 73fe9b8 at 0.08622 KL).

## Factory Version Comparisons (`factory_git_sha`)
- Top promoted SHAs (f71f9bb KL=0.04472 canary=0.75, ecab1b9 KL=0.06279 canary=0.75, e731742 KL=0.06405 canary=0.625) outperform mid-cycle baseline SHAs (e.g., 1d6a952 KL=0.29194, 4866998 KL=0.34165) by 4-7x in KL divergence while keeping VRAM between 0.526 and 1.632 GB.
- Recent regression SHAs (55331bf KL=5.15796, e2bea33 KL=8.36012, cdfdcef/de4818f KL=9.69539, e61b806 KL=10.40094, 615eb43 KL=13.41326, 7d9a525 KL=23.37887, 9654b79 KL=30.64146) represent a catastrophic 100-600x KL degradation relative to f71f9bb and ecab1b9.
- Several SHA pairs share identical eval metrics but differ in promotion status (ecab1b9 promoted vs 30511d0 unpromoted at KL=0.06279; 73fe9b8 promoted vs 6354da2 unpromoted at KL=0.08622; e731742 promoted vs 4360010 unpromoted at KL=0.06405), and b2595c0 was promoted despite mean_canary=0.0 (matching 87326bb).
- Early SHAs (48e905f, 4a44214, 5ec2c77, 6055ba6, 8db689b, adc2370, bcf2a8f, c2ce228, f239886, f425792, f4baf56) clustered around KL=4.85-4.99 due to super_weight_only and uncalibrated early quantization settings before knapsack_skill_alpha and outlier_smooth stabilized KL below 0.10.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Wanda-to-Causal Alignment and Uncalibrated Super-Weight Counts
- **Insight:** Mean Spearman alignment between 01b_skill_localization (wanda_forward) and 01c_causal_patching is only 0.1702 across 12 patched models, dropping to -0.4336 on Qwen/Qwen2.5-Math-1.5B, -0.3077 on TinyLlama-1.1B-step-50K-105b, and -0.0629 on TinyLlama-1.1B-intermediate-step-1195k-token-2.5T. Additionally, 3 profiled models (Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama/TinyLlama-1.1B-Chat-v1.0) skipped 01c_causal_patching and exhibit 148-193 super weights compared to 9-16 on the remaining 12 models, indicating a threshold calibration shift and a telemetry bug where technique_usage_matrix still logs wanda_forward as UNUSED (run_count=0).
- **Recommended Action:** Upgrade 01b_skill_localization to compute gradient-weighted or Hessian-scaled saliency (e.g., Wanda++ / second-order activation sensitivity) calibrated per block, enforce quantile-capped super-weight detection, require 01c_causal_patching before quantization, and fix telemetry registration for skill_localizer.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.50, eliminate 10x super-weight count outliers, and ensure protected layers match true causal circuits.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [INTERPRETABILITY] Weak Downstream Quantization Protection from Current Layer Selectors
- **Insight:** Selector ablation shows super_weight_only is falsified (mean KL 4.92335, canary 0.0) and alpha_only underperforms (mean KL 0.30526, 50% abort rate). Even knapsack_skill_alpha fails when interpretability alignment is negative or zero: TinyLlama-1.1B-step-50K-105b achieved KL=0.03217 with 93 layers in 8-bit yet scored 0.0 canary pass rate and 0.0625 JSON compliance, showing that ESD alpha plus misaligned Wanda saliency misses generation-critical attention/MLP projections.
- **Recommended Action:** Incorporate 01c_causal_patching recovery scores directly as primary utility weights in knapsack_skill_alpha and add explicit protection for lm_head, embed_tokens, and top-k causal attention output projections.
- **Expected Impact:** Prevent canary collapse (0.0-0.0556) in low-KL regimes and improve canary retention by >0.35 on small base/intermediate models.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [MERGE] High TIES Abort Rate, Ignored Ortho Plans, and Unused Subspace Operators
- **Insight:** Across 35 runs, the ties merge operator has a 62.9% abort rate, while subspace_projected_ties has 0 runs and sp_lora_merge remains unimplemented. In tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, 03_ortho_plan logged 0.0 conflict and 0.0 subspace interference and recommended dare_ties (density=0.75), yet 04_merge executed ties (density=0.7, slices=0), post-merge ESD (04b) showed zero spectral change (mean_alpha=2.4943, traps=48), and 05b_fast_eval reported KL=0.0 alongside canary=0.0833 and JSON=0.0.
- **Recommended Action:** Audit 03_ortho_plan task-vector delta computation (fix degenerate 0.0 conflict outputs), wire 04_merge to respect 03_ortho_plan recommendations, activate subspace_projected_ties, and implement the sp_lora_merge plugin.
- **Expected Impact:** Cut merge abort rate from 62.9% toward <25% and eliminate silent merge-to-eval mismatches where KL=0.0 masks 0.0833 canary collapse.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter2, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter4`

### [QUANTIZATION] Omitted outlier_smooth Transform on Qwen3 and AWQ Saturation on Llama-3.2
- **Insight:** Enabling outlier_smooth (36 runs, 25% abort rate, best KL 0.05468) outperforms identity (5 runs, 40% abort rate, best KL 0.20841). On Llama-3.2-1B-Instruct, adding outlier_smooth in iter2 reduced KL from 0.21868 to 0.19248 and down to 0.12175 by iter5, whereas Qwen3-0.6B ran 5 iterations with transforms=[] and aborted at KL=0.27628. However, even with outlier_smooth and 92/112 layers in 8-bit, Llama-3.2-1B-Instruct failed to reach KL<=0.08 under pure AWQ_W4A16.
- **Recommended Action:** Default weight_transform to outlier_smooth on iter1 when super_weights_count>0 or kurtosis is high, and implement the pending grasp_transform plugin plus Sink Rounding / NestMSQ literature methods to break the AWQ_W4A16 KL floor.
- **Expected Impact:** Reduce Qwen3 quantization KL by >40% and enable Llama-3.2-1B-Instruct to pass KL<=0.08 without keeping >80% of layers in 8-bit.
- **Evidence IDs:** `qwen__qwen3-0.6b_p1quant_iter2, qwen__qwen3-0.6b_p1quant_iter5, unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic KL Divergence Spikes (5.16 to 30.64) in Recent Qwen2 Revisions
- **Insight:** Two distinct numerical failure clusters appear in by_factory_git_sha for Qwen2 runs: an early cluster (SHAs 48e905f through f4baf56) stuck at KL ~4.85-4.99 with 0.0 canary at ~0.41 GB VRAM, and a recent severe regression cluster (SHAs 55331bf at KL=5.15796, e2bea33 at 8.36012, cdfdcef/de4818f at 9.69539, e61b806 at 10.40094, 615eb43 at 13.41326, 7d9a525 at 23.37887, and 9654b79 at 30.64146) all yielding 0.0 canary pass rate.
- **Recommended Action:** Bisect commits between ecab1b9/e731742 and 55331bf/9654b79 for quantization scaling, Qwen2/Qwen3 GQA/head-dim packing, or chat-template/tokenizer mismatches, and add a pre-eval NaN/logit-norm sanity check that aborts immediately if KL>1.5.
- **Expected Impact:** Eliminate catastrophic KL>5.0 quantization runs and prevent wasted eval cycles on numerically corrupted checkpoints.
- **Evidence IDs:** `qwen__qwen3-0.6b_p1quant_iter2, qwen__qwen3-0.6b_p1quant_iter5`

### [REGRESSION] Inconsistent Promotion Gate Enforcement and Duplicate SHA Evaluations
- **Insight:** Promotion criteria are applied inconsistently across SHAs: b2595c0 was promoted with mean_kl=0.05468 and mean_canary=0.0, and 73fe9b8 was promoted with mean_kl=0.08622 (>0.08 threshold) and mean_canary=0.625, while unsloth__llama-3.2-1b-instruct_p1quant_iter5 was aborted at canary=0.625 and KL=0.12175. Furthermore, identical metrics recur across SHAs with divergent outcomes (e.g., ecab1b9 promoted vs 30511d0 not promoted at KL=0.06279, canary=0.75; 73fe9b8 promoted vs 6354da2 not promoted at KL=0.08622).
- **Recommended Action:** Enforce deterministic policy gates in 06_supervisor_decision requiring both KL<=0.08 and canary>=fp16_baseline (or >=0.85) before promotion, and hash model+config+transform state to skip redundant re-runs.
- **Expected Impact:** Prevent broken 0.0-canary models from being promoted as baselines and eliminate duplicate SHA experiments.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

### [EFFICIENCY] Layer-Protection Bloat, Evaluation Latency Spikes, and Missing Early Stopping
- **Insight:** Iterative retries escalate protected 8-bit layers up to 92/112 on Llama-3.2-1B-Instruct (raising VRAM from 1.37GB to 1.61GB while throughput remains 5.64-11.0 tok/s) and fail to stop early when canary stays at 0.0 (TinyLlama-1.1B-step-50K) or degrades (TinyLlama-1.1B-Chat-v1.0 dropping to 0.0625 canary). Meanwhile, 05b_fast_eval took 808.087s on Llama-3.2-1B-Instruct iter1 vs 83.95-131.86s on subsequent iterations.
- **Recommended Action:** Cap keep_8bit_count at <=50% of linear layers before switching weight_transform/quantizer, trigger immediate early-abort when canary remains 0.0 after 2 iterations or drops on an FP16-capable baseline, and cache FP16 reference logits across iterations to cut 05b_fast_eval latency.
- **Expected Impact:** Save 35-50% GPU hours per failed quantization trajectory and stabilize fast-eval throughput below 100s per iteration.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Upgrade 01b_skill_localization from plain wanda_forward to gradient/Hessian-weighted activation saliency and enforce percentile-bounded super-weight thresholding so super_weights_count stays calibrated (9-20) across Qwen2, Qwen3, and TinyLlama.
- Fix technique_usage_matrix telemetry tracking for skill_localizer (wanda_forward currently reports run_count=0) and block downstream 04_merge/05_surgical_quant if 01c_causal_patching is missing.
- Modify knapsack_skill_alpha to weight layers primarily by 01c_causal_patching recovery delta rather than ESD alpha alone, and explicitly include attention out_proj/lm_head sensitivity.
- Fix 03_ortho_plan task-vector interference calculation (preventing degenerate 0.0 conflict scores) and force 04_merge to honor the operator and density selected by 03_ortho_plan.
- Implement and register the two HIGH-priority missing plugins: sp_lora_merge (merge_operator) and grasp_transform (weight_transform), and activate subspace_projected_ties in merge sweeps.
- Bisect and fix the Qwen2 quantization scaling/packing regression introduced in SHAs 55331bf-9654b79, and cache FP16 baseline logits in 05b_fast_eval to eliminate 808s iter1 bottlenecks.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only and alpha_only selectors in policy_quant.md and require localization_causal_alignment >= 0.30 before trusting skill-protected layer schedules.
- Mandate outlier_smooth (or grasp_transform once implemented) on iteration 1 of surgical quantization instead of defaulting to transforms=[].
- Enforce strict promotion invariants in 06_supervisor_decision: block promotion whenever canary_pass_rate == 0.0 or kl_divergence_vs_fp16 > 0.08, and remove non-deterministic promotion overrides.
- Add an early-abort rule in policy_quant.md when KL > 1.5 (catastrophic numerical failure) or when canary_pass_rate stays at 0.0 across 2 consecutive iterations, and cap protected 8-bit layers at 50% of model blocks.
- Require subspace_projected_ties or sp_lora_merge before retrying ties on model pairs with abort_rate > 0.30, and check FP16 canary baselines (noting Llama-3.2-1B-Instruct FP16 canary was 0.50) to calibrate relative retention targets.

### Priority Model Families to Discover Next
`qwen2 (include Qwen/Qwen2.5-3B-Instruct and Qwen/Qwen2.5-Coder-3B-Instruct to verify scaling and fix 55331bf-9654b79 regressions, plus Qwen/Qwen3-0.6B-Base with 01c patching enabled for HYP-LIT-2611_39201/2612_21533/2612_30560).`, `llama (complete HYP-QUANT-2026-004 and add unsloth/Llama-3.2-3B-Instruct to test whether 3B models avoid 1B canary collapse).`, `smollm2 / smollm3 (HuggingFaceTB/SmolLM2-1.7B-Instruct and HuggingFaceTB/SmolLM3-3B from known_model_ids to validate interpretability and quantization policies beyond Llama/Qwen2).`, `phi3 (microsoft/Phi-3.5-mini-instruct from known_model_ids to test GQA/fused-QKV sensitivity under surgical quantization and subspace merging).`, `gemma2 / gemma3 (unsloth/gemma-2-2b-it and unsloth/gemma-3-1b-it from known_model_ids to test high-outlier architectures with outlier_smooth and GRASP).`
