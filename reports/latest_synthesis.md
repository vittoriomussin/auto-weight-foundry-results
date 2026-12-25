# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-25T17:51:26.116495+00:00`
- **Factory Git SHA:** `2172ddf`
- **Experiments Reviewed:** `119`
- **Intermediate Trace Steps Inspected:** `398`

## Executive Summary
Across 119 logged experiments (105 with traces, 398 trace steps) spanning 15 profiled models in llama and qwen2, the foundry achieved 4 promotions with best KL values of 0.03217 (llama) and 0.04472 (qwen2), but exhibits severe bottlenecks across all three research pillars. In Area 1 (Interpretability), mean localization-causal alignment between 01b Wanda saliency and 01c causal patching is critically low (0.1702 across 12 patched models, with negative correlations down to -0.4336 on Qwen2.5-Math-1.5B), while 3 models lacked 01c patching entirely and suffered super-weight explosion (148 to 193 super weights vs 9 to 16 elsewhere). In Area 2 (Layer Merging), TIES has a 62.9% abort rate, dare_ties has only 2 runs, subspace_projected_ties remains unused despite being registered, and sp_lora_merge is an unimplemented high-priority plugin gap; duplicate 01a/03 trace steps and ignored ortho_plan recommendations (dare_ties recommended, ties executed) were observed. In Area 3 (Surgical Quantization), only AWQ_W4A16 is tested (no GGUF Q4_K_M or grasp_transform yet), outlier_smooth clearly outperforms identity transforms yet is omitted on iter=1..5 runs for Qwen3-0.6B and TinyLlama, supervisor abort logic penalizes raw canary scores even when FP16 retention is 100% (unsloth/Llama-3.2-1B-Instruct), and recent SHAs (e.g., 9654b79, 7d9a525, 615eb43) show severe KL regressions up to 30.64.

