# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-28T12:53:22.822876+00:00`
- **Factory Git SHA:** `0d3d469`
- **Experiments Reviewed:** `40`
- **Intermediate Trace Steps Inspected:** `694`

## Executive Summary
Across 40 logged experiments and 694 trace steps spanning 21 profiled models, only 1 run (SHA e0ab42e, KL=0.07997) achieved promotion while 13 ledger runs aborted and family coverage remains heavily skewed toward qwen2 (38 runs vs 2 llama runs). Area 1 Interpretability exhibits weak localization-causal alignment (mean Spearman 0.1588 across 18 models), driven by backward_atp regressions relative to wanda_forward and a Super Weight sharpness collapse (148-193 super weights, 0 causal circuits) on 3 models. Area 2 Merging shows a 62.9% abort rate for raw TIES across 35 literature runs with subspace_projected_ties unused and sp_lora_merge unimplemented. Area 3 Surgical Quantization under AWQ_W4A16 with outlier_smooth and knapsack_skill_alpha hits an insurmountable KL plateau (>0.12-0.30 vs the <=0.08 gate) on Llama-3.2-1B/3B-Instruct and Qwen2.5-1.5B-Instruct despite 100% canary/JSON retention and 8-bit protection up to 76% of layers, confirming the need for closed-form weight transforms (GRASP, Hadamard rotation, MSE clipping) and error-aware knapsack selectors.

