# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-20T23:09:31.151845+00:00`
- **Factory Git SHA:** `7d08d96`
- **Experiments Reviewed:** `4`
- **Intermediate Trace Steps Inspected:** `12`

## Executive Summary
Cross-experiment analysis of Qwen2.5-0.5B-Instruct indicates severe regressions during AWQ W4A16 surgical quantization. While pre-merge and merge steps performed cleanly (KL=0.0, canary=0.33), subsequent iterations implementing knapsack_skill_alpha layer selection with outlier smoothing resulted in catastrophic KL divergence spikes (~4.94) and zero task/canary performance, forcing experiment abortion. WeightWatcher ESD audits reveal 31.55% of layers exhibit alpha < 2.0, pointing to severe correlation traps that current quantization protections failed to isolate.

## Factory Version Comparisons (`factory_git_sha`)
- Sha 93d573e achieved clean merge metrics with 0.0 KL divergence and 0.33 canary pass rate.
- Shas f425792, 8db689b, and 48e905f demonstrate stagnant failure modes with identical KL divergence (~4.94) and aborted experiment trajectories.

## Cross-Experiment Findings
### [QUANTIZATION] Catastrophic KL Spikes under AWQ W4A16
- **Insight:** Applying AWQ W4A16 with the knapsack_skill_alpha layer selector causes an immediate collapse in capability (canary pass rate 0.0, JSON compliance 0.0, KL divergence ~4.94) even when protecting 42 layers.
- **Recommended Action:** Expand layer protection heuristics to safeguard layers with alpha < 2.0 identified during WeightWatcher ESD pre-audits, and evaluate alternative low-bit representation formats.
- **Expected Impact:** Reduction of KL divergence below 0.5 and restoration of baseline canary performance.
- **Evidence IDs:** `qwen__qwen2.5-0.5b-instruct_20261220_224407_iter2, qwen__qwen2.5-0.5b-instruct_20261220_224407_iter3`

### [INTERPRETABILITY] High Concentration of Correlation Traps in Small Models
- **Insight:** WeightWatcher ESD audit identified 31.55% of layers having alpha < 2.0 (correlation traps), predisposing small parameter regimes to structural degradation when quantized without specialized sink rounding.
- **Recommended Action:** Integrate learned sink rounding and aggressive mixed-precision fallback for layers exhibiting alpha < 2.0.
- **Expected Impact:** Prevention of representation collapse during low-bit quantization sweeps.
- **Evidence IDs:** `qwen__qwen2.5-0.5b-instruct_20261220_224407_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Modify the quantization pipeline to automatically exempt layers with WeightWatcher ESD alpha < 2.0 from low-bit AWQ downcasting.
- Implement learned sink rounding methods to align with HYP-LIT-2612_21533 objectives.

### Policies & Declarative Config (`config/foundry.yaml`)
- Enforce strict automatic rollback when consecutive quantization attempts produce KL divergence > 4.0 and zero canary pass rates.
- Require higher default protection thresholds for models under 1B parameters.

### Priority Model Families to Discover Next
`qwen2`, `llama`
