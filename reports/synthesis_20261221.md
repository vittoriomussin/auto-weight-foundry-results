# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-21T11:36:51.280474+00:00`
- **Factory Git SHA:** `89d47c3`
- **Experiments Reviewed:** `34`
- **Intermediate Trace Steps Inspected:** `123`

## Executive Summary
Analysis of 34 experiments and 123 trace steps reveals a critical bottleneck in the surgical quantization phase. While model merging and SVD auditing execute successfully across Qwen2 and TinyLlama models, subsequent AWQ W4A16 quantization consistently triggers severe degradation (KL divergence exceeding 0.35-4.94, zero canary pass rates). The current knapsack skill alpha layer selection combined with AWQ fails to preserve task performance, resulting in frequent anti-stagnation aborts.

## Factory Version Comparisons (`factory_git_sha`)
- Transitioning across SHAs from merge iterations (e.g., 6cbe76b, f43c101) shows stable merge KL scores around 0.12-0.19, but subsequent quantization SHAs (e.g., 7dadaba, 1f04e83) consistently degrade.
- Earlier SHAs without outlier smoothing showed similar failure modes to recent SHAs with outlier smoothing, indicating transform settings alone are insufficient.

## Cross-Experiment Findings
### [QUANTIZATION] Catastrophic Degradation under AWQ W4A16 Surgical Quantization
- **Insight:** Applying AWQ W4A16 with the knapsack_skill_alpha selector consistently yields massive KL divergence jumps (0.35 to 4.94) and collapses canary pass rates to 0.0, regardless of outlier smoothing transforms.
- **Recommended Action:** Investigate alternative low-bit quantization calibration algorithms or adjust weight protection thresholds to retain more precision in sensitive layers.
- **Expected Impact:** Reduction in quantization KL divergence below the 0.08 target threshold and successful experiment completion without aborts.
- **Evidence IDs:** `p2merge_qwen2_20261221_083729_quant1_iter4, qwen__qwen2.5-0.5b_20261221_081423_iter2, qwen__qwen3-0.6b_20261221_110328_iter2`

### [EFFICIENCY] Robust SVD Audit and Skill Localization Performance
- **Insight:** WeightWatcher ESD pre- and post-merge audits alongside wanda_forward skill localization execute reliably and efficiently across diverse model architectures.
- **Recommended Action:** Maintain current diagnostic pipelines while focusing engineering resources entirely on quantization stability.
- **Expected Impact:** Continued stable diagnostic telemetry without performance overhead.
- **Evidence IDs:** `p2merge_qwen2_20261221_102025_iter1, qwen__qwen3-0.6b_20261221_110328_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Refactor surgical quantization layer selection logic to incorporate dynamic hessian-weighted sensitivity scoring rather than pure alpha thresholds.
- Implement an automatic fallback to mixed-precision (W8A16) when W4A16 degradation exceeds safety bounds.

### Policies & Declarative Config (`config/foundry.yaml`)
- Update policy_quant.md to mandate mandatory W8A16 fallback before triggering ABORT_AND_ARCHIVE on low-bit quantization failure.
- Revise supervisor decision thresholds for canary pass rates during early-stage experimental runs.

### Priority Model Families to Discover Next
`qwen2`, `llama`
