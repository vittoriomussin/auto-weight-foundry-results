# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T08:31:42.723425+00:00`
- **Factory Git SHA:** `b43fe8d`
- **Experiments Reviewed:** `158`
- **Intermediate Trace Steps Inspected:** `510`

## Executive Summary
Across 158 experiments and 510 trace steps on 18 profiled models (only llama and qwen2 families), factory promotion rate stands at 3.16% (5 promoted, 29 aborted). All three research pillars face structural bottlenecks: (1) Interpretability shows weak mean localization-causal alignment (0.1268), negative alignment on math and early checkpoints (-0.5315 on Qwen2.5-Math-1.5B-Instruct), poor alignment from backward_atp on unsloth/Qwen2.5-1.5B-Instruct (0.0559), 3 models missing causal patching with anomalous 148-193 super weights, and zero causal-circuit-weighted selector runs; (2) Merging suffers a 62.9% abort rate under raw ties while subspace_projected_ties remains unused and sp_lora_merge is unimplemented; (3) Surgical Quantization under AWQ W4A16 hits a KL divergence floor (0.122-0.301) on Llama-3.2-1B-Instruct and Qwen2.5-1.5B-Instruct even after protecting 76-82% of layers in 8-bit and achieving 100% canary/JSON retention, alongside severe KL explosions (4.85-30.64) in several historical SHAs and super_weight_only runs.

## Factory Version Comparisons (`factory_git_sha`)
- Promoted baseline SHAs (f71f9bb KL=0.04472 canary=0.75 VRAM=1.632GB; b2595c0 KL=0.05468 canary=0.0; ecab1b9 KL=0.06279 canary=0.75 VRAM=0.612GB; e731742 KL=0.06405 canary=0.625; 73fe9b8 KL=0.08622 canary=0.625) outperformed all subsequent runs, though b2595c0 slipped through promotion with 0.0 canary.
- Catastrophic regression SHAs (9654b79 KL=30.64146, 7d9a525 KL=23.37887, 172c2c6/d354ecd KL=15.16615, 4ab6036 KL=14.80087, 615eb43 KL=13.41326, e61b806 KL=10.40094, cdfdcef/de4818f KL=9.69539, e2bea33 KL=8.36012) and the super_weight_only cluster (48e905f..f4baf56, KL=4.85-4.99, canary=0.0) explain nearly all of qwen2 mean KL inflation.
- unsloth/Llama-3.2-1B-Instruct progression (7a7180e->5dd5c37->688277e->d1334ac->45f2d04/0dccf68): enabling outlier_smooth at 5dd5c37 and scaling protected layers 68->92 reduced KL monotonically (0.21868->0.12175) with 100% canary/JSON retention, failing only the strict 0.08 KL gate.
- unsloth/Qwen2.5-1.5B-Instruct progression (18b03d5->59c5786->27f27da->ac0fec1->4b6724b/fe38962): using backward_atp (d7148e9, alignment=0.0559) and scaling protected layers 115->150 lowered KL from 0.42407 to 0.28452 at iter4 (ac0fec1) before regressing to 0.30139 at iter5 (4b6724b), while introducing an estimated_vram_gb=0.0 bug under cloudflare_r2.
- 3B-scale cluster (4025339, 5f5cfca, 5f70541, 761c107, 830218a, 9907457): all consumed ~5.94 GB VRAM with strong canary scores (0.75-0.875) but stalled at KL 0.4325-0.53324, confirming AWQ W4A16 scaling limits without MSE weight clipping or GRASP.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak and Uncalibrated Skill Localization Limits Downstream Knapsack Protection
- **Insight:** Mean localization-causal alignment across 15 patched models is only 0.1268, with severe negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-step-50K (-0.3077). Switching 01b_skill_localization to backward_atp cut runtime to 40.2s on unsloth/Qwen2.5-1.5B-Instruct but yielded 0.0559 alignment across only 7 patched skills. Meanwhile, Qwen2.5-0.5B (162), Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) exhibit 10x super-weight inflation and null causal patching, and HYP-SKILL-2026-001 (causal-circuit-weighted selection) remains untested.
- **Recommended Action:** Calibrate per-architecture super-weight outlier thresholds, enforce 8-skill 01c_causal_patching on all models, implement causal_circuit_knapsack selector combining 01c causal recovery with HTSR alpha, and fix technique_usage_matrix tracking for wanda_forward and backward_atp.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.40 and improve KL-per-protected-layer efficiency by 30-50% without bloating keep_8bit_count.
- **Evidence IDs:** `unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [MERGE] Raw TIES Merging Exhibits 62.9% Abort Rate While Subspace Operators Remain Idle
- **Insight:** TIES merging accounts for 35 matrix runs with a 62.9% abort rate, whereas dare_ties had 0% aborts across 2 runs and subspace_projected_ties has 0 runs despite being registered. Pre-quant merge evaluations (e.g., tinyllama-1.1b-ch iter1 and SHAs bd647ef, 93d573e, b50f469) already exhibit low canary pass rates (0.0833-0.3333) and 0.0 JSON compliance before quantization, indicating severe subspace interference from raw weight-space arithmetic and lack of sp_lora_merge.
- **Recommended Action:** Deprioritize raw ties in favor of activating subspace_projected_ties and implementing the HIGH-priority sp_lora_merge plugin with pre-merge orthogonality and ESD alpha diagnostics.
- **Expected Impact:** Reduce merge-stage abort rate from 62.9% to under 20% and preserve baseline canary/JSON compliance prior to quantization.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-ch_20261221_112005_iter1`

