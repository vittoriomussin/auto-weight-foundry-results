# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-22T19:52:26.256742+00:00`
- **Factory Git SHA:** `a5e4546`
- **Experiments Reviewed:** `64`
- **Intermediate Trace Steps Inspected:** `210`

## Executive Summary
Across 64 logged experiments and 210 trace steps spanning 8 profiled models in the llama and qwen2 families, zero baselines have been promoted (16 explicit aborts, 0 promotions). While recent git revisions dramatically reduced quantization KL divergence from ~4.94 down to 0.03217 on TinyLlama and 0.12644 on Qwen2, all three research pillars exhibit systemic bottlenecks. In Area 1 (Interpretability), Wanda saliency in 01b_skill_localization has near-zero Spearman correlation with 01c_causal_patching recovery (mean alignment 0.021 across 4 patched models, ranging from -0.3077 to 0.3986), leaving knapsack_skill_alpha blind to true causal circuits. In Area 2 (Layer Merging), 03_ortho_plan reports zero conflict and zero subspace interference and 04b_post_merge_svd_audit shows identical ESD statistics before and after merging with KL=0.0, indicating identity or single-model no-op merges rather than genuine multi-model fusion. In Area 3 (Surgical Quantization), transforms=[] across every AWQ_W4A16 run, protected layer counts sometimes freeze or shrink during retries, and 05b_fast_eval enforces an unattainable absolute canary_pass_rate >= 0.85 even when FP16/merge baselines score 0.0833 to 0.3333, forcing premature aborts even when KL <= 0.08.

## Factory Version Comparisons (`factory_git_sha`)
- Early super_weight_only and initial knapsack_skill_alpha SHAs (4a44214, 5ec2c77, 48e905f, 8db689b, f425792, adc2370, bcf2a8f, c2ce228, f4baf56, 6055ba6, f239886) exhibited catastrophic KL divergence (4.85495 to 4.98554) and 0.0 canary pass rate despite low VRAM (0.396-0.437 GB).
- Mid-cycle Qwen2/Qwen3 SHAs (6cbe76b, 373d1c7, b93984a, a4f48b3, f43c101, 58c7ff4, 8614bcc) cut KL divergence by >96% down to 0.12644-0.19084 and raised canary pass rate to 0.25-0.4286 at 1.15 GB VRAM.
- Post-merge/audit SHAs (bd647ef, cc5cf19, 3ec6822) recorded KL=0.0 at 1.388-3.594 GB VRAM, confirming FP16-scale no-op merges while exposing low baseline canary pass rates (0.0833-0.4375).
- Recent TinyLlama SHAs (743848c, 8e9dab0, a785980, 2168a74, 09fb531, 10f1f3e) achieved the lowest quantization KL divergence in the foundry (0.03217-0.09157 at 0.914-0.934 GB VRAM), yet still triggered aborts due to uncalibrated canary thresholds.

