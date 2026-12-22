# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-22T22:17:56.951586+00:00`
- **Factory Git SHA:** `c55a526`
- **Experiments Reviewed:** `78`
- **Intermediate Trace Steps Inspected:** `253`

## Executive Summary
Across 78 logged experiments and 253 trace steps spanning Llama and Qwen2 families, zero baselines have been promoted despite steady KL reductions from catastrophic early runs (KL 4.85-4.99) down to 0.032-0.058 in recent revisions such as 36d8d13 and 09fb531. The primary blocker is a structural mismatch between absolute supervisor canary gates (0.85) and base FP16 model capabilities (0.08-0.50), compounded by weak interpretability localization-causal alignment (mean Spearman 0.1419 across 7 patched models), uncalibrated Super Weight detection on 3 models (148-193 weights vs 9-16), and a protected-layer selection regression on TinyLlama-Chat where keep_8bit_count shrank across retries. Meanwhile, merging remains under-explored (zero-conflict TIES diagnostics and zero subspace-projected merges) and queue backpressure is breached with 3 active and 8 pending jobs.

## Factory Version Comparisons (`factory_git_sha`)
- Early SHAs (f425792, 8db689b, 48e905f, 4a44214, f239886, f4baf56, c2ce228, 5ec2c77, adc2370, bcf2a8f, 6055ba6): Catastrophic quantization collapse with mean_kl 4.85-4.99 and mean_canary 0.0 (including super_weight_only selector at KL=4.923).
- Mid SHAs (e267d2c through 81b2f38 on Qwen3-0.6B, e2c5971 through ce585c8 on TinyLlama-Chat, 743848c through 8e9dab0 on TinyLlama-1431k): Introduction of knapsack_skill_alpha lowered mean_kl to 0.063-0.345, though canary remained low (0.056-0.357) and TinyLlama-Chat regressed across retries.
- Zero-KL merge/baseline SHAs (93d573e, b50f469, cc5cf19, bd647ef, 3ec6822): Reported mean_kl=0.0 at 1.15-3.59 GB VRAM, but mean_canary ranged only 0.0833-0.4375, confirming FP16 canary baselines sit far below the 0.85 supervisor gate.
- Recent SHAs (7a7180e, 5dd5c37, 688277e, d1334ac, 45f2d04, 36d8d13): Added outlier_smooth and improved causal patching alignment (up to 0.4965 on Llama-3.2-1B-Instruct), lifting mean_canary to 0.50-0.75; revision 36d8d13 achieved the best combined Qwen2 operating point (mean_kl=0.0579, mean_canary=0.75, 1.568 GB VRAM).

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-Causal Alignment and Inconsistent Super Weight Calibration
- **Insight:** Mean Spearman correlation between 01b Wanda saliency and 01c causal recovery across 7 patched models is only 0.1419, ranging from 0.4965 on unsloth/Llama-3.2-1B-Instruct and 0.3986 on TinyLlama-1431k to -0.0909 on Qwen2.5-1.5B-Instruct and -0.3077 on TinyLlama-50K. Additionally, 3 profiled models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) have null causal patching and inflated Super Weight counts (148-193) compared to 9-16 on the remaining 7 models, indicating legacy threshold drift and missing 01c coverage.
- **Recommended Action:** Backfill 01c_causal_patching for Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 using the calibrated Super Weight threshold, and upgrade 01b from raw activation-weighted Wanda magnitude to gradient- or Hessian-weighted saliency fused directly with 01c causal recovery scores inside knapsack_skill_alpha.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.50, eliminate false-positive Super Weight inflation, and focus 8-bit protection on genuinely causal circuits rather than high-norm decoy layers.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [INTERPRETABILITY] High Interpretability Alignment Alone Does Not Guarantee Low-KL Surgical Quantization
- **Insight:** Even on the highest-alignment models—unsloth/Llama-3.2-1B-Instruct (alignment 0.4965) and TinyLlama-1431k (alignment 0.3986)—surgical AWQ W4A16 fails to meet promotion gates. Llama-3.2-1B-Instruct required protecting 92 of 112 layers (82% in 8-bit, 1.606 GB VRAM) just to reach KL=0.12175, while TinyLlama-1431k achieved KL=0.06266 at 94 protected layers but collapsed to canary=0.0556.
- **Recommended Action:** Shift 01c_causal_patching from block-level patching to sub-layer projection granularity (q/k/v/o/gate/up/down) and feed per-matrix causal sensitivity into the quantization selector rather than block-averaged scores.
- **Expected Impact:** Reduce required 8-bit protection ratio from ~82% down to <30% of matrices while achieving KL <= 0.08 and preserving canary retention.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [MERGE] Suspicious Zero-Conflict Ortho Plans and Identical Pre/Post-Merge ESD Spectra
- **Insight:** In tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, 01a_svd_audit and 03_ortho_plan executed twice, reporting overall_conflict_score=0.0, mean_sign_conflict_rate=0.0, and mean_subspace_interference=0.0 across 155 matrices, while 04b_post_merge_svd_audit produced identical ESD metrics to pre-merge (mean_alpha=2.4943, 48 traps, 31.17% alpha < 2) and 05b_fast_eval showed KL=0.0 yet canary_pass_rate=0.0833 and json_schema_compliance=0.0.
- **Recommended Action:** Audit task-vector construction in 03_ortho_plan to guard against self-merging or zero task vectors, deduplicate 01a/03 step execution in the merge DAG, and run HYP-MERGE-2026-004 (Subspace-Projected TIES) on genuinely divergent checkpoint pairs such as Qwen2.5-1.5B-Instruct plus Qwen2.5-Coder-1.5B-Instruct.
- **Expected Impact:** Eliminate wasted zero-diff merge runs, restore diagnostic power of subspace interference metrics, and unblock valid Area 2 merge evaluations.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [QUANTIZATION] Outlier Smoothing Improves KL Monotonically While Supervisor Absolute Canary Gate Blocks All Promotions
- **Insight:** Enabling outlier_smooth on Llama-3.2-1B-Instruct steadily lowered KL from 0.21868 to 0.12175 and lifted JSON compliance from 0.60 to 0.80. Critically, 05b_fast_eval logs fp16=0.5 and ret=1.0 on canary, proving the FP16 baseline itself only passes 50% of canary prompts, yet 06_supervisor_decision enforces an unreachable absolute canary >= 0.85 threshold—causing 0/78 promotions across the entire ledger, including KL=0.0579 / canary=0.75 (sha 36d8d13) and KL=0.03217 (TinyLlama-50K).
- **Recommended Action:** Replace absolute canary >= 0.85 and JSON >= threshold gates in 06_supervisor_decision with relative retention gates against FP16 (canary_retention >= 0.90 and json_retention >= 0.90) paired with KL <= 0.08, and enable outlier_smooth plus learned sink rounding (HYP-LIT-2612_21533) by default on iteration 1.
- **Expected Impact:** Unblock valid baseline promotions where quantization faithfully preserves FP16 behavior and test whether learned sink rounding breaks the KL=0.12 floor without protecting 80% of layers.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter2, unsloth__llama-3.2-1b-instruct_p1quant_iter4, unsloth__llama-3.2-1b-instruct_p1quant_iter5, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