## Factory Version Comparisons (`factory_git_sha`)
- SHA e0ab42e is the sole promoted revision in the 40-row ledger (mean_kl=0.07997, canary=0.625, vram=0.516GB), matched in KL by e7f5fb1 (0.07997) and closely followed by 1fddc5d/2629308/63f063b/d4ba1b2/ebb38e7 (0.08306 KL, 0.528GB VRAM).
- SHAs 04c5874 and 28a14e0 represent severe regressions (mean_kl=15.14237, canary=0.0, aborted in 28a14e0), while 7254b70/83cf452/3604df1/dc3d3ea/baed208/283b9b0/437eb32 degraded into the 0.52-0.68 KL range.
- SHAs e7b1a5e vs 3e02471 on unsloth/Llama-3.2-3B-Instruct demonstrate that switching 01b from backward_atp (3e02471) to wanda_forward (e7b1a5e) improved localization_causal_alignment from -0.1049 to +0.3846 while tuning recommended_keep_8bit_count from 118 down to 49.
- SHAs 9092baf/df5cdb6 vs d307967/11a39f5 on Llama-3.2-3B-Instruct reflect Era-2 guardrail enforcement: df5cdb6 triggered an immediate est_bpw=6.03 >= 5.00 abort, whereas later runs with outlier_smooth lowered KL from 0.21223 to 0.17004 but still stalled at MAX_ITERATIONS=5.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-Causal Alignment and backward_atp Regression
- **Insight:** Mean localization-causal Spearman alignment across 18 models is only 0.1588, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-1.1B-step-50K-105b (-0.3077). Directly comparing runs on unsloth/Llama-3.2-3B-Instruct shows backward_atp achieved -0.1049 alignment (and 0.0559 on Qwen2.5-1.5B-Instruct) whereas wanda_forward achieved +0.3846 on the exact same model. Additionally, causal circuit weights from 01c are not systematically incorporated into initial knapsack_skill_alpha selection (HYP-SKILL-2026-001 remains open).
- **Recommended Action:** Set wanda_forward as default over backward_atp for 01b, upgrade 01b to combine Wanda activation-weight saliency with first-order gradient attribution (or causal-circuit-weighted scoring), and integrate 01c causal recovery scores directly into knapsack_skill_alpha bit-allocation.
- **Expected Impact:** Raise mean localization-causal alignment above 0.45 and reduce wasted protected 8-bit layers during early quantization iterations.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [INTERPRETABILITY] Super Weight Sharpness Collapse and Missing Causal Patching on 3 Models
- **Insight:** Three of the 21 profiled models (Qwen/Qwen2.5-0.5B with 162 super weights, Qwen/Qwen3-0.6B with 193, and TinyLlama/TinyLlama-1.1B-Chat-v1.0 with 148) exhibit roughly 10x super weight inflation compared to the 9-20 range on all other models, alongside causal_critical_count=0 and null localization_causal_alignment. This indicates an unnormalized magnitude/outlier threshold in 01b and silent skipping or failure of 01c causal patching.
- **Recommended Action:** Replace absolute/per-tensor super weight thresholding in 01b with adaptive z-score or IQR peak-sharpness detection capped per block, and enforce a mandatory 01c retry/non-null gate before proceeding to downstream quant or merge stages.
- **Expected Impact:** Restore sharp super weight localization (<25 per model) and eliminate null causal profiles across all 21+ profiled models.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [MERGE] High TIES Merge Abort Rate and Unexercised Subspace Projection Operators
- **Insight:** Across 35 literature-tracked runs, ties suffers a 62.9% abort rate due to subspace interference and ESD degradation, while dare_ties has only 2 runs (0.0% abort, best_kl=0.15134), subspace_projected_ties has 0 runs, and sp_lora_merge remains unimplemented. Furthermore, the current 40-experiment ledger is dominated by qwen2 quantization runs with minimal recent Area 2 merge and post-merge ESD verification traces.
- **Recommended Action:** Implement the sp_lora_merge plugin, prioritize benchmarking subspace_projected_ties and dare_ties alongside 02_orthogonality and 04_post_merge_esd checks on llama and qwen2 pairs, and require post-merge alpha trap monitoring.
- **Expected Impact:** Cut merge abort rate below 20% and preserve spectral alpha stability (mean alpha near 2.3-2.8) across merged checkpoints.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [QUANTIZATION] AWQ_W4A16 Hits a Hard KL Plateau Under outlier_smooth Despite Full Canary Retention
- **Insight:** All three recent 5-iteration quantization campaigns achieved 100% canary and JSON retention relative to FP16 but aborted at MAX_ITERATIONS=5 because KL remained above 0.08: Llama-3.2-1B-Instruct stalled at KL=0.12175 (92 protected layers), Llama-3.2-3B-Instruct stalled at KL=0.17212 (90 protected layers, with earlier SHA df5cdb6 hitting the est_bpw=6.03 >= 5.00 guardrail), and Qwen2.5-1.5B-Instruct stalled at KL=0.30139 even with 150 of 196 layers (76.5%) kept in 8-bit. Protecting more layers via knapsack_skill_alpha + outlier_smooth yields diminishing returns and violates bit-budget limits.
- **Recommended Action:** Implement grasp_transform, hadamard_rotation, and mse_weight_clip in weight_transform, add recon_err_knapsack and fisher_diag_knapsack selectors to test HYP-QUANT-2026-009/011 and HYP-WEIGHT-2026-001/004, and expand Llama testing to GGUF_Q4_K_M and NVFP4.
- **Expected Impact:** Break the 0.12-0.30 KL plateau below the <=0.08 promotion gate while keeping average bit-width <=5.0 bpw.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic KL Spike (15.14) and Falsification of super_weight_only
- **Insight:** SHAs 04c5874 and 28a14e0 suffered catastrophic KL divergence (15.14237) and 0.0 canary pass rate, while the super_weight_only selector averaged 0.24623 KL across 10 ledger runs and hit 4.86116 best_kl in the literature matrix without a single promotion. Conversely, alpha_only averaged 0.08306 KL across 5 runs (matching or beating knapsack_skill_alpha on baseline KL) but still lacks causal protection.
- **Recommended Action:** Deprecate and blocklist super_weight_only in the selector registry immediately, and add a fast pre-quant sanity check that aborts on logit NaN/KL > 2.0 before logging full eval retries.
- **Expected Impact:** Eliminate 100% of catastrophic 15+ KL failures and reclaim wasted GPU evaluation cycles.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [EFFICIENCY] Telemetry Blind Spots and Wasted Iterations on Low-Capability Checkpoints
- **Insight:** Three operational gaps reduce experimental velocity: (1) 05_surgical_quant logs estimated_vram_gb=0.0 whenever storage=cloudflare_r2 is used; (2) literature_strategy_summary reports run_count=0 for wanda_forward despite active trace execution in 01b; and (3) undertrained checkpoints such as TinyLlama-1.1B-step-50K-105b waste multi-iteration quant cycles achieving KL=0.03217 with 0.0 canary pass rate.
- **Recommended Action:** Compute estimated_vram_gb directly from tensor state/model config before R2 upload, fix telemetry aggregation between 01b trace steps and technique_usage_matrix, and gate out FP16 baselines with canary_pass_rate < 0.25 prior to quantization.
- **Expected Impact:** Ensure accurate VRAM/bit-budget accounting, reliable strategy tracking, and immediate avoidance of non-viable checkpoint runs.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement sp_lora_merge in the merge_operator plugin registry and run comparative sweeps against subspace_projected_ties and dare_ties with 02_orthogonality and 04_post_merge_esd checks.
- Implement grasp_transform, hadamard_rotation, and mse_weight_clip in the weight_transform registry, and add recon_err_knapsack and fisher_diag_knapsack in layer_selector to test open hypotheses.
- Update 01b_skill_localization to default to wanda_forward (deprecating backward_atp where uncalibrated), replace raw super weight thresholds with adaptive per-block z-score/IQR sharpness capping (fixing 148-193 super weight spikes), and weight 01c causal recovery into knapsack_skill_alpha.
- Fix estimated_vram_gb reporting in 05_surgical_quant when storage=cloudflare_r2, and fix telemetry ingestion so wanda_forward execution counts populate technique_usage_matrix.
- Deprecate and block super_weight_only in the layer_selector registry and add an early pre-quant FP16 baseline gate (abort if FP16 canary_pass_rate < 0.25).