## Cross-Experiment Findings
### [INTERPRETABILITY] Near-Zero and Negative Alignment Between 01b Wanda Saliency and 01c Causal Patching
- **Insight:** Only 4 of 8 profiled models have 01c_causal_patching data, and their mean_localization_causal_alignment is 0.021 (TinyLlama-1.1B-step-50K-105b at -0.3077, Qwen2.5-1.5B-Instruct at -0.0909, Qwen2.5-1.5B at 0.0839, and TinyLlama-1.1B-intermediate-step-1431k-3T at 0.3986). Furthermore, early localization runs flagged excessive Super Weights (193 on Qwen3-0.6B, 148 on TinyLlama-Chat, 162 on Qwen2.5-0.5B, 0 on Qwen2.5-0.5B-Instruct) compared to 12-16 in newer runs, indicating unstable Super Weight sharpness thresholding and uncalibrated activation-weight saliency.
- **Recommended Action:** Run 01c_causal_patching across all 8 profiled models, standardize Super Weight detection via a fixed MAD/z-score spike threshold on down_proj activation-weight products, and replace pure wanda_forward ranking in knapsack_skill_alpha with a hybrid causal-recovery + gradient-Wanda score when alignment < 0.3.
- **Expected Impact:** Raises mean localization-causal alignment above 0.40 and ensures protected 8-bit layers correspond to causally critical circuits rather than high-norm outliers.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, qwen__qwen3-0.6b_20261221_110328_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [MERGE] Degenerate No-Op Merges with Zero Conflict and Identical Pre/Post-Merge ESD
- **Insight:** In both recorded merge pipelines, 03_ortho_plan computes overall_conflict_score=0.0, mean_sign_conflict_rate=0.0, mean_subspace_interference=0.0, and skill_comp=None, recommending dare_ties (density=0.75), yet 04_merge executes ties (density=0.7, slices=0). Subsequent 04b_post_merge_svd_audit shows bit-for-bit identical ESD metrics (mean_alpha=2.2469 and 2.4943, traps=66 and 48) and 05b_fast_eval reports KL=0.0, proving that merges are operating on unaligned or single-source task vectors rather than distinct donor checkpoints.
- **Recommended Action:** Enforce a pre-merge donor diversity guard in 03_ortho_plan requiring >= 2 distinct fine-tuned/base checkpoints with non-zero task vector L2 norms, honor the recommended dare_ties or subspace-projected TIES operator in 04_merge, and implement HYP-MERGE-2026-004.
- **Expected Impact:** Eliminates zero-delta merges and enables valid evaluation of subspace interference and ESD preservation across llama and qwen2 model pairs.
- **Evidence IDs:** `qwen__qwen3-0.6b_20261221_110328_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [QUANTIZATION] Absolute Canary Threshold Aborts Valid Low-KL Quantizations and Missing Pre-Quant Transforms
- **Insight:** All 64 experiments have transforms=[] in 05_surgical_quant, leaving outlier smoothing (HYP-QUANT-2026-001) and learned sink rounding (HYP-LIT-2612_21533) untested. Meanwhile, TinyLlama-1.1B-step-50K-105b achieved KL=0.03217 and TinyLlama-1.1B-intermediate-1431k-3T achieved KL=0.06266 (well below the 0.08 KL gate), yet both were aborted because canary_pass_rate (0.0 and 0.0556) and json_schema_compliance (0.0625 and 0.0) are judged against an absolute 0.85 threshold that even FP16-equivalent merges fail (0.0833 on TinyLlama-Chat, 0.3333 on Qwen3-0.6B).
- **Recommended Action:** Benchmark the unquantized FP16 baseline in 05b_fast_eval so supervisor gates evaluate relative canary retention (e.g., >= 85% of FP16 baseline) alongside KL <= 0.08, and wire Hadamard/SmoothQuant outlier smoothing and sink-rounding transforms into 05_surgical_quant.
- **Expected Impact:** Prevents false aborts on sub-2B base models, unblocks baseline promotions, and reduces Qwen2.5-1.5B and Qwen3-0.6B KL divergence below 0.08.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2, qwen__qwen2.5-1.5b_p1quant_iter4, qwen__qwen3-0.6b_p1quant_iter5`

### [REGRESSION] Protected Layer Budget Stagnation and Shrinking During Quantization Retries
- **Insight:** When the supervisor issues RETRY_QUANT_WITH_PROTECTED_LAYERS, keep_8bit_count repeatedly fails to expand monotonically: it froze at 49->49 on Qwen3-0.6B and 38->38 on TinyLlama-Chat (triggering anti-stagnation aborts), and actively shrank from 91->56->46 across iterations 1-3 of tinyllama__tinyllama-1.1b-chat-v_p1quant, causing KL to regress from 0.12449 to 0.16364 and canary pass rate to drop to 0.0625.
- **Recommended Action:** Fix the retry state handoff between 06_supervisor_decision and 05_surgical_quant so keep_8bit_count is strictly monotonically increasing (minimum +10% or +8 layers per retry) and appends newly identified high-KL blocks rather than overwriting the prior protected set.
- **Expected Impact:** Eliminates retry regressions and wasted GPU minutes on duplicate or smaller protected layer configurations.
- **Evidence IDs:** `qwen__qwen3-0.6b_20261221_110328_iter2, qwen__qwen3-0.6b_20261221_110328_iter3, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter2, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter3, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3`