### [REGRESSION] Protected Layer Budget Shrinks Across Retries in TinyLlama-Chat Quantization Loop
- **Insight:** In tinyllama__tinyllama-1.1b-chat-v_p1quant, RETRY_QUANT_WITH_PROTECTED_LAYERS inverted its intended behavior: keep_8bit_count shrank from 91 (iter 1) to 56 (iter 2) to 46 (iter 3), driving KL up from 0.12449 to 0.16364 and triggering abort. Similarly, tinyllama__tinyllama-1.1b-ch_20261221_112005 stalled at 38, 38, and 39 protected layers across iterations 2-4, whereas Qwen3-0.6B and Llama-3.2-1B-Instruct grew monotonically.
- **Recommended Action:** Enforce a strict monotonicity invariant in 05_surgical_quant retry logic (next_keep_8bit_count >= prev_keep_8bit_count + min_step_delta) and investigate why TinyLlama-Chat's knapsack solver reduced protected layers when fed updated supervisor hints.
- **Expected Impact:** Prevent self-inflicted KL regressions during supervisor retry loops and ensure every retry iteration monotonically tightens precision coverage.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter2, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3, qwen__qwen3-0.6b_p1quant_iter1, qwen__qwen3-0.6b_p1quant_iter5`

### [EFFICIENCY] Queue Backpressure Breach Driven by Slow Localization, Quantization, and Token Throughput
- **Insight:** System backpressure_ok is false with 3 active jobs and 8 pending backlog items. Trace timings show 01b_skill_localization consumes 511-686s, 01c_causal_patching takes 332s, 05_surgical_quant takes 339-415s, and 05b_fast_eval hit 808s at 2.07 tokens/second on Llama-3.2-1B-Instruct iter 1 (vs 11.0 tok/s in iter 3), creating multi-hour bottlenecks per 5-iteration loop.
- **Recommended Action:** Cache 01a/01b/01c profiling artifacts per model_id + git_sha so quantization retries never re-profile, batch 05b_fast_eval canary prompts instead of sequential 2 tok/s generation, and pause redundant TinyLlama-50K/Chat-v1.0 retries until backlog drops below threshold.
- **Expected Impact:** Cut per-experiment wall-clock latency by 50-70% and restore backpressure_ok to true without sacrificing evaluation coverage.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instru_20261222_203059_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix RETRY_QUANT_WITH_PROTECTED_LAYERS knapsack constraint in 05_surgical_quant so keep_8bit_count strictly increases on retry (preventing the 91->56->46 shrink observed in TinyLlama-Chat).
- Upgrade 01b_skill_localization and 01c_causal_patching to compute matrix-level (q/k/v/o/mlp) causal recovery scores and blend them with gradient/activation-weighted saliency in knapsack_skill_alpha to lift localization_causal_alignment above 0.1419.
- Standardize the Super Weight detector threshold across model families and backfill 01c_causal_patching on Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, and TinyLlama/TinyLlama-1.1B-Chat-v1.0.
- Add non-trivial task-vector validation and step deduplication in 03_ortho_plan/04_merge so zero-conflict self-merges (overall_conflict_score=0.0) are rejected before merge execution, and implement Subspace-Projected TIES (HYP-MERGE-2026-004).
- Implement learned sink rounding (HYP-LIT-2612_21533) and enable outlier_smooth from iteration 1 in 05_surgical_quant, while batching 05b_fast_eval inference to eliminate 2.07 tok/s bottlenecks.

### Policies & Declarative Config (`config/foundry.yaml`)
- Update policy_quant / 06_supervisor_decision to gate on relative FP16 retention (canary_retention >= 0.90, json_retention >= 0.90) alongside KL <= 0.08 rather than an unreachable absolute canary >= 0.85 threshold.
- Require at least 15% non-protected or budget-constrained 4-bit weight reduction targets before allowing promotion so models cannot pass KL purely by keeping 80%+ of layers in 8-bit.
- Enforce backpressure admission control: pause new low-priority TinyLlama-50K/Chat quantization retries whenever backlog_pending_count > 5 or backpressure_ok is false.
- Require 01c_causal_patching completion and alignment reporting as a mandatory precondition before scheduling downstream surgical quantization experiments.

### Priority Model Families to Discover Next
`qwen2 (prioritize Qwen/Qwen2.5-1.5B-Instruct, Qwen/Qwen2.5-Coder-1.5B-Instruct, and Qwen/Qwen2.5-Math-1.5B for HYP-MERGE-2026-004 and HYP-QUANT-2026-001)`, `llama (prioritize unsloth/Llama-3.2-1B-Instruct and NousResearch/Llama-3.2-1B pairs for HYP-QUANT-2026-004, HYP-LIT-2612_21533, and Subspace-Projected TIES)`