### [QUANTIZATION] AWQ W4A16 Hits a KL Divergence Floor Despite 76-82% Layer Protection and 100% Canary Retention
- **Insight:** Both unsloth/Llama-3.2-1B-Instruct and unsloth/Qwen2.5-1.5B-Instruct achieved 1.0 canary retention and 1.0 JSON schema retention under AWQ W4A16 with outlier_smooth, yet aborted at iteration 5 because KL stalled at 0.12175 (92/112 layers in 8-bit) and 0.30139 (150/196 layers in 8-bit). Adding layers beyond ~65% yielded diminishing or negative KL returns (0.28452 to 0.30139 on iter4->iter5). Transform plugins mse_weight_clip (HYP-WEIGHT-2026-001), grasp_transform (HYP-LIT-2612_30560), and NVFP4 (HYP-QUANT-2026-007) remain unimplemented.
- **Recommended Action:** Implement mse_weight_clip, grasp_transform, and NVFP4 quantization/transform plugins, cap keep_8bit_count at 50% of layers, and pivot transforms instead of monotonically expanding 8-bit protection past iteration 2.
- **Expected Impact:** Break the AWQ KL divergence floor below 0.08 while reducing memory footprint by keeping more layers in 4-bit.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1, unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic KL Explosions (4.85-30.64) and Falsified super_weight_only Degrade Qwen2 Averages
- **Insight:** Twelve SHAs (9654b79 at 30.64, 7d9a525 at 23.38, 172c2c6 and d354ecd at 15.17, 4ab6036 at 14.80, 615eb43 at 13.41, e61b806 at 10.40, cdfdcef and de4818f at 9.70, e2bea33 at 8.36, 55331bf at 5.16) plus an 11-SHA cluster at KL 4.85-4.99 (including super_weight_only at mean KL 4.92335) produced 0.0 canary pass rates, pulling qwen2 mean KL to 1.81705 across 132 runs versus 0.10653 for llama.
- **Recommended Action:** Deprecate super_weight_only immediately, add an automated numerical sanity check on quantized weights/scales before 05b_fast_eval, and enforce single-step abort without retry whenever KL exceeds 2.0.
- **Expected Impact:** Eliminate wasted evaluation cycles on broken quant configurations and prevent corrupted runs from skewing family-level metrics.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [EFFICIENCY] Telemetry Blind Spots Under R2 Storage and Multi-Iteration Budget Waste
- **Insight:** When storage=cloudflare_r2 in 05_surgical_quant, estimated_vram_gb logs as 0.0 across all iterations while actual peak_vram_gb remains ~2.93 GB. Eval throughput varies 13x (2.07 tok/s / 808s on local Llama-3.2-1B-Instruct vs 27.18 tok/s / 36s on R2 Qwen2.5-1.5B-Instruct), and the supervisor repeatedly burns all 5 iterations (~35-45 min per model) on unreachable KL <= 0.08 targets despite flat KL slopes.
- **Recommended Action:** Fix VRAM estimation for cloudflare_r2 artifacts, enforce early-stop or transform-switch rules when dKL < 0.02 between iterations, and standardize fast_eval batching/KV-cache settings to eliminate 2 tok/s bottlenecks.
- **Expected Impact:** Cut average experiment wall-clock time by ~40% and restore accurate VRAM tracking for knapsack budget constraints.
- **Evidence IDs:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter4, unsloth__llama-3.2-1b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement causal_circuit_knapsack (HYP-SKILL-2026-001) in layer_selector to weight 01c_causal_patching circuit recovery scores directly alongside HTSR alpha and outlier sensitivity.
- Fix 01b_skill_localization super-weight threshold calibration per architecture (eliminating 148-193 false-positive super weights on Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0) and log localizer plugin names (wanda_forward, backward_atp) into technique_usage_matrix.
- Implement mse_weight_clip (HYP-WEIGHT-2026-001), grasp_transform (HYP-LIT-2612_30560), and NVFP4 / Round-the-Sink (HYP-QUANT-2026-007, HYP-LIT-2612_21533) plugins to break the AWQ KL divergence floor.
- Implement sp_lora_merge (HIGH-priority gap) and wire pre-merge orthogonality + ESD alpha checks into merge_operator while deprecating super_weight_only in layer_selector.
- Fix estimated_vram_gb=0.0 telemetry bug in 05_surgical_quant when storage=cloudflare_r2, and add a pre-eval NaN/scale sanity check + KL > 2.0 circuit breaker.

