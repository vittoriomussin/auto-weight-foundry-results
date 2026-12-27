# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T06:54:15.617018+00:00`
- **Factory Git SHA:** `1150e1a`
- **Experiments Reviewed:** `143`
- **Intermediate Trace Steps Inspected:** `471`

## Executive Summary
Across 143 experiments (471 trace steps) spanning 17 profiled models in llama and qwen2, only 5 runs (3.5%) were promoted while 26 (18.2%) aborted. Area 1 interpretability is a primary bottleneck: mean localization-causal alignment is 0.1119, with negative Spearman correlation on Qwen2.5-Math (-0.4336 to -0.5315) and early TinyLlama checkpoints (-0.3077), near-zero alignment on backward_atp for Qwen2.5-1.5B-Instruct (0.0559), and Super Weight detection exploding to 148-193 weights on 3 models with null causal alignment. Area 2 merging shows a 62.9% abort rate across 35 TIES runs, with subspace_projected_ties unused and sp_lora_merge unimplemented. Area 3 quantization achieves strong canary retention (0.875) and JSON compliance (1.0) on recent Qwen2.5-1.5B-Instruct runs, but KL divergence stalls at 0.2845-0.4241 and VRAM remains 2.93GB despite 150/196 layers kept in 8-bit, while legacy Qwen2 runs suffered catastrophic KL blowups up to 30.64.

## Factory Version Comparisons (`factory_git_sha`)
- Early SHAs (48e905f, 4a44214, 5ec2c77, 6055ba6, 8db689b, adc2370, bcf2a8f, c2ce228, f239886, f425792, f4baf56): uncalibrated quantization and super_weight_only yielded mean_kl 4.85-4.99 and 0.0 canary retention.
- Promoted mid-cycle SHAs (ecab1b9 KL=0.06279 canary=0.75, e731742 KL=0.06405 canary=0.625, f71f9bb KL=0.04472 canary=0.75, 73fe9b8 KL=0.08622 canary=0.625, b2595c0 KL=0.05468 canary=0.0): achieved lowest KL and compact 0.53-1.63GB VRAM, though b2595c0 and 73fe9b8 exposed promotion gate leaks.
- Qwen2 regression cluster (55331bf, 615eb43, 7d9a525, 9654b79, cdfdcef, de4818f, e2bea33, e61b806): catastrophic KL 5.16-30.64 at 0.939-2.891GB VRAM with 0.0 canary retention.
- Recent Qwen2.5-1.5B-Instruct SHAs (18b03d5, 59c5786, 27f27da, ac0fec1, 4b6724b, fe38962): fast_eval throughput improved to ~26-27 tok/s with 0.875 canary and 1.0 JSON compliance, but KL stalled at 0.2845-0.4241 and VRAM remained 2.93GB despite 115-150 protected 8-bit layers.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-Causal Alignment and Super Weight Detection Explosion
- **Insight:** Mean Spearman alignment between 01b saliency and 01c causal patching across 14 evaluated models is only 0.1119. While Llama-3.2-1B-Instruct (0.4965) and Qwen2.5-Coder-0.5B (0.4755) show moderate alignment, Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and backward_atp on Qwen2.5-1.5B-Instruct (0.0559) fail to localize causally critical circuits. Additionally, Qwen/Qwen2.5-0.5B (162), Qwen/Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) exhibit 10x-15x inflated Super Weight counts and 0 critical causal circuits, indicating an uncalibrated outlier threshold in 01b.
- **Recommended Action:** Calibrate Super Weight detection using per-layer MAD or top-k percentile caps (max 24 weights), audit backward_atp gradient scaling versus activation-magnitude Wanda scoring, and activate HYP-SKILL-2026-001 by implementing a causal_circuit_knapsack layer selector that blends 01c patching recovery directly into layer protection weights.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.40, eliminate 148-193 false-positive Super Weight spikes, and improve downstream canary recovery per protected bit.
- **Evidence IDs:** `unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [QUANTIZATION] KL Stagnation and Poor Compression Ratio on Qwen2.5-1.5B-Instruct Under Knapsack Protection
- **Insight:** In unsloth__qwen2.5-1.5b-instruct_p1quant, increasing keep_8bit_layers monotonically from 115 to 150 out of 196 layers with outlier_smooth preserved canary_pass_rate (0.875, ret=1.0) and json_schema_compliance (1.0), yet KL vs FP16 bottomed out at 0.28452 (rebounding to 0.30139 at 150 layers) and peak_vram_gb stayed flat at 2.931-2.937GB. Protecting over 75% of layers at 8-bit defeats 4-bit VRAM compression while still failing the 0.08 KL gate because remaining 4-bit MLP/attention projections retain unrotated activation outliers.
- **Recommended Action:** Implement grasp_transform (HYP-LIT-2612_30560) and Hadamard rotation (HYP-QUANT-2026-006) as weight_transform plugins to suppress outliers before AWQ W4A16, and cap keep_8bit_layers at 35% of total layers during iterative retries.
- **Expected Impact:** Break below 0.08 KL vs FP16 with under 1.5GB peak VRAM on 1.5B models instead of aborting at MAX_ITERATIONS=5 with 2.93GB VRAM.
- **Evidence IDs:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter2, unsloth__qwen2.5-1.5b-instruct_p1quant_iter3, unsloth__qwen2.5-1.5b-instruct_p1quant_iter4, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] High TIES Merge Abort Rate and Unused Subspace Projection Operators
- **Insight:** Across 35 logged TIES merge runs, the abort rate is 62.9%, whereas dare_ties had 0% aborts across 2 runs and subspace_projected_ties remains completely unused (0 runs). In tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, the post-merge 05b_fast_eval already collapsed to canary_pass_rate=0.0833 and json_schema_compliance=0.0 at 2.5612GB VRAM before quantization even began, confirming destructive subspace interference during raw TIES merging.
- **Recommended Action:** Prioritize implementing the sp_lora_merge plugin, run comparative ablation sweeps using subspace_projected_ties and dare_ties on Llama-3.2-1B and Qwen2.5-1.5B, and gate merge outputs on 05b_fast_eval canary retention >= 0.50 before entering surgical quantization.
- **Expected Impact:** Cut merge-stage abort rate below 25% and prevent wasted quantization retry loops on already-degraded merged checkpoints.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1, tinyllama__tinyllama-1.1b-ch_20261221_112005_iter4`

