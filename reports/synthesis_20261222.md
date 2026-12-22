# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-22T13:01:36.584790+00:00`
- **Factory Git SHA:** `dab823e`
- **Experiments Reviewed:** `64`
- **Intermediate Trace Steps Inspected:** `210`

## Executive Summary
Across 64 logged experiments and 210 trace steps spanning Llama and Qwen2 families, zero baselines have been promoted (16 aborted) despite substantial KL-divergence improvements in recent factory revisions (from 4.94+ down to 0.03217-0.06266 on TinyLlama checkpoints). Three systemic root causes block promotion: (1) Interpretability alignment is near zero (mean Spearman r=0.021 across 4 causally patched models, including negative correlations on TinyLlama-step-50K at -0.3077 and Qwen2.5-1.5B-Instruct at -0.0909), causing knapsack_skill_alpha and super_weight_only selectors to misallocate 8-bit protection; (2) Merging runs exhibit degenerate 0.0 conflict scores and identical pre/post-merge ESD alpha spectra, while small/base FP16 checkpoints already score 0.0833-0.4375 on canary tasks prior to quantization, making absolute 0.85 canary thresholds mathematically unreachable; and (3) Surgical quantization still runs with transforms=[] (no outlier smoothing or learned sink rounding) and suffers from retry bugs that freeze or shrink keep_8bit_count across iterations.

## Factory Version Comparisons (`factory_git_sha`)
- Early catastrophic-KL era (48e905f, 4a44214, 5ec2c77, 6055ba6, 8db689b, adc2370, bcf2a8f, c2ce228, f239886, f425792, f4baf56): mean KL ranged from 4.85495 to 4.98554 with 0.0 canary pass rate and 0.396-0.437 GB VRAM due to unprotected quantization and super_weight_only selection.
- Mid-era Qwen calibration era (a4f48b3, 6cbe76b, 58c7ff4, 373d1c7, 28dc975, 1d6a952): KL dropped sharply to 0.12644-0.29194 and canary peaked at 0.3333-0.4286 (VRAM 0.727-1.15 GB), demonstrating substantial progress over 4.9+ KL but plateauing above the 0.08 KL target.
- Latest TinyLlama surgical-quant era (743848c, 8e9dab0, a785980, 2168a74, 09fb531, 10f1f3e): KL reached foundry bests of 0.03217-0.09157 (passing the <=0.08 threshold) at 0.914-0.934 GB VRAM, yet aborted due to 0.0-0.0556 canary on base/intermediate checkpoints.
- Latest Qwen2.5-1.5B era (2b014d1, 08818b1, 9478933, 5cf4104, c236dfe): KL stalled around 0.21712-0.23511 even at 130 protected layers and 1.568-1.616 GB VRAM, confirming that knapsack_skill_alpha without outlier smoothing or causal alignment cannot compress Qwen2.5-1.5B cleanly.
- Baseline/merge FP16 reference SHAs (93d573e, b50f469, cc5cf19, bd647ef, 3ec6822): KL=0.0 across 1.15-3.594 GB VRAM, with canary spanning 0.0833 (bd647ef) to 0.4375 (3ec6822), establishing that FP16 checkpoints themselves fall short of the 0.85 canary gate.

