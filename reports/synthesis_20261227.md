# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T13:44:16.776292+00:00`
- **Factory Git SHA:** `1263603`
- **Experiments Reviewed:** `184`
- **Intermediate Trace Steps Inspected:** `576`

## Executive Summary
Across 184 experiments and 576 trace steps (current SHA 1263603), the foundry shows strong infrastructure throughput (0 step failures) and functional retention on recent Llama-3.2 and Qwen2.5 Instruct runs, but faces three systemic bottlenecks across its research pillars. First, interpretability localization-causal alignment averages just 0.1479 across 17 patched models, worsened by a recent shift from wanda_forward to backward_atp (alignment -0.1049 on Llama-3.2-3B-Instruct and 0.0559 on Qwen2.5-1.5B-Instruct) and uncalibrated Super Weight thresholding (148-193 hits with 0 critical circuits on three models). Second, merging remains over-reliant on raw TIES (62.9% abort rate across 35 runs) while subspace_projected_ties sits unused (0 runs) and sp_lora_merge is unimplemented. Third, AWQ W4A16 quantization hits a KL floor above 0.08 (0.1218 to 0.3014) even with 90-150 protected 8-bit layers and 100% canary/JSON retention, causing repeated MAX_ITERATIONS=5 aborts while missing newer weight_transform and layer_selector plugins (grasp_transform, mse_weight_clip, fisher_diag_knapsack). The 9-model pending backlog already meets hygiene rules (all recent base/instruct/coding models under 7B).

## Factory Version Comparisons (`factory_git_sha`)
- Early TinyLlama/Qwen2.5-0.5B SHAs (e.g. 48e905f, 4a44214, 5ec2c77, 6055ba6) plus mid-series outlier SHAs (615eb43, 9654b79, 7d9a525, 172c2c6) produced catastrophic KL divergence (4.85 to 30.64) and 0.0 canary pass rate, largely driven by super_weight_only and unsmoothed quantization.
- Mid-series promoted SHAs (b2595c0 KL=0.05468 canary=0.0; f71f9bb KL=0.04472 canary=0.75; ecab1b9 KL=0.06279 canary=0.75; e731742 KL=0.06405 canary=0.625; 6aeaac2 KL=0.05789 canary=0.25; 617ab26 KL=0.06177 canary=0.5; e4f1715 KL=0.07769 canary=0.625) established strong KL/VRAM baselines using knapsack_skill_alpha and outlier_smooth.
- Latest SHAs (3e02471, d7148e9, d307967 through fdd32b3, 18b03d5 through fe38962) achieved 25-27 tok/s inference speed, 100% canary retention, and 100% JSON compliance on 1.5B-3B instruct models, but introduced two regressions: backward_atp dropped localization_causal_alignment to -0.1049/0.0559, R2 storage logged estimated_vram_gb=0.0, and AWQ W4A16 stalled above KL=0.12-0.30 triggering MAX_ITERATIONS=5 aborts.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-Causal Alignment and Super Weight Threshold Collapse
- **Insight:** Mean Spearman alignment between 01b skill localization and 01c causal patching is 0.1479 across 17 models, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), TinyLlama-1.1B-step-50K-105b (-0.3077), and Llama-3.2-3B-Instruct (-0.1049). Additionally, Qwen/Qwen2.5-0.5B (162), Qwen/Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) exhibit blown-up Super Weight counts with 0 critical circuits and null alignment, indicating lack of percentile/z-score sharpness calibration.
- **Recommended Action:** Implement causal_circuit_knapsack selector weighting 01c causal recovery over raw 01b saliency, enforce relative outlier z-score thresholding (e.g. >5 sigma over layer median) for Super Weight detection, and fix 01c patching fallback when critical_circuits equals 0.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.45, eliminate null patching runs, and prevent wasted 8-bit protection budget on non-causal weights.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [REGRESSION] backward_atp Localizer Speedup Degrades Causal Alignment vs wanda_forward
- **Insight:** Recent SHAs 3e02471 and d7148e9 switched 01b_skill_localization from wanda_forward (419-686s) to backward_atp (13.2-40.2s). While runtime dropped by >10x, localization_causal_alignment collapsed to -0.1049 on Llama-3.2-3B-Instruct and 0.0559 on Qwen2.5-1.5B-Instruct compared to 0.4965 (Llama-3.2-1B-Instruct) and 0.7180 (Qwen2.5-Coder-3B-Instruct) under wanda_forward.
- **Recommended Action:** Revert default 01b skill_localizer to activation-aware wanda_forward with batched token calibration to keep runtime under 120s, or implement a two-stage localizer that uses backward_atp only for candidate pre-filtering followed by forward activation-weight product scoring.
- **Expected Impact:** Restore positive causal alignment (>=0.40) on Llama-3.2-3B and Qwen2.5-1.5B while preserving <150s profiling latency.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [QUANTIZATION] AWQ W4A16 Hits KL > 0.08 Floor Despite 100% Canary/JSON Retention and 90-150 Protected Layers
- **Insight:** All three recent instruct pipelines hit MAX_ITERATIONS=5 and were aborted solely for kl_divergence_vs_fp16 > 0.08 (0.12175 at 92 layers on Llama-3.2-1B-Instruct, 0.17212 at 90 layers on Llama-3.2-3B-Instruct, and 0.30139 at 150 layers on Qwen2.5-1.5B-Instruct), even though canary retention was 1.0 (0.625-0.875 absolute) and JSON schema retention was 1.0 (0.8-1.0 absolute). Expanding knapsack_skill_alpha past ~146 layers on Qwen2.5-1.5B-Instruct even regressed KL from 0.28452 to 0.30139.
- **Recommended Action:** Implement grasp_transform, mse_weight_clip, and fisher_diag_knapsack plugins to reduce W4A16 rounding error in unprotected layers, and test NVFP4 / GGUF_Q4_K_M on stalled models rather than endlessly adding keep_8bit_layers.
- **Expected Impact:** Break the AWQ W4A16 KL floor below 0.08 on Llama-3.2 and Qwen2.5 models while lowering abort rates on functional models.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] TIES Merge Suffers 62.9% Abort Rate While Subspace-Projected Plugins Remain Unused
- **Insight:** Of 35 logged ties merge runs, 62.9% aborted (mean_kl=0.03217 best case, but severe canary collapse to 0.0-0.0556 on TinyLlama merges), while dare_ties has only 2 runs and registered subspace_projected_ties has 0 runs. High-priority literature recommendation sp_lora_merge is not yet implemented.
- **Recommended Action:** Enable subspace_projected_ties in merge sweep policies, deprecate raw ties as default when inter-task cosine similarity shows interference, and implement sp_lora_merge for functional subspace decomposition.
- **Expected Impact:** Cut merge abort rate from 62.9% to under 25% and improve post-merge ESD alpha preservation and canary retention.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-interm_p1quant_iter2, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