## Factory Version Comparisons (`factory_git_sha`)
- Promoted baseline SHAs 73fe9b8 (KL=0.08622, canary=0.625, VRAM=0.704GB), ecab1b9 (KL=0.06279, canary=0.75, VRAM=0.612GB), f71f9bb (KL=0.04472, canary=0.75, VRAM=1.632GB), and b2595c0 (KL=0.05468, canary=0.0, VRAM=1.508GB) establish the current Pareto frontier for AWQ_W4A16 with outlier_smooth and knapsack_skill_alpha.
- High-performing non-promoted SHAs c55a526 (KL=0.04472, canary=0.75), 36d8d13 (KL=0.0579, canary=0.75), and 8a4a493 (KL=0.08085, canary=0.75, VRAM=0.597GB) closely match promoted quality and warrant promotion eligibility review.
- Early/unsmoothed super_weight_only SHAs (48e905f, 4a44214, 5ec2c77, 6055ba6, 8db689b, adc2370, bcf2a8f, c2ce228, f239886, f425792, f4baf56) consistently collapsed to KL 4.85-4.99 and canary 0.0 at ~0.41GB VRAM, confirming super_weight_only falsification.
- Recent cluster SHAs 55331bf (KL=5.15796), e2bea33 (KL=8.36012), cdfdcef (KL=9.69539, aborted), de4818f (KL=9.69539), e61b806 (KL=10.40094), 615eb43 (KL=13.41326, VRAM=2.891GB), 7d9a525 (KL=23.37887), and 9654b79 (KL=30.64146) represent an acute quantization/eval regression compared to mid-series SHAs (e.g., 73fe9b8, f71f9bb) and must be isolated from current head 2172ddf.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak and Negative Localization-Causal Alignment Undermines Skill-Guided Protection
- **Insight:** Mean Spearman alignment between 01b Wanda saliency and 01c causal recovery across 12 patched models is 0.1702, with negative alignment on Qwen/Qwen2.5-Math-1.5B (-0.4336), TinyLlama-1.1B-step-50K-105b (-0.3077), and TinyLlama-1.1B-intermediate-step-1195k (-0.0629), and near-zero alignment on Qwen2.5-1.5B and Qwen2.5-Coder-1.5B-Instruct (0.0839). Downstream quantization confirms the disconnect: TinyLlama-1.1B-step-50K reached KL=0.03217 with 93 protected layers yet retained 0.0 canary pass rate, while even the highest-aligned model (unsloth/Llama-3.2-1B-Instruct, 0.4965) still failed the 0.08 KL target after protecting 92 layers.
- **Recommended Action:** Upgrade 01b skill_localizer beyond raw Wanda forward magnitudes to gradient-weighted or Hessian-aware attribution, integrate 01c causal recovery scores directly into knapsack_skill_alpha layer weights, and fix usage-matrix telemetry where wanda_forward reports run_count=0 despite executing in 01b.
- **Expected Impact:** Raises mean localization_causal_alignment above 0.50 and improves canary retention per protected 8-bit layer.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [INTERPRETABILITY] Super Weight Explosion and Missing Causal Patching on Base/Instruct Boundary Models
- **Insight:** Three of the 15 profiled models (Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, and TinyLlama/TinyLlama-1.1B-Chat-v1.0) have null localization_causal_alignment and causal_critical_count=0, and those exact three models exhibit extreme Super Weight counts of 162, 193, and 148 respectively, compared to 9 to 16 super weights on all other 12 models. Lack of Super Weight sharpness and skipped 01c causal patching prevent targeted protection during quantization and merging.
- **Recommended Action:** Enforce adaptive outlier-thresholding (z-score or top-k per layer cap) in 01b super-weight detection so Super Weights remain sparse and sharp, and require 01c_causal_patching completion before any model enters 04_merge or 05_surgical_quant.
- **Expected Impact:** Eliminates unpatched models in quantization/merge pipelines and prevents diffuse protection budgets from wasting VRAM.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [MERGE] High TIES Abort Rate, Ignored Ortho Plans, and Missing Subspace Projection Operators
- **Insight:** The ties merge operator has a 62.9% abort rate across 35 runs, while dare_ties has only 2 runs (0% abort) and subspace_projected_ties has 0 runs despite being registered; sp_lora_merge remains unimplemented. In tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, 03_ortho_plan computed conflict=0.0 and recommended dare_ties (density=0.75), yet 04_merge ignored the plan and executed ties (density=0.7, slices=0), producing identical pre- and post-merge ESD metrics (mean_alpha=2.4943, traps=48) alongside near-zero canary (0.0833) and JSON compliance (0.0).
- **Recommended Action:** Wire 04_merge to respect 03_ortho_plan operator/density recommendations, implement sp_lora_merge in the transformers runtime, execute queued subspace_projected_ties and dare_ties hypotheses (HYP-MERGE-2026-004 and HYP-MERGE-2026-005), and investigate why slice_count=0 merges fail canary evaluation despite KL=0.0.
- **Expected Impact:** Reduces merge abort rates below 25% and unlocks subspace-projected merging to curb interference.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [QUANTIZATION] Omission of Promoted outlier_smooth Transform and Decreasing Protection Budgets Across Retries
- **Insight:** Across 36 runs, outlier_smooth is PROMOTED with a 25% abort rate and best KL of 0.05468 versus 40% abort rate and 0.20841 best KL for identity. However, Qwen3-0.6B (iter 2 to 5), TinyLlama-1.1B-Chat-v1.0 (iter 1 to 3), and TinyLlama-1.1B-intermediate (iter 1 to 2) ran with transforms=[] and aborted. Additionally, TinyLlama-1.1B-Chat-v1.0 shrank keep_8bit_count from 91 down to 56 and 46 across iterations 1 to 3, worsening KL from 0.12449 to 0.16364.
- **Recommended Action:** Default outlier_smooth on from iteration 1 in 05_surgical_quant for AWQ_W4A16, enforce monotonic non-decreasing keep_8bit_count on RETRY_QUANT_WITH_PROTECTED_LAYERS, implement grasp_transform, and run GGUF Q4_K_M comparisons (HYP-QUANT-2026-005).
- **Expected Impact:** Prevents wasted early retry iterations, stabilizes monotonic KL convergence, and reduces qwen2/llama abort rates.
- **Evidence IDs:** `qwen__qwen3-0.6b_p1quant_iter2, qwen__qwen3-0.6b_p1quant_iter5, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3, unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter2`

### [REGRESSION] Severe KL Divergence Explosions Across Multiple Factory Git SHAs
- **Insight:** Two distinct KL regression clusters appear in by_factory_git_sha: first, super_weight_only / unsmoothed runs (SHAs 48e905f, 4a44214, 5ec2c77, 6055ba6, 8db689b, adc2370, bcf2a8f, c2ce228, f239886, f425792, f4baf56) exhibit KL between 4.85 and 4.99 with 0.0 canary; second, high-VRAM or qwen2 runs (SHAs 55331bf, e2bea33, cdfdcef, de4818f, e61b806, 615eb43, 7d9a525, 9654b79) explode to KL 5.16 through 30.64 with near-zero canary, pulling qwen2 mean_kl up to 1.94165 (vs 0.10653 for llama).
- **Recommended Action:** Deprecate super_weight_only immediately, add an automatic pre-eval logit sanity / KL circuit-breaker after 05_surgical_quant to bisect commits between promoted SHAs (ecab1b9, f71f9bb, 73fe9b8, b2595c0) and regressed SHAs (e2bea33..9654b79), and audit scale/zero-point packing in AWQ_W4A16.
- **Expected Impact:** Eliminates catastrophic >5.0 KL regressions and restores qwen2 mean KL below 0.15.
- **Evidence IDs:** `qwen__qwen3-0.6b_p1quant_iter2`

