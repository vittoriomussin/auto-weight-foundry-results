# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-21T06:44:45.360666+00:00`
- **Factory Git SHA:** `f78e101`
- **Experiments Reviewed:** `12`
- **Intermediate Trace Steps Inspected:** `34`

## Executive Summary
Analysis of 12 experiments and 34 trace steps across Qwen2.5-0.5B-Instruct demonstrates a systematic regression during low-bit AWQ_W4A16 quantization. While pre-merge and merge steps perform adequately (achieving baseline canary rates up to 0.33), applying AWQ_W4A16 with outlier smoothing consistently causes catastrophic divergence, with KL divergence spiking to ~4.85-4.98 and canary pass rates dropping to 0.0 across all iterations. Layer selectors such as knapsack_skill_alpha and super_weight_only fail to protect vulnerable layers where alpha < 2.0, leading to repeated aborts.

## Factory Version Comparisons (`factory_git_sha`)
- Revisions 48e905f, 6055ba6, and c2ce228 consistently capture abort states due to unmitigated AWQ divergence.
- Revisions 93d573e and f425792 show successful merge and initial audit steps before hitting the quantization wall.

## Cross-Experiment Findings
### [QUANTIZATION] Catastrophic Divergence under AWQ W4A16
- **Insight:** AWQ W4A16 quantization with outlier smoothing consistently yields severe KL divergence (~4.94) and zero canary pass rates across multiple iterations regardless of protected layer count.
- **Recommended Action:** Temporarily disable low-bit AWQ experiments until outlier calibration and sink rounding mechanisms from HYP-LIT-2612_21533 are fully integrated.
- **Expected Impact:** Prevents repeated experiment aborts and wasted compute cycles on failing low-bit quantization trials.
- **Evidence IDs:** `hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_control, hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_treatment, qwen__qwen2.5-0.5b-instruct_20261220_224407`

### [INTERPRETABILITY] High Vulnerability in Low Alpha Layers
- **Insight:** SVD audit (WeightWatcher ESD) reveals that 31.55% of layers exhibit alpha < 2.0, serving as severe correlation traps during quantization.
- **Recommended Action:** Force automatic retention of all layers with alpha < 2.0 in FP16 or INT8 precision during surgical quantization planning.
- **Expected Impact:** Reduces catastrophic representation collapse and preserves functional capacity.
- **Evidence IDs:** `hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_control_iter1, qwen__qwen2.5-0.5b-instruct_20261220_224407_iter1`

### [REGRESSION] Stagnant Supervisor Retry Loops
- **Insight:** The supervisor repeatedly triggers RETRY_QUANT_WITH_PROTECTED_LAYERS even when successive iterations show zero improvement in KL divergence and performance metrics.
- **Recommended Action:** Update supervisor policy to immediately abort after 2 consecutive iterations of zero metric improvement.
- **Expected Impact:** Saves up to 50% compute time on doomed experiment branches.
- **Evidence IDs:** `hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_control_iter3, hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_treatment_iter3`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement learned sink rounding algorithms as detailed in arXiv:2612.21533 to stabilize low-bit quantization.
- Add early-stopping checks in the supervisor loop when quantitative metrics fail to improve across consecutive retry iterations.
- Integrate automated fallback routing for layers with spectral alpha below 2.0.

### Policies & Declarative Config (`config/foundry.yaml`)
- Mandate strict pre-quantization sensitivity checks using WeightWatcher ESD alpha metrics before launching AWQ jobs.
- Enforce a maximum retry limit of 2 for quantization tasks exhibiting zero performance gain.

### Priority Model Families to Discover Next
`qwen2`, `llama`
