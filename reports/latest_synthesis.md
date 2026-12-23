# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-23T05:26:23.156740+00:00`
- **Factory Git SHA:** `9b841ca`
- **Experiments Reviewed:** `105`
- **Intermediate Trace Steps Inspected:** `332`

## Executive Summary
Across 105 logged experiments (89 with trace histories totaling 332 trace steps) spanning 14 profiled models in llama and qwen2, Auto-Weight-Foundry has achieved 4 promotions with best KL divergences of 0.03217 (llama) and 0.04472 (qwen2), while early catastrophic quantization failures (KL ~ 4.94) have been eliminated in recent revisions. However, three systemic bottlenecks limit research velocity across all three pillars: (1) Area 1 interpretability suffers from weak localization-to-causal alignment (mean Spearman 0.1112 across 11 patched models, negative on Qwen2.5-Math-1.5B at -0.4336 and TinyLlama-50K at -0.3077), missing causal patching on 3 models, and uncalibrated Super Weight counts (148-193 vs 9-16); (2) Area 2 merging shows zero-conflict degenerate plans (conflict=0.0, slices=0, identical pre/post-merge ESD metrics) and zero coverage of Subspace-Projected TIES or Gated Task Arithmetic; and (3) Area 3 surgical quantization exhibits a 20% abort rate under knapsack_skill_alpha due to missing outlier_smooth transforms on Qwen3, non-monotonic keep_8bit_count schedules on retries, and rigid absolute KL/canary gates that abort 100%-retention candidates like Llama-3.2-1B-Instruct while promoting a zero-canary run (sha=b2595c0).

## Factory Version Comparisons (`factory_git_sha`)
- Early super_weight_only / legacy quant SHAs (93d573e..6055ba6, e.g. f239886, 48e905f, 8db689b): catastrophic KL=4.85-4.99 and canary=0.0 at ~0.40-0.44GB VRAM.
- Mid-stage merge/FP16 baseline SHAs (b50f469, cc5cf19, bd647ef, 3ec6822): KL=0.0, canary=0.0833-0.4375, high VRAM=1.15-3.59GB.
- Intermediate knapsack_skill_alpha SHAs without outlier_smooth (cdee3d0..81b2f38): KL improved to 0.12-0.44 and canary to 0.08-0.50, but suffered high abort rates (e.g., 630c75f, 8180c53, 9d5991c, f3826f2).
- Recent outlier-smoothed / promoted SHAs (c55a526/f71f9bb, 6354da2/73fe9b8, 30511d0/ecab1b9, 87326bb/b2595c0): achieved KL=0.04472-0.08622 and 4 promotions with canary up to 0.75 at 0.61-1.63GB VRAM, though 0dccf68 (KL=0.12175, canary=0.625) and 10f1f3e (KL=0.03217, canary=0.0) highlight remaining gating calibration gaps.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak Wanda-to-Causal Alignment and Stale Super Weight Calibration
- **Insight:** Mean localization_causal_alignment is only 0.1112 across 11 causally patched models, dropping to -0.4336 on Qwen2.5-Math-1.5B, -0.3077 on TinyLlama-1.1B-step-50K-105b, and -0.0629 on TinyLlama-1.1B-intermediate-1195k, whereas Llama-3.2-1B-Instruct reaches 0.4965. Furthermore, 3 models (Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) have null causal alignment (0 critical circuits) and inflated Super Weight counts of 148 to 193 compared to 9 to 16 on newer runs, starving knapsack_skill_alpha of valid causal circuits and contributing to Qwen3-0.6B stalling at KL=0.27628 even with 94 protected layers.
- **Recommended Action:** Backfill 01c_causal_patching and recalibrate Super Weight kurtosis/outlier thresholds on Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0; replace raw wanda_forward layer saliency in 01b_skill_localization with activation-gradient/Hessian-weighted circuit scoring (or direct 01c causal recovery ranking) when Spearman alignment falls below 0.30.
- **Expected Impact:** Raises mean localization_causal_alignment above 0.45 and ensures knapsack_skill_alpha protects genuinely causal MLP/attention blocks rather than noisy high-norm weights.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1, qwen__qwen3-0.6b_p1quant_iter5`

### [MERGE] Degenerate Merge Orthogonality Plans and Unchanged Post-Merge ESD
- **Insight:** In tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, 03_ortho_plan reported overall_conflict_score=0.0, mean_sign_conflict_rate=0.0, mean_subspace_interference=0.0, and skill_comp=None across 155 matrices, then 04_merge ignored the dare_ties (density=0.75) recommendation in favor of ties (density=0.7, slices=0). Post-merge 04b_post_merge_svd_audit reported identical ESD statistics to pre-merge (mean_alpha=2.4943, pct_alpha_lt_2=31.17, traps=48) and 05b_fast_eval reported KL=0.0 with canary=0.0833, indicating either a self-merge/no-op donor delta or stale cached ESD artifacts.
- **Recommended Action:** Enforce non-empty donor task-vector validation before 03_ortho_plan, bind 04_merge method/density directly to the ortho plan output, force fresh WeightWatcher SVD computation on the merged tensor state in 04b_post_merge_svd_audit, and execute HYP-MERGE-2026-004 (Subspace-Projected TIES) and HYP-LIT-2612_30663 (Gated Task Arithmetic) across llama and qwen2.
- **Expected Impact:** Eliminates wasted no-op merge cycles, surfaces true subspace interference metrics, and unlocks multi-skill merge gains without ESD tail collapse.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter2`