### [EFFICIENCY] Duplicate Trace Steps, Raw-vs-Retention Supervisor Aborts, and Uncalibrated Fast-Eval Timing
- **Insight:** Operational telemetry reveals three workflow inefficiencies: (1) tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1 executed 01a_svd_audit and 03_ortho_plan twice in the same iteration; (2) unsloth__llama-3.2-1b-instruct achieved 100% canary and JSON retention relative to FP16 (canary=0.625 vs fp16=0.5, ret=1.0; JSON=0.8, ret=1.0) at 1.6057 GB VRAM, yet was aborted by the supervisor for raw canary_pass_rate < 0.85; and (3) fast_eval latency varies wildly from 0.0s (logged on TinyLlama/Qwen3 runs) to 808.087s (unsloth/Llama-3.2-1B-Instruct iter 1).
- **Recommended Action:** Deduplicate step execution per (exp_id, iter, step_name) via cache keys, update 06_supervisor_decision gating to evaluate FP16-relative retention alongside absolute canary thresholds, and standardize fast_eval timing instrumentation.
- **Expected Impact:** Eliminates redundant SVD/ortho compute, prevents false-negative aborts on low-FP16-baseline models, and stabilizes pipeline throughput.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement sp_lora_merge (merge_operator) and grasp_transform (weight_transform) plugins for the transformers runtime to close both HIGH-priority pending plugin gaps.
- Upgrade 01b_skill_localization to compute gradient-weighted or Hessian-scaled activation saliency instead of pure Wanda forward norms, add per-layer z-score/top-k caps to prevent 148-193 super-weight explosions, and record wanda_forward / localizer usage properly in technique_usage_matrix.
- Update knapsack_skill_alpha in 05_surgical_quant to fuse 01c causal recovery scores with ESD alpha and skill sensitivity, and enforce monotonic non-decreasing keep_8bit_count across retry iterations.
- Fix 04_merge to consume 03_ortho_plan operator and density outputs (dare_ties / subspace_projected_ties) rather than hard-coding ties, and fix step idempotency so 01a_svd_audit and 03_ortho_plan do not run twice in the same iteration.
- Add GGUF Q4_K_M quantization backend support in 05_surgical_quant to unblock HYP-QUANT-2026-005 and reduce AWQ_W4A16 single-method bias.
- Instrument a deterministic regression check comparing SHA 9654b79/7d9a525/615eb43 against f71f9bb/ecab1b9 to fix the >5.0 KL divergence explosion.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only and demote alpha_only in policy_quant.md and layer_selector routing, keeping knapsack_skill_alpha as the primary selector.
- Mandate outlier_smooth (or grasp_transform once implemented) starting at iteration 1 of surgical quantization rather than waiting for iteration 2 retries.
- Update policy_supervisor / 06_supervisor_decision to gate on FP16-relative canary and JSON retention (e.g., retention >= 0.90) when the FP16 baseline is below 0.85, preventing false aborts like unsloth/Llama-3.2-1B-Instruct.
- Enforce a hard pipeline gate requiring completed 01c_causal_patching (non-null localization_causal_alignment) before any model is scheduled for 04_merge or 05_surgical_quant.
- Require immediate abort-on-KL-spike (KL > 1.0 on iter 1) to save compute during catastrophic quantization regressions.

### Priority Model Families to Discover Next
`smollm (HuggingFaceTB/SmolLM2-1.7B-Instruct, SmolLM2-360M-Instruct, SmolLM3-3B)`, `phi (microsoft/Phi-3.5-mini-instruct, microsoft/Phi-3-mini-4k-instruct)`, `gemma (unsloth/gemma-2-2b-it, unsloth/gemma-3-1b-it)`, `qwen3 (split Qwen/Qwen3-0.6B and Qwen/Qwen3-0.6B-Base out of qwen2 into a dedicated qwen3 family)`, `llama (expand to unsloth/Llama-3.2-3B-Instruct and complete open llama hypotheses)`