## Cross-Experiment Findings
### [INTERPRETABILITY] Near-Zero Wanda-to-Causal Alignment Invalidates Current Layer Protection
- **Insight:** Across the 4 models with 01c_causal_patching, mean localization_causal_alignment is 0.021 (TinyLlama-1.1B-intermediate-step-1431k-3T: 0.3986, Qwen2.5-1.5B: 0.0839, Qwen2.5-1.5B-Instruct: -0.0909, TinyLlama-1.1B-step-50K-105b: -0.3077). Furthermore, Qwen2.5-0.5B-Instruct detected 0 super weights while Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 detected 148-193 super weights with zero causal patching verification. Because 01b Wanda saliency does not predict causal recovery, knapsack_skill_alpha achieves only 0.143 mean canary and 0.896 mean KL across 62 runs, while super_weight_only collapses to KL=4.92335 and canary=0.0.
- **Recommended Action:** Replace raw Wanda forward saliency ranking with causal-patching-weighted sensitivity or gradient-times-activation (Fisher/AWQ Hessian) scoring, enforce 01c_causal_patching across all profiled models (including Instruct variants where super_weights_count=0), and debug the Super Weight sharpness threshold discrepancy (0 vs 12 vs 193).
- **Expected Impact:** Raises localization_causal_alignment above 0.60 and ensures keep_8bit budgets target true bottleneck blocks rather than non-causal layers.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [QUANTIZATION] Absolute Canary Threshold (0.85) Causes Guaranteed Aborts Even When KL Passes (<=0.08) and Transforms Remain Empty
- **Insight:** Recent TinyLlama runs achieved KL <= 0.08 (0.03501 and 0.03217 on TinyLlama-step-50K; 0.06266 on TinyLlama-intermediate) at ~0.93 GB VRAM, yet were aborted because canary_pass_rate stayed at 0.0-0.0556 and json_schema_compliance at 0.0-0.0625. Meanwhile, FP16/merge baselines (KL=0.0) only reach canary=0.0833 on TinyLlama-1.1B-Chat and 0.3333 on Qwen3-0.6B, proving small/base models fail absolute 0.85 canary gates regardless of quantization fidelity. Additionally, all 05_surgical_quant steps show transforms=[], leaving HYP-QUANT-2026-001, HYP-QUANT-2026-002 (outlier smoothing), and HYP-LIT-2612_21533 (learned sink rounding) untested while Qwen2.5-1.5B still suffers KL=0.21712 even with 130 protected layers.
- **Recommended Action:** Gate quantization evaluation on relative canary retention versus each model's FP16 baseline (e.g., >=90% of FP16 canary and JSON compliance) alongside KL <= 0.08, and implement AWQ/SmoothQuant outlier smoothing plus sink-aware rounding in 05_surgical_quant transforms.
- **Expected Impact:** Unblocks baseline promotions for models that already pass KL <= 0.08 and reduces Qwen2.5-1.5B KL below 0.08 with fewer 8-bit layers.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter1, tinyllama__tinyllama-1.1b-interm_p1quant_iter2, qwen__qwen2.5-1.5b_p1quant_iter4`

### [REGRESSION] Retry Loop Fails to Monotonically Expand Protected Layers Under Anti-Stagnation Policy
- **Insight:** When 06_supervisor_decision issues RETRY_QUANT_WITH_PROTECTED_LAYERS, multiple trajectories fail to increase keep_8bit_count: Qwen3-0.6B stayed frozen at 49 layers across iter2 and iter3 (KL worsened from 0.42067 to 0.43947), TinyLlama-Chat stayed frozen at 38 layers across iter2 and iter3, and tinyllama__tinyllama-1.1b-chat-v_p1quant actually shrank keep_8bit_count from 91 to 56 to 46 across iter1-iter3 (KL worsened from 0.12449 to 0.16364 and canary collapsed to 0.0625), triggering ABORT_AND_ARCHIVE.
- **Recommended Action:** Enforce a strict monotonic constraint in the layer selector so each retry adds at least +10% or +8 causally-ranked layers to the previous iteration's protected set rather than recomputing from scratch with shrinking VRAM slack.
- **Expected Impact:** Eliminates wasted retry iterations caused by frozen or shrinking protected-layer sets and turns anti-stagnation aborts into measurable KL reductions.
- **Evidence IDs:** `qwen__qwen3-0.6b_20261221_110328_iter2, qwen__qwen3-0.6b_20261221_110328_iter3, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter2, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter3, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter2, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3`

### [MERGE] Zero-Conflict Task Vectors and Identical Pre/Post-Merge ESD Spectra Indicate Degenerate Self-Merging
- **Insight:** In both traced merge workflows, 03_ortho_plan logged overall_conflict_score=0.0, mean_sign_conflict_rate=0.0, and mean_subspace_interference=0.0, while 04_merge logged slice_count=0.0 and 04b_post_merge_svd_audit returned identical ESD values to 01a_svd_audit (mean_alpha=2.2469, traps=66 for Qwen3-0.6B; mean_alpha=2.4943, traps=48 for TinyLlama-1.1B-Chat). Furthermore, only ties and dare_ties have been tested, leaving HYP-MERGE-2026-004 (Subspace-Projected TIES) unverified.
- **Recommended Action:** Audit 03_ortho_plan and 04_merge to ensure distinct donor/base checkpoint pairs (e.g., Qwen2.5-1.5B-Instruct + Qwen2.5-Coder-1.5B-Instruct, or Llama-3.2-1B + Instruct) are merged rather than single-model pass-throughs, and implement Subspace-Projected TIES merging.
- **Expected Impact:** Produces genuine multi-skill task-vector interference measurements and tests whether subspace projection preserves ESD alpha tails and downstream canary accuracy.
- **Evidence IDs:** `qwen__qwen3-0.6b_20261221_110328_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [EFFICIENCY] 5x-8x Runtime Spike in 01b_skill_localization and Zero-Duration Timing Bug in 01c_causal_patching
- **Insight:** 01b_skill_localization duration spiked from 65.061s-115.259s in earlier SHAs (442df48, af64ace, 8180c53) to 510.984s-511.574s in later SHAs (cc2e511, 858018a), while 01c_causal_patching logs 0.0s duration despite running 12-block multi-skill activation patching across 8 skills. Additionally, 01a_svd_audit and 01b_skill_localization ran twice in qwen__qwen3-0.6b_20261221_110328_iter1 and tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1.
- **Recommended Action:** Decouple and instrument 01c_causal_patching wall-clock timing separately from 01b_skill_localization, cache per-model profiling artifacts keyed by model_id and profiler SHA to prevent duplicate 01a/01b runs, and batch 8-skill forward/patching passes.
- **Expected Impact:** Cuts interpretability profiling overhead by >50% per experiment and restores accurate per-step latency telemetry.
- **Evidence IDs:** `qwen__qwen3-0.6b_20261221_110328_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Update 01c_causal_patching and 01b_skill_localization to compute block-level causal recovery scores for all profiled models, fix the Super Weight outlier detector on Qwen2.5-0.5B-Instruct (currently 0) and high-count models (148-193), and integrate causal scores + AWQ activation-weighted Hessian sensitivity into knapsack_skill_alpha.
- Implement outlier smoothing (SmoothQuant/AWQ channel scaling) and learned sink rounding in 05_surgical_quant so transforms is populated and Qwen2.5-1.5B KL drops below 0.08.
- Fix the retry state machine between 06_supervisor_decision and 05_surgical_quant so RETRY_QUANT_WITH_PROTECTED_LAYERS enforces strictly increasing keep_8bit_count (preventing frozen 49->49 or shrinking 91->56->46 trajectories).
- Implement Subspace-Projected TIES in 03_ortho_plan and 04_merge (HYP-MERGE-2026-004) and add a non-triviality assertion checking that donor task vectors have non-zero norm and conflict before running 04_merge.
- Fix step timing and caching so 01c_causal_patching records real elapsed seconds instead of 0.0s and duplicate 01a/01b executions within the same experiment iteration are skipped via artifact cache.

### Policies & Declarative Config (`config/foundry.yaml`)
- Change promotion and retry gates in policy_quant.md from absolute canary_pass_rate >= 0.85 and json_schema_compliance >= 0.85 to relative retention against the unquantized FP16 baseline (e.g., canary_retention >= 0.90 and json_retention >= 0.90, with an FP16 pre-flight floor check) so small/base models are not endlessly retried toward impossible targets.
- Deprecate super_weight_only in policy_quant.md unless localization_causal_alignment >= 0.50 is verified by 01c_causal_patching.
- Require at least one pre-quantization transform (outlier_smoothing or learned_sink_rounding) whenever iteration 1 KL exceeds 0.15 with >50% of layers protected, instead of burning 4-5 raw AWQ retries.
- Require merge experiments to pair distinct fine-tuned or specialized checkpoints (e.g., Instruct + Coder) rather than single-model pass-throughs where conflict_score=0.0.

### Priority Model Families to Discover Next
`Qwen/Qwen2.5-Coder-1.5B-Instruct paired with Qwen/Qwen2.5-1.5B-Instruct (qwen2 family: unlocks non-zero task-vector merge testing for HYP-MERGE-2026-004 and high-canary instruction/JSON baselines missing in base models).`, `unsloth/Llama-3.2-1B-Instruct paired with unsloth/Llama-3.2-1B (llama family: modern 1B Llama architecture in known_model_ids that is not yet profiled and provides stronger instruction/JSON canary baselines than TinyLlama-step-50K).`, `Qwen/Qwen3-0.6B-Base paired with Qwen/Qwen3-0.6B (qwen2 family: completes base-vs-instruct interpretability and merge comparison).`, `De-prioritize TinyLlama/TinyLlama-1.1B-step-50K-105b and base pretraining checkpoints for canary-gated quantization promotion until relative FP16-retention grading is active.`