### [REGRESSION] Catastrophic KL Divergence Spikes and Anomalous Baseline Promotions
- **Insight:** Eight qwen2 SHAs (9654b79, 7d9a525, 615eb43, e61b806, cdfdcef, de4818f, e2bea33, 55331bf) suffered catastrophic KL divergence between 5.16 and 30.64 with 0.0-0.125 canary pass rate. Simultaneously, super_weight_only (SHAs 4a44214, f239886) averaged KL 4.92 with 0.0 canary retention. Conversely, promotion criteria appear inconsistent: SHA b2595c0 was promoted with mean_canary=0.0 and SHA 73fe9b8 was promoted with mean_kl=0.08622 (> 0.08 threshold).
- **Recommended Action:** Formally deprecate and block super_weight_only in the layer_selector registry, enforce hard promotion gates requiring kl_divergence_vs_fp16 <= 0.08 AND canary_pass_rate >= 0.60, and add an automatic early-abort check when KL exceeds 2.0 on iteration 1.
- **Expected Impact:** Eliminate invalid baseline promotions and save compute by terminating divergent quant configurations after iteration 1.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2, tinyllama__tinyllama-1.1b-chat-v_p1quant_iter3`

### [EFFICIENCY] Missing VRAM Telemetry on Cloudflare R2 Quantization Artifacts and Slow Eval Latency
- **Insight:** When storage=cloudflare_r2 in 05_surgical_quant for unsloth__qwen2.5-1.5b-instruct_p1quant_iter1 through iter5, estimated_vram_gb logged 0.0 instead of the actual 2.93GB footprint observed in 05b_fast_eval, blinding pre-eval VRAM budget checks. Elsewhere, unsloth__llama-3.2-1b-instruct_p1quant_iter1 spent 808.087s in 05b_fast_eval at 2.07 tokens/s versus 21-36s at 26-27 tokens/s in recent Qwen2.5 runs.
- **Recommended Action:** Compute estimated_vram_gb from in-memory quantized state tensors before uploading artifacts to cloudflare_r2, and enforce batched evaluation / torch.compile warmups on Llama fast_eval.
- **Expected Impact:** Restore accurate pre-eval VRAM accounting for knapsack budget constraints and cut Llama fast_eval latency by >5x.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement causal_circuit_knapsack layer_selector combining 01c causal recovery scores, 01a ESD alpha, and 01b skill saliency to unblock HYP-SKILL-2026-001.
- Fix 01b Super Weight threshold calibration using per-layer MAD normalization and a hard cap of <= 24 Super Weights per model, and investigate negative alignment in backward_atp / wanda_forward.
- Implement grasp_transform and hadamard_rotation weight_transform plugins to resolve activation outliers without requiring 75% 8-bit layer retention.
- Implement sp_lora_merge merge_operator plugin and enable subspace_projected_ties in the default merge sweep pipeline.
- Compute estimated_vram_gb from tensor byte sizes prior to cloudflare_r2 upload in 05_surgical_quant so 0.0GB telemetry bugs do not occur.
- Enforce strict composite promotion validator in 06_supervisor_decision requiring kl_divergence_vs_fp16 <= 0.08, canary_pass_rate >= 0.60, and json_schema_compliance >= 0.80, and deprecate super_weight_only.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only and alpha_only from automated retry schedules; require knapsack_skill_alpha or causal_circuit_knapsack.
- Add a hard 8-bit protection ceiling (e.g., max 40% of linear layers) in policy_quant so iterative retries switch weight_transform (e.g., outlier_smooth -> hadamard_rotation -> grasp_transform) rather than bloating VRAM to FP16 levels.
- Add early-abort rule in policy_quant for KL > 2.0 on iteration 1 and post-merge fast_eval canary_pass_rate < 0.40 before entering surgical quantization.
- Require at least 0.25 localization_causal_alignment in 01c before allowing skill-weighted quantization selectors to run; otherwise fall back to causal-only or ESD-only selectors.

### Priority Model Families to Discover Next
`smollm`, `phi3`, `gemma2`