### Policies & Declarative Config (`config/foundry.yaml`)
- Update policy_quant.md: enforce a maximum keep_8bit_count cap of 50% of linear layers, add a minimum canary_pass_rate > 0.0 gate to block degenerate promotions like b2595c0, and introduce a dual-metric relaxation (KL <= 0.15 when canary_retention >= 0.95 and json_retention >= 0.95) for instruct models until mse_weight_clip/NVFP4 ship.
- Update policy_quant.md: trigger automatic transform/method pivot (e.g., to mse_weight_clip or grasp_transform) or early abort if dKL improvement is < 0.02 between consecutive iterations instead of exhausting all 5 iterations.
- Update policy_interp.md: mandate 8-skill 01c_causal_patching completion on every profiled model and require localization_causal_alignment >= 0.30 before permitting skill maps to dominate knapsack selection (falling back to HTSR alpha + direct causal patching when alignment < 0.20).
- Update policy_merge.md: switch default merge_operator from raw ties to subspace_projected_ties or dare_ties, and require pre-merge canary/JSON fast-eval gating before launching 05_surgical_quant.
- Update policy_backlog.md: prune superseded SmolLM2 models in favor of SmolLM3 and prioritize cross-family expansion into smollm, gemma2/gemma3, phi3/phi4, and qwen3.

### Priority Model Families to Discover Next
`smollm (HuggingFaceTB/SmolLM3-3B, HuggingFaceTB/SmolLM3-3B-Base to break the llama/qwen2 monoculture with a modern 3B architecture).`, `gemma2 / gemma3 (unsloth/gemma-3-1b-it to test RMSNorm and gated-MLP super-weight/KL behavior on a recent 1B instruct model).`, `phi3 / phi4 (microsoft/Phi-4-mini-instruct to evaluate fused QKV/gate-up projections under surgical quantization and causal patching).`, `qwen3 (Qwen/Qwen3-0.6B-Base, Qwen/Qwen3-1.7B, Qwen/Qwen3-1.7B-Base to complete Qwen3 base/instruct coverage and test super-weight calibration).`, `llama 3B scale (unsloth/Llama-3.2-3B-Instruct to pair with Qwen2.5-Coder-3B-Instruct and SmolLM3-3B for 3B-class VRAM/KL scaling laws).`
