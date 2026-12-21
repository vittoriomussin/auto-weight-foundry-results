# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-21T12:24:34.832025+00:00`
- **Factory Git SHA:** `6844de0`
- **Experiments Reviewed:** `40`
- **Intermediate Trace Steps Inspected:** `139`

## Executive Summary
Auto-Weight-Foundry pipeline execution across 40 experiments reveals significant systemic degradation during surgical AWQ quantization (AWQ_W4A16). While merging (TIES/DARE) successfully preserves ESD spectral health (mean alpha stable around 2.2-2.7 with zero conflict score), subsequent quantization attempts across Qwen2, Qwen3, and Llama families consistently suffer catastrophic KL divergence blowups (ranging from 0.12 to 4.94) and near-zero canary recovery. Furthermore, interpretability localization lacks causal patching validation, causing the knapsack_skill_alpha selector to misallocate protected layers.

## Factory Version Comparisons (`factory_git_sha`)
- Revisions ranging from 93d573e to cc80df8 demonstrate consistent merge stability but recurring failure modes in post-merge AWQ quantization, confirming that quantization transforms require extensive hyperparameter retuning independent of merge quality.

## Cross-Experiment Findings
### [QUANTIZATION] Catastrophic KL Divergence and Canary Collapse under AWQ W4A16
- **Insight:** Surgical AWQ quantization fails to protect essential circuits identified by static WANDA saliency alone, driving KL divergence up to 4.94 and completely collapsing canary pass rates to 0.0.
- **Recommended Action:** Integrate causal patching validation into the layer selection pipeline to ensure that selected 8-bit layers are causally critical rather than merely high in gradient magnitude.
- **Expected Impact:** Reduction of post-quantization KL divergence below 0.08 and restoration of canary pass rates above 0.85.
- **Evidence IDs:** `qwen__qwen2.5-0.5b-instruct_20261220_224407_iter2, qwen__qwen2.5-0.5b_20261221_081423_iter3, qwen__qwen3-0.6b_20261221_110328_iter2`

### [INTERPRETABILITY] Absence of Causal Patching Alignment Validation
- **Insight:** Although skill localization successfully identifies Super Weights via WANDA forward passes, `localization_causal_alignment` remains unmeasured because causal patching steps are missing from the trace.
- **Recommended Action:** Implement mandatory causal intervention sweeps in step 01b to calculate Spearman correlation between WANDA saliency and causal recovery scores.
- **Expected Impact:** Higher fidelity layer protection masks and improved correlation with downstream task retention.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, qwen__qwen3-0.6b_20261221_110328_iter1`

### [MERGE] Robust ESD Preservation Across TIES Merges
- **Insight:** WeightWatcher ESD audits confirm that TIES merging maintains healthy spectral exponents (mean alpha ~2.74, zero density in alpha > 6.0 traps), indicating clean subspace compatibility.
- **Recommended Action:** Retain TIES and DARE-TIES merge operators as default baselines while expanding exploration into subspace-projected merging.
- **Expected Impact:** Maintained structural integrity and zero merge-induced parameter corruption.
- **Evidence IDs:** `p2merge_qwen2_20261221_102025_iter3, qwen__qwen2.5-0.5b_20261221_081423_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Add automated causal patching verification routines inside `foundry/interpretability/localization.py` to populate `localization_causal_alignment` metrics.
- Upgrade `knapsack_skill_alpha` selector in `foundry/quantization/selectors.py` to accept multi-objective feedback incorporating both ESD traps and causal criticality scores.
- Implement adaptive outlier smoothing triggers inside `05_surgical_quant` when initial KL divergence exceeds 0.1.

### Policies & Declarative Config (`config/foundry.yaml`)
- Enforce mandatory causal patching validation before any model is cleared for surgical quantization steps.
- Update anti-stagnation rules to automatically switch quantization protection heuristics from static WANDA to hybrid causal-ESD weighting after two consecutive failed iterations.

### Priority Model Families to Discover Next
`qwen2`, `llama`
