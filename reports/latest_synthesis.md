# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T19:39:44.670452+00:00`
- **Factory Git SHA:** `58efc3b`
- **Experiments Reviewed:** `13`
- **Intermediate Trace Steps Inspected:** `636`

## Executive Summary
Across 13 logged ledger experiments (0 promoted, 6 aborted) and 636 trace steps across 181 traced runs, all three research pillars show clear bottlenecks. In Area 1 (Interpretability), mean localization-to-causal alignment is critically low at 0.1588 across 18 patched models; backward_atp yields near-zero or negative Spearman alignment (-0.1049 on Llama-3.2-3B-Instruct, 0.0559 on Qwen2.5-1.5B-Instruct) compared to wanda_forward (0.3846 on Llama-3.2-3B-Instruct), while 3 models suffer Super Weight count explosions (148 to 193) with zero causal circuits. In Area 2 (Layer Merging), Era 2 ledger runs contain zero active merge experiments while historical ties merging suffers a 62.9% abort rate (35 runs) and subspace_projected_ties (0 runs) and sp_lora_merge (unimplemented) remain unused. In Area 3 (Surgical Quantization), AWQ_W4A16 with knapsack_skill_alpha and outlier_smooth hits a KL floor (0.1218 on Llama-3.2-1B-Instruct, 0.1700 on Llama-3.2-3B-Instruct, 0.2845 on Qwen2.5-1.5B-Instruct) that fails the 0.08 KL gate before hitting MAX_ITERATIONS=5 or the est_bpw>=5.00 guardrail, while cloudflare_r2 runs log estimated_vram_gb=0.0. All 10 pending backlog models are recent general base, instruct, or coding models under 7B and should be retained.

## Factory Version Comparisons (`factory_git_sha`)
- 1caae5f vs 34991cc: Identical best ledger KL (0.15987), canary (0.625), and peak VRAM (0.474 GB), with 34991cc recording the supervisor abort decision (0 promotions across both).
- 3f6846c vs b75b959/4cce11b: 3f6846c tested super_weight_only (KL=0.22104, VRAM=0.479 GB, canary=0.625), virtually tied with b75b959/4cce11b knapsack_skill_alpha (KL=0.22593, VRAM=0.464 GB) yet super_weight_only is historically FALSIFIED (KL=4.86116) and deprecated.
- 9092baf/df5cdb6 vs cb4149f/15d5ec7: 9092baf achieved lower KL (0.21223 vs 0.49357) at slightly higher VRAM (6.178 GB vs 6.037 GB) and lower canary (0.75 vs 0.875), before df5cdb6 triggered the est_bpw=6.03 >= 5.00 guardrail abort.
- 7254b70/83cf452 and 37c105e/ccf8365: Worst-performing SHAs in ledger with KL=0.61199 (canary=0.375, VRAM=1.051 GB) and KL=0.42540 (canary=0.50, VRAM=0.946 GB), showing high quantization degradation before newer outlier_smooth runs.
- 3e02471 vs e7b1a5e (01b/01c trace SHAs on Llama-3.2-3B-Instruct): Switching from backward_atp (3e02471) to wanda_forward (e7b1a5e) improved localization_causal_alignment from -0.1049 to +0.3846 and reduced recommended_keep_8bit_count from 118 to 49.

## Cross-Experiment Findings
### [INTERPRETABILITY] Severe Localization-to-Causal Misalignment Driven by backward_atp and Math Models
- **Insight:** Mean localization_causal_alignment across 18 models is only 0.1588. Direct comparison on unsloth/Llama-3.2-3B-Instruct shows backward_atp achieves -0.1049 alignment and recommends 118 keep_8bit layers, whereas wanda_forward on the same model achieves 0.3846 alignment with 49 recommended layers. Similarly, backward_atp on Qwen2.5-1.5B-Instruct yields 0.0559 alignment, and Math specialists (Qwen2.5-Math-1.5B-Instruct at -0.5315) plus early TinyLlama checkpoints (-0.3077) are strongly anti-correlated.
- **Recommended Action:** Disable backward_atp as default localizer, standardize on wanda_forward combined with causal-patching feedback (HYP-SKILL-2026-001), and recalibrate Super Weight threshold sharpness for Qwen2.5-0.5B (162), Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) where causal_critical_count=0.
- **Expected Impact:** Raise mean_localization_causal_alignment above 0.40 and cut wasted keep_8bit budget by selecting causally essential layers rather than noisy saliency ranks.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [QUANTIZATION] AWQ_W4A16 + knapsack_skill_alpha Hits Unreachable 0.08 KL Floor Before bpw/Iteration Limits
- **Insight:** All 13 Era 2 ledger experiments yielded 0 promotions. Even with outlier_smooth and monotonic expansion of keep_8bit_layers up to 90-150 layers, KL plateaus well above the 0.08 gate: Llama-3.2-1B-Instruct stops at KL=0.12175 (92 layers, canary=0.625), Llama-3.2-3B-Instruct stalls at KL=0.17212 (90 layers) or hits est_bpw=6.03 >= 5.00 guardrail at 75 layers (KL=0.21223), and Qwen2.5-1.5B-Instruct regresses from KL=0.28452 (146 layers) to 0.30139 (150 layers).
- **Recommended Action:** Implement and prioritize error-aware knapsack selectors (HYP-QUANT-2026-009 fisher_diag_knapsack, HYP-QUANT-2026-011 recon_err_knapsack) and weight transforms (HYP-WEIGHT-2026-001 mse_weight_clip, grasp_transform) instead of blindly expanding keep_8bit_layers under knapsack_skill_alpha.
- **Expected Impact:** Break the 0.12-0.30 KL floor under the 5.00 bpw budget and convert MAX_ITERATIONS=5 aborts into promoted quantizations.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] Layer Merging Stalled in Era 2 Despite High ties Abort Rate (62.9%) and Registered Subspace Plugins
- **Insight:** No merge runs appear in the 13 Era 2 ledger rows, and only ties has been tested across llama and qwen2 families despite a 62.9% abort rate across 35 historical runs. Meanwhile, subspace_projected_ties is already registered in merge_operator with 0 runs, dare_ties has only 2 runs (0% abort), and sp_lora_merge remains an unimplemented HIGH-priority plugin gap for orthogonal subspace projection.
- **Recommended Action:** Schedule Era 2 merge experiments evaluating subspace_projected_ties and dare_ties alongside ties on llama and qwen2, and implement the sp_lora_merge plugin to mitigate subspace interference and preserve ESD alpha.
- **Expected Impact:** Reduce merge abort rate from 62.9% toward <20% and unlock multi-skill model merging across newly profiled families.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

