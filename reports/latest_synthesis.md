# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-21T10:16:57.598456+00:00`
- **Factory Git SHA:** `274c3b6`
- **Experiments Reviewed:** `24`
- **Intermediate Trace Steps Inspected:** `81`

## Executive Summary
Comprehensive analysis of 24 experiments across Qwen2.5-0.5B and Qwen2.5-0.5B-Instruct models reveals critical performance bottlenecks in the AWQ quantization pipeline. While merge operations via TIES and DARE-TIES successfully maintain healthy post-merge ESD metrics (mean alpha ~2.74), subsequent low-bit AWQ_W4A16 quantization consistently triggers severe divergence (KL > 4.8 or canary drop to 0.0), even with layer protection and outlier smoothing. Anti-stagnation mechanisms properly caught and aborted these failing retries.

## Factory Version Comparisons (`factory_git_sha`)
- 93d573e
- f425792
- 8db689b
- 48e905f
- 4a44214
- f239886
- f4baf56
- c2ce228
- 5ec2c77
- adc2370
- bcf2a8f
- 6055ba6
- b50f469
- cfc2942
- 1f04e83
- ac52629
- 4866998
- cdee3d0
- 630c75f
- a4f48b3
- 8614bcc
- 6cbe76b
- 7dadaba
- 2d4705d

## Cross-Experiment Findings
### [QUANTIZATION] Catastrophic AWQ_W4A16 Quantization Divergence on Small-Scale Qwen Models
- **Insight:** Applying AWQ_W4A16 quantization to Qwen2.5-0.5B models leads to extreme KL divergence spikes (up to 4.98) and complete canary pass rate collapse, independent of layer protection counts or outlier smoothing transforms.
- **Recommended Action:** Pause automatic W4A16 quantization runs for sub-1B models and prioritize alternative low-bit strategies or higher precision baselines.
- **Expected Impact:** Prevents wasted compute cycles on unrecoverable quantization trajectories and reduces abort rates.
- **Evidence IDs:** `hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_control_iter1, hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_treatment_iter1, qwen__qwen2.5-0.5b_20261221_081423_iter2`

### [MERGE] TIES and DARE-TIES Preserve Healthy ESD Spectra
- **Insight:** Merging via TIES and DARE-TIES maintains post-merge mean alpha values within the stable 2.0 to 6.0 range, successfully avoiding structural collapse during weight combination.
- **Recommended Action:** Maintain current merge densities (0.3 to 0.7) while exploring subspace-projected TIES variations.
- **Expected Impact:** Sustains high structural integrity and stable task vector integration prior to downstream steps.
- **Evidence IDs:** `p2merge_qwen2_20261221_083729_iter1, p2merge_qwen2_20261221_083729_iter2, p2merge_qwen2_20261221_083729_iter3`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement automated fallback from W4A16 to W8A16 when model parameter count falls below 1 billion.
- Add pre-quantization sensitivity heuristics in 05_surgical_quant to dynamically adjust clipping thresholds.

### Policies & Declarative Config (`config/foundry.yaml`)
- Update policy_quant.md to enforce an automatic abort on models under 1B parameters when KL divergence exceeds 1.0 on the first quantization retry.
- Mandate evaluation on secondary lightweight instruction benchmarks before triggering quantization.

### Priority Model Families to Discover Next
`qwen2`, `llama`