### Policies & Declarative Config (`config/foundry.yaml`)
- Require non-null 01c_causal_patching alignment and super_weights_count <= 32 before admitting any profiled model to Area 2 merge or Area 3 surgical quantization.
- Enforce a 2-iteration diminishing-returns early-stop policy in 06_supervisor_decision: if KL drops by < 0.015 across consecutive iterations or est_bpw approaches 4.8, switch weight_transform (e.g., grasp_transform or hadamard_rotation) instead of monotonically expanding keep_8bit_layers up to 5 iterations.
- Schedule mandatory Area 2 merge experiments (dare_ties, subspace_projected_ties, sp_lora_merge) whenever a family accumulates >= 2 promoted or profiled instruct/coder checkpoints, ensuring balanced progress across all three research pillars.
- Expand llama quantization coverage beyond AWQ_W4A16 to include GGUF_Q4_K_M and NVFP4 to match qwen2 cross-format comparability.

### Priority Model Families to Discover Next
`gemma2 (via unsloth/gemma-3-1b-it to open Gemma 3 coverage under 7B and break qwen2 concentration in the 40-row ledger from 95% to <60%)`, `smollm (via HuggingFaceTB/SmolLM3-3B and SmolLM3-3B-Base to evaluate Area 1/2/3 generalization on non-Qwen/non-Llama 3B architectures under 7B)`, `phi3 (via microsoft/Phi-4-mini-instruct to test quantization outlier resilience and causal circuit localization on Phi-4 3.8B attention/MLP blocks)`, `llama (rebalance from 2 to >=10 ledger runs via unsloth/Llama-3.2-1B and Llama-3.2-3B-Instruct across GGUF_Q4_K_M, NVFP4, and new weight transforms)`, `qwen2 (focus exclusively on Qwen3-0.6B-Base, Qwen3-1.7B, Qwen3-1.7B-Base, and Qwen2.5-Coder-1.5B/3B while avoiding redundant Qwen2.5 general base/math variants)`