### [EFFICIENCY] High Latency in 01b/01c Profiling and Poor Throughput on Over-Protected W4A16 Models
- **Insight:** Running 01b_skill_localization plus 01c_causal_patching takes 511s on TinyLlama-1.1B (versus 65-115s without patching), and protecting 130 layers in 8-bit on Qwen2.5-1.5B inflates VRAM to 1.616GB while degrading inference speed to 4.32-5.55 tokens/s. Without better causal alignment, protecting 80-130 layers yields diminishing KL returns (0.21759 to 0.21712).
- **Recommended Action:** Cache 01b/01c localization artifacts per model SHA to avoid recomputation across quant iterations, restrict 01c patching to top-k candidate blocks stratified by layer depth, and cap keep_8bit_count at <= 25% of linear layers once outlier smoothing transforms are active.
- **Expected Impact:** Cuts profiling wall-clock time by >60% and keeps quantized peak VRAM under 1.1 GB with higher tokens/s.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261221_152233_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, qwen__qwen2.5-1.5b_p1quant_iter4`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Update 01b_skill_localization and 01c_causal_patching to compute per-layer causal recovery deltas across all 8 profiled models and blend causal recovery with Wanda saliency in knapsack_skill_alpha when Spearman alignment < 0.30.
- Stabilize Super Weight thresholding in 01b_skill_localization using a consistent MAD-based outlier criterion across architectures so super_weights_count does not swing between 0 and 193.
- Fix RETRY_QUANT_WITH_PROTECTED_LAYERS state propagation between 06_supervisor_decision and 05_surgical_quant to guarantee monotonic expansion of keep_8bit_count and preserve previously protected layers.
- Implement and register outlier smoothing (HYP-QUANT-2026-001) and learned sink rounding (HYP-LIT-2612_21533) inside 05_surgical_quant transforms so AWQ_W4A16 no longer runs with transforms=[].
- Enforce multi-checkpoint donor validation in 03_ortho_plan and wire subspace-projected TIES (HYP-MERGE-2026-004) plus dare_ties selection honoring recommended_density in 04_merge.
- Record unquantized FP16 baseline canary_pass_rate and json_schema_compliance in 05b_fast_eval so relative retention ratios are available to 06_supervisor_decision.

### Policies & Declarative Config (`config/foundry.yaml`)
- Revise policy_quant.md validation gates from absolute canary_pass_rate >= 0.85 to relative retention >= 0.85 of FP16 baseline (with a minimal absolute floor only for Instruct models) alongside kl_divergence_vs_fp16 <= 0.08.
- Require 01c_causal_patching completion and localization_causal_alignment >= 0.25 (or fallback to ESD + activation kurtosis) before allowing knapsack_skill_alpha runs to consume multi-iteration quant budgets.
- Block 04_merge execution whenever 03_ortho_plan reports overall_conflict_score == 0.0 across identical donor weights, logging a configuration error instead of advancing a KL=0.0 no-op merge.
- Mandate that each quant retry iteration logs a non-empty delta in keep_8bit_count or transform configuration before re-running 05b_fast_eval.

### Priority Model Families to Discover Next
`unsloth/Llama-3.2-1B-Instruct and unsloth/Llama-3.2-1B (known but unprofiled llama-family pair for genuine base+instruct merge and higher FP16 canary baselines)`, `Qwen/Qwen2.5-Coder-1.5B-Instruct and Qwen/Qwen2.5-Coder-1.5B (known qwen2 coding pair to test HYP-MERGE-2026-004 with real task-vector conflict)`, `Qwen/Qwen2.5-1.5B-Instruct (instruct baseline with existing causal patching to validate relative canary retention and outlier smoothing)`, `TinyLlama/TinyLlama-1.1B-Chat-v1.0 paired with TinyLlama/TinyLlama-1.1B-intermediate-step-1431k-3T (for non-degenerate llama checkpoint merging)`