### [QUANTIZATION] Outlier Smoothing Omission and Non-Monotonic Protected Layer Schedules
- **Insight:** Enabling transforms=['outlier_smooth'] alongside monotonic keep_8bit_count expansion on Llama-3.2-1B-Instruct reduced KL monotonically from 0.21868 to 0.12175 with 100% canary and JSON retention (ret=1.0). Conversely, qwen__qwen3-0.6b_p1quant ran all 5 iterations with transforms=[] and failed to converge (KL=0.27628, canary=0.2143), while tinyllama__tinyllama-1.1b-chat-v_p1quant shrank keep_8bit_count across retries (91 to 56 to 46), causing KL to regress from 0.12449 to 0.16364.
- **Recommended Action:** Enable outlier_smooth by default from iteration 1 when super_weights_count > 10 or mean_alpha < 2.6, enforce a strict monotonic non-decreasing constraint on keep_8bit_count across RETRY_QUANT_WITH_PROTECTED_LAYERS iterations, and prioritize NestMSQ (HYP-LIT-2611_39201) and Learned Sink Rounding (HYP-LIT-2612_21533) transforms.
- **Expected Impact:** Prevents retry regressions, lowers Qwen3/Qwen2 quantization KL below 0.08 without inflating protected layer counts past 70%, and accelerates convergence.
- **Evidence IDs:** `qwen__qwen3-0.6b_p1quant_iter2, qwen__qwen3-0.6b_p1quant_iter5, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3, unsloth__llama-3.2-1b-instruct_p1quant_iter2, unsloth__llama-3.2-1b-instruct_p1quant_iter5`

