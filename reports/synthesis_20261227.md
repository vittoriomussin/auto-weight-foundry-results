# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T13:04:24.810041+00:00`
- **Factory Git SHA:** `946334c`
- **Experiments Reviewed:** `176`
- **Intermediate Trace Steps Inspected:** `555`

## Executive Summary
Review of 176 ledger experiments (555 trace steps across 156 traced runs and 19 profiled models) reveals a low 4.0% promotion rate (7 promoted, 31 aborted) constrained by all three research pillars. In Area 1 (Interpretability), mean localization-causal alignment is critically weak at 0.1123, with negative correlations in math and recent backward_atp runs (as low as -0.5315 on Qwen2.5-Math-1.5B-Instruct and -0.1049 on Llama-3.2-3B-Instruct) alongside uncalibrated Super Weight spikes (148-193 hits) on models lacking causal patching. In Area 2 (Merging), ties suffers a 62.9% abort rate across 35 runs amid 31-35% WeightWatcher ESD traps (alpha < 2), while subspace_projected_ties remains untested and sp_lora_merge is missing. In Area 3 (Surgical Quantization), AWQ_W4A16 with knapsack_skill_alpha hits an irreducible KL divergence floor above the 0.08 gate on recent Instruct models (0.17212 on Llama-3.2-3B-Instruct; 0.30139 on Qwen2.5-1.5B-Instruct) despite achieving 100% canary and JSON retention and expanding 8-bit protection up to 150 of 196 layers. All 10 pending backlog models are recent general, instruct, or coding models under 7B and require no skips.