### [REGRESSION] Unaligned Base Checkpoints Fail Canary/JSON Gates Despite Passing KL <= 0.08
- **Insight:** Quantizing early pretraining base checkpoints yields low KL divergence (0.03217 on TinyLlama-1.1B-step-50K-105b, 0.06266 on TinyLlama-1.1B-intermediate-1195k) yet fails immediately with canary_pass_rate=0.0 to 0.0556 and json_schema_compliance=0.0 to 0.0625 because the FP16 baseline lacks instruction/JSON capability.
- **Recommended Action:** Gate surgical quantization on minimum FP16 canary and JSON compliance baselines, or route pure base checkpoints through KL/perplexity-only evaluation profiles.
- **Expected Impact:** Eliminate guaranteed abort loops on base checkpoints and save ~200-250s GPU time per wasted experiment.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-interm_p1quant_iter2, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

### [EFFICIENCY] Telemetry Bug on cloudflare_r2 Runs (estimated_vram_gb=0.0) and High 3B Peak VRAM (6.10 GB vs 2.02 GB HF Q4_K_M Floor) and Deprecated super_weight_only
- **Insight:** All 05_surgical_quant steps using storage=cloudflare_r2 report estimated_vram_gb=0.0 while 05b_fast_eval measures peak_vram_gb=6.1012 GB for Llama-3.2-3B-Instruct and 2.9365 GB for Qwen2.5-1.5B-Instruct (far above ~2.0 GB Q4_K_M / local_fs 0.91-1.61 GB footprints). Additionally, super_weight_only remains active in ledger runs (sha=3f6846c) despite being FALSIFIED with best historical KL=4.86116.
- **Recommended Action:** Fix the VRAM estimator when storage=cloudflare_r2, audit 05b_fast_eval memory cleanup/FP16 cache retention inflating 3B peak VRAM to 6.1 GB, and remove super_weight_only from automated selector rotation.
- **Expected Impact:** Restore accurate bpw/VRAM guardrail tracking, cut fast-eval peak VRAM by ~50% on 1.5B-3B models, and remove wasted falsified selector runs.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix 01b_skill_localization Super Weight detector sharpness/quantile threshold so small models (Qwen2.5-0.5B=162, Qwen3-0.6B=193, TinyLlama-1.1B-Chat-v1.0=148) do not flood keep_8bit protection, and rerun 01c_causal_patching on those 3 missing models.
- Replace or fix backward_atp in skill_localizer so wanda_forward (mean higher causal alignment) or a causal-patching-calibrated localizer is default, and implement causal_circuit_knapsack (HYP-SKILL-2026-001).
- Implement pending HIGH-priority plugins: sp_lora_merge (merge_operator) for subspace-projected merging and grasp_transform (weight_transform) for nullspace-aware quantization editing, plus fisher_diag_knapsack (HYP-QUANT-2026-009), recon_err_knapsack (HYP-QUANT-2026-011), and mse_weight_clip (HYP-WEIGHT-2026-001).
- Fix estimated_vram_gb=0.0 reporting in 05_surgical_quant when storage=cloudflare_r2 by computing exact serialized tensor byte sizes prior to R2 upload, and unload FP16 reference weights before quantized inference in 05b_fast_eval to fix 6.10 GB peak VRAM on 3B models.
- Enforce early-stop in 05_surgical_quant / 06_supervisor_decision when KL regresses across consecutive iterations (e.g., Llama-3.2-3B iter5 0.17004->0.17212 and Qwen2.5-1.5B iter4->5 0.28452->0.30139) or when keep_8bit projection hits est_bpw >= max_avg_bpw.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only in layer_selector policy and gate backward_atp behind alignment >= 0.30 validation before allowing it in production profiling.
- Exempt pure base pretraining checkpoints from instruct/JSON canary abort gates (evaluate via KL and perplexity retention only) or skip surgical quant on checkpoints with FP16 canary_pass_rate < 0.20.
- Adjust Era 2 surgical quantization policy so that if AWQ_W4A16 + outlier_smooth fails to reach KL <= 0.08 by iter2, the supervisor switches transforms/selectors (e.g. mse_weight_clip, recon_err_knapsack, or GGUF_Q4_K_M/NVFP4) rather than repeating keep_8bit increments to iter5.
- Mandate Era 2 merge queue execution of subspace_projected_ties and dare_ties across llama and qwen2 before scheduling additional ties-only merges.

### Priority Model Families to Discover Next
`gemma2`, `smollm`, `phi3`, `qwen2`, `llama`