### [REGRESSION] Inconsistent Supervisor Gating on Absolute KL vs Functional Retention
- **Insight:** Supervisor promotion/abort rules are inconsistent: sha=b2595c0 was promoted with mean_kl=0.05468 despite mean_canary=0.0, whereas unsloth__llama-3.2-1b-instruct_p1quant_iter5 achieved 100% functional retention (canary=0.625 vs fp16=0.5, JSON=0.8 vs ret=1.0) at 1.606GB VRAM but was aborted at iteration 5 solely because KL=0.12175 exceeded 0.08. Meanwhile, TinyLlama-1.1B-step-50K-105b hit KL=0.03217 (best in llama) yet was aborted for canary=0.0 because an early pretraining checkpoint cannot pass chat/JSON canaries.
- **Recommended Action:** Gate canary_pass_rate and json_schema_compliance strictly relative to the profiled FP16 baseline (requiring retention >= 0.95 and blocking promotion if fp16_canary == 0.0 or quant_canary == 0.0 on instruct models), and allow soft KL relaxation up to 0.13 when functional retention == 1.0 and VRAM budget is satisfied.
- **Expected Impact:** Eliminates false-positive zero-canary promotions, avoids futile quant retries on non-instruct base checkpoints, and prevents aborting high-retention quantized instruct models.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, b2595c0, ecab1b9`

### [EFFICIENCY] Slow Per-Iteration Interpretability and Fast-Eval Latency Spikes
- **Insight:** Profiler stages 01a_svd_audit (up to 304s), 01b_skill_localization (419-686s), and 01c_causal_patching (198-332s) take up to 21 minutes per model, while 05b_fast_eval in unsloth__llama-3.2-1b-instruct_p1quant_iter1 took 808s (2.07 tok/s) versus 84-132s in iterations 2-5 (6-11 tok/s) due to un-cached FP16 reference evaluation on iteration 1.
- **Recommended Action:** Cache FP16 reference logits and canary outputs once per model_id outside the quant loop, parallelize/batched-hook 01b/01c forward passes, and warm-compile or batch 05b_fast_eval prompts.
- **Expected Impact:** Cuts iteration-1 fast-eval latency by ~80% (from 808s to ~100s) and reduces full interpretability profiling wall-clock time by >50%.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- In 01b_skill_localization and 01c_causal_patching: add gradient-weighted or Hessian-diagonal Wanda saliency plus direct causal-recovery fallback in knapsack_skill_alpha whenever localization_causal_alignment < 0.30, and normalize Super Weight kurtosis thresholds per architecture so counts stay calibrated (O(10-20) instead of 148-193).
- In 03_ortho_plan, 04_merge, and 04b_post_merge_svd_audit: validate non-zero task vectors prior to planning, enforce execution of the ortho-recommended merge operator/density, and invalidate any cached SVD audit artifacts before running 04b_post_merge_svd_audit.
- In 05_surgical_quant selector/retry loop: fix the bug allowing keep_8bit_count to decrease on retry (enforce keep_8bit_count[iter] >= keep_8bit_count[iter-1]), auto-enable outlier_smooth on iteration 1 for models with super_weights_count > 10 or mean_alpha < 2.6, and implement NestMSQ and Learned Sink Rounding transforms.
- In 05b_fast_eval: decouple and cache FP16 reference canary/KL baselines once per model_id in artifact storage so iteration 1 of surgical quantization does not spend 800s recomputing FP16 outputs.

### Policies & Declarative Config (`config/foundry.yaml`)
- Update policy_quant.md to evaluate canary_pass_rate and json_schema_compliance via relative retention against FP16 baseline (requiring retention >= 0.95 and blocking promotion whenever quant_canary == 0.0), and allow KL <= 0.13 when retention == 1.0 within VRAM limits.
- Require all profiled models to pass 01c_causal_patching (non-null localization_causal_alignment) and have FP16 baseline canary >= 0.25 before entering multi-iteration instruct quantization queues, routing base/pretraining checkpoints to perplexity/KL-only validation.
- Update policy_merge.md to require multi-donor task-vector checks (conflict_score > 0) and prioritize HYP-MERGE-2026-004 (Subspace-Projected TIES) and HYP-LIT-2612_30663 (Gated Task Arithmetic) before running standard TIES retries.
- Deprecate super_weight_only and alpha_only layer selectors from default queues while running HYP-QUANT-2026-004 as a controlled ablation on llama.

### Priority Model Families to Discover Next
`HuggingFaceTB/SmolLM2-360M-Instruct and HuggingFaceTB/SmolLM2-1.7B-Instruct (known_model_ids with zero coverage; tests small/medium instruct scaling under surgical AWQ and NestMSQ)`, `microsoft/phi-1_5 (known_model_id outside llama/qwen2 to validate cross-architecture Super Weight calibration and causal alignment)`, `Qwen/Qwen2.5-Math-1.5B-Instruct and Qwen/Qwen2.5-Coder-1.5B (pair base and instruct specialists for HYP-MERGE-2026-004 Subspace-Projected TIES and HYP-LIT-2612_30663 Gated Task Arithmetic)`, `Qwen/Qwen3-0.6B-Base (alongside re-patched Qwen/Qwen3-0.6B to resolve negative/null causal alignment and outlier_smooth sensitivity)`