### [EFFICIENCY] Telemetry Blind Spots and Inconsistent Promotion Gates Across Revisions
- **Insight:** When storage=cloudflare_r2 is used in 05_surgical_quant (SHAs d307967, 18b03d5), estimated_vram_gb logs as 0.0 despite actual peak_vram_gb of 6.1012 GB and 2.9365 GB in 05b_fast_eval. Furthermore, technique_usage_matrix reports run_count=0 for wanda_forward despite extensive 01b usage, and historical promoted baselines show inconsistent gating (b2595c0 promoted with canary=0.0; 73fe9b8 promoted with KL=0.08622).
- **Recommended Action:** Fix R2 artifact size/VRAM estimation in 05_surgical_quant, wire 01b skill_localizer plugin IDs into technique_usage_matrix aggregation, and standardize promotion gates in 06_supervisor_decision.
- **Expected Impact:** Accurate knapsack VRAM budgeting for R2 runs, complete plugin observability, and fair cross-revision promotion decisions.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement sp_lora_merge (merge_operator) and activate subspace_projected_ties in default merge pipelines to address the 62.9% TIES abort rate.
- Implement grasp_transform and mse_weight_clip (weight_transform) plus fisher_diag_knapsack and causal_circuit_knapsack (layer_selector) to break the AWQ W4A16 KL floor.
- Fix 01b_skill_localization localizer selection: restore activation-aware wanda_forward (batched for speed) or add hybrid backward_atp candidate filter + forward saliency scoring, and calibrate Super Weight outlier z-score thresholding to avoid 148-193 false positives.
- Fix 01c_causal_patching so models with 0 initial critical_circuits trigger adaptive perturbation scaling rather than logging null alignment.
- Fix estimated_vram_gb computation in 05_surgical_quant when storage=cloudflare_r2, and wire 01b skill_localizer metrics into technique_usage_matrix.
- Deprecate and deregister super_weight_only layer_selector plugin (mean_kl=4.92335, 0.0 canary).

### Policies & Declarative Config (`config/foundry.yaml`)
- Update 06_supervisor_decision quantization policy: allow conditional promotion or automatic backend switch (to NVFP4 or GGUF_Q4_K_M with I/O+MLP protection) when canary_retention=1.0 and json_retention=1.0 plateau at KL between 0.08 and 0.20, instead of burning 5 AWQ iterations.
- Enforce strict minimum canary_pass_rate > 0.0 (and canary_retention >= 0.8) for all baseline promotions so canary=0.0 runs like b2595c0 cannot be promoted.
- Enforce minimum localization_causal_alignment >= 0.25 gate before trusting skill-weighted knapsack selection; fall back to fisher_diag_knapsack when alignment is low or negative.
- Deduplicate pending_backlog_models against already-profiled canonical weights (e.g. skip redundant unsloth/Llama-3.2-1B if NousResearch/Llama-3.2-1B is already profiled, unless testing a distinct tokenizer/template).

### Priority Model Families to Discover Next
`gemma2`, `smollm`, `phi3`, `mistral`