## Factory Version Comparisons (`factory_git_sha`)
- Early super_weight_only / pre-knapsack SHAs (4a44214, 48e905f, 8db689b, adc2370, f425792, f4baf56, c2ce228) produced uniform failure with KL 4.86-4.99 and canary 0.0.
- Mid-history qwen2 regression cluster (cdfdcef, de4818f, e2bea33, e61b806, 7d9a525, 9654b79, 615eb43, 4ab6036, d354ecd, 172c2c6) suffered catastrophic KL explosions (8.36-30.64) and 0.0 canary retention.
- Peak promoted SHAs (f71f9bb, 6aeaac2, 617ab26, ecab1b9, e731742) achieved KL 0.04472-0.06405 and 0.50-0.75 canary (0.526-2.094 GB VRAM) using knapsack_skill_alpha and outlier_smooth on smaller or well-aligned models.
- Latest backward_atp + cloudflare_r2 SHAs (3e02471, d7148e9, d307967..fdd32b3, 18b03d5..fe38962) cut localization runtime from ~500s to 13-40s and preserved 100% canary/JSON retention, but revealed a persistent AWQ KL floor (0.170-0.285) and zeroed estimated_vram_gb telemetry.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak localization-causal alignment and uncalibrated Super Weight sharpness degrade knapsack layer selection
- **Insight:** Across 16 causally patched models, mean Spearman alignment between skill localization and causal patching recovery is only 0.1123, turning strongly negative on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), TinyLlama-1.1B-step-50K-105b (-0.3077), and recent backward_atp runs on unsloth/Llama-3.2-3B-Instruct (-0.1049) and unsloth/Qwen2.5-1.5B-Instruct (0.0559). Additionally, Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 exhibit uncalibrated Super Weight counts (148-193 vs 9-20 typical) and zero causal critical circuits, while super_weight_only selection yields catastrophic KL (4.92335) and 0.0 canary retention.
- **Recommended Action:** Replace heuristic localizer weighting with empirical Fisher-diagonal or causal-circuit-weighted knapsack scoring (HYP-QUANT-2026-009 and HYP-SKILL-2026-001), enforce relative kurtosis/percentile gating for Super Weight sharpness, and rerun causal patching on the 3 models with null alignment.
- **Expected Impact:** Raise mean localization-causal alignment above 0.45 and eliminate wasted 8-bit budget on non-causal layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [QUANTIZATION] AWQ W4A16 hits a KL divergence floor above 0.08 despite 100% canary and JSON retention and heavy 8-bit protection
- **Insight:** In the latest runs, unsloth/Llama-3.2-3B-Instruct (1.0 canary retention at 0.75, 1.0 JSON retention at 0.6) and unsloth/Qwen2.5-1.5B-Instruct (1.0 canary retention at 0.875, 1.0 JSON retention at 1.0) hit a KL floor at 0.17004-0.17212 (90/196 layers in 8-bit) and 0.28452-0.30139 (150/196 layers in 8-bit), forcing 5-iteration aborts. Outlier_smooth reduces KL substantially compared to identity (best KL 0.05468 vs 0.20841), but cannot overcome quantization clipping error alone.
- **Recommended Action:** Implement and test mse_weight_clip (HYP-WEIGHT-2026-001), grasp_transform closed-form nullspace weight transformation (HYP-LIT-2612_30560), and 8-bit vocabulary/head projection protection (HYP-QUANT-2026-008) before expanding keep_8bit_layers past 50% of model layers.
- **Expected Impact:** Break the 0.08 KL divergence gate on 1.5B-3B Instruct models within 2-3 iterations instead of exhausting max_iterations=5.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] High TIES merge abort rate (62.9%) coincides with prevalent WeightWatcher ESD traps and unused subspace operators
- **Insight:** WeightWatcher ESD audits show 31.17%-35.20% of layers fall in alpha < 2 traps (38-69 traps per model, mean_alpha 2.32-2.76). Raw weight-space ties merging has a 62.9% abort rate across 35 runs, whereas dare_ties has only 2 runs (best KL 0.15134), registered subspace_projected_ties has 0 runs, and literature-recommended sp_lora_merge is not yet implemented.
- **Recommended Action:** Schedule baseline runs of subspace_projected_ties and implement the sp_lora_merge plugin to isolate task vectors in orthogonal SVD subspaces prior to merging.
- **Expected Impact:** Reduce merge abort rate below 25% and preserve pre-merge ESD alpha distributions across Llama, Qwen, Gemma, SmolLM, and Phi families.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-in_20261221_152233_iter1`

### [EFFICIENCY] backward_atp delivers 10x faster localization, but cloudflare_r2 VRAM telemetry and mixed-precision memory scaling are broken
- **Insight:** Switching from wanda_forward (419-686s) to backward_atp (13-40s) reduced 01b_skill_localization latency by over 10x, though literature_strategy_summary fails to register backward_atp usage (showing wanda_forward run_count=0). Meanwhile, cloudflare_r2 quantization steps report estimated_vram_gb=0.0, and expanding keep_8bit_count from 65 to 90 on Llama-3.2-3B-Instruct or 115 to 150 on Qwen2.5-1.5B-Instruct yields near-zero peak_vram_gb change (6.1012->6.0976 GB and 2.9365->2.9307 GB).
- **Recommended Action:** Compute estimated_vram_gb prior to remote R2 upload, register backward_atp in the technique matrix, and audit AWQ mixed-precision packing so 4-bit layers do not retain FP16/8-bit buffer overhead.
- **Expected Impact:** Restore accurate VRAM budget telemetry and achieve genuine VRAM reduction as protected layer counts are tuned.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic KL explosions (8.36-30.64) in qwen2 and zero-canary aborts in TinyLlama expose unguarded pipeline states
- **Insight:** Mid-history qwen2 revisions experienced extreme KL spikes up to 30.64146 with 0.0 canary (shas 9654b79, 7d9a525, 172c2c6, 4ab6036, 615eb43, e61b806, cdfdcef), while TinyLlama checkpoints aborted with 0.0-0.0625 canary even when KL passed <=0.08 (0.03217 on sha 09fb531/10f1f3e). Zero-canary models distort aggregate family metrics and waste retry iterations.
- **Recommended Action:** Enforce a pre-quantization FP16 canary sanity gate (aborting models whose unquantized FP16 canary pass rate < 0.25 before quantization) and add a KL > 2.0 early-abort circuit breaker.
- **Expected Impact:** Eliminate wasted quantization retries on incompetent base checkpoints and prevent catastrophic KL regressions from polluting selector statistics.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter1, tinyllama__tinyllama-1.1b-interm_p1quant_iter2, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement grasp_transform (closed-form target-aware nullspace weight transform) and mse_weight_clip (per-channel MSE-optimal clipping) in the weight_transform plugin registry.
- Implement sp_lora_merge in the merge_operator registry and wire subspace_projected_ties into default merge hypothesis sweeps.
- Add fisher_diag_knapsack and causal_circuit_weighted layer selectors to replace pure skill-alpha weighting when localization_causal_alignment < 0.25.
- Calibrate Super Weight detection using layer-normalized activation outlier ratios (z-score/kurtosis) so unpatched models do not trigger 148-193 false-positive Super Weights.
- Fix estimated_vram_gb calculation in 05_surgical_quant when storage=cloudflare_r2, and register backward_atp in the skill_localizer usage tracker.
- Add an unquantized FP16 canary baseline gate before 05_surgical_quant and fix AWQ mixed-precision packing to realize VRAM savings when varying keep_8bit_count.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate and block super_weight_only in the layer_selector registry (already falsified with KL ~4.92 and 0.0 canary).
- Skip quantization experiments on base/intermediate checkpoints whose FP16 canary_pass_rate is below 0.25.
- Require causal patching completion (non-null localization_causal_alignment) before allowing a profiled model to enter surgical quantization.
- Cap keep_8bit_layers expansion at 45% of total linear layers in supervisor retries; if KL > 0.08 with 100% canary/JSON retention, switch weight_transform (e.g., mse_weight_clip or grasp_transform) or protect lm_head/embed_tokens in 8-bit rather than blindly adding transformer blocks.
- Trigger early ABORT_AND_ARCHIVE on any quantization iteration where KL > 2.0 or KL regresses across two consecutive protected-layer expansions.

### Priority Model Families to Discover Next
`gemma2`, `smollm`, `phi3`, `qwen2`, `llama`
