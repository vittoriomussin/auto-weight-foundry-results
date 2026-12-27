# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T19:25:51.323955+00:00`
- **Factory Git SHA:** `65f2a56`
- **Experiments Reviewed:** `8`
- **Intermediate Trace Steps Inspected:** `627`

## Executive Summary
Across 8 logged Era-2 experiments and 627 trace steps (plus 21 profiled models and 178 historical traced runs), all three research pillars face structural bottlenecks. In Area 1 (Interpretability), mean localization-causal alignment is critically low at 0.1588: switching to backward_atp degraded Spearman correlation on Llama-3.2-3B-Instruct from 0.3846 (wanda_forward) to -0.1049 and produced 0.0559 on Qwen2.5-1.5B-Instruct, while three models exhibited Super Weight saturation (148 to 193 Super Weights with 0 causal circuits). In Area 2 (Layer Merging), Era-2 merge execution has stalled with zero logged runs while historical TIES exhibits a 62.9% abort rate and subspace_projected_ties/sp_lora_merge remain unused or unimplemented. In Area 3 (Surgical Quantization), knapsack_skill_alpha + outlier_smooth achieved 0 promotions and 4 aborts (mean KL 0.4358), hitting a hard KL floor (0.1218 to 0.3014) despite expanding keep_8bit_count up to 150 layers and breaching the 5.00 bpw ceiling. All 10 pending_backlog_models pass backlog hygiene (recent general base, instruct, or coding models under 7B) and require no skips.

## Factory Version Comparisons (`factory_git_sha`)
- cb4149f vs 15d5ec7: identical metrics (mean_kl=0.49357, mean_canary=0.875, mean_vram_gb=6.037) split across quant/eval SHA (aborted=0) and supervisor SHA (aborted=1), confirming ledger double-counting.
- 9092baf vs df5cdb6: identical Llama-3.2-3B-Instruct iter1 metrics (mean_kl=0.21223, mean_canary=0.75, mean_vram_gb=6.178), where df5cdb6 enforced the est_bpw=6.03 >= 5.00 abort guardrail.
- ccf8365 vs 37c105e: identical Qwen2 metrics (mean_kl=0.4254, mean_canary=0.5, mean_vram_gb=0.946) split across aborted=0 and aborted=1 ledger rows.
- 83cf452 vs 7254b70: identical Qwen2 metrics (mean_kl=0.61199, mean_canary=0.375, mean_vram_gb=1.051) split across aborted=0 and aborted=1 ledger rows.
- e7b1a5e vs 3e02471 (trace SHAs on Llama-3.2-3B-Instruct): e7b1a5e fixed recommended_keep_8bit_count to 49 (25% 01a cap vs 118) and restored wanda_forward alignment from -0.1049 to +0.3846.

## Cross-Experiment Findings
### [INTERPRETABILITY] Severe Localization-Causal Misalignment and backward_atp Regression
- **Insight:** Mean localization-causal alignment across 18 patched models is only 0.1588, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-50K (-0.3077). Directly comparing 01b methods on unsloth/Llama-3.2-3B-Instruct shows backward_atp yields -0.1049 alignment versus +0.3846 for wanda_forward, and unsloth/Qwen2.5-1.5B-Instruct under backward_atp scored just 0.0559.
- **Recommended Action:** Set wanda_forward as the default 01b localizer, deprecate raw backward_atp until gradient-norm scaling and KL-weighted attribution are fixed, and log skill_localizer usage into the ledger matrix.
- **Expected Impact:** Restores positive 01b-01c alignment (>0.35) so downstream layer protection targets true causal circuits rather than noisy gradient sinks.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [INTERPRETABILITY] Super Weight Sharpness Collapse on Small Base and Chat Checkpoints
- **Insight:** Three models (Qwen/Qwen2.5-0.5B with 162, Qwen/Qwen3-0.6B with 193, and TinyLlama-1.1B-Chat-v1.0 with 148) triggered excessive Super Weight detections compared to the normal 9 to 20 range and registered 0 causal critical circuits (null alignment). This indicates flat activation outliers or broken percentile thresholding rather than true sharp Super Weights.
- **Recommended Action:** Enforce a kurtosis/excess-maxima sharpness gate (ratio of top-1 to median activation magnitude) in 01b Super Weight detection and rerun 01c causal patching on those three models.
- **Expected Impact:** Eliminates false-positive Super Weight bloat that misallocates 8-bit protection budget in 05_surgical_quant.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [MERGE] Era-2 Merge Pipeline Stalled While TIES Suffers 62.9% Historical Abort Rate
- **Insight:** No merge steps appear in the 8 Era-2 ledger experiments, leaving Area 2 untested under current ESD caps. Historically, ties had a 62.9% abort rate across 35 runs due to cross-task sign/subspace interference and ESD vulnerability (31.8% to 35.2% layers with alpha < 2 and 38 to 69 spectral traps), while subspace_projected_ties has 0 runs and sp_lora_merge is unimplemented.
- **Recommended Action:** Implement the HIGH-priority sp_lora_merge plugin, run comparative benchmarks between ties, dare_ties, and subspace_projected_ties with post-merge ESD delta tracking, and enforce orthogonality gating before merge promotion.
- **Expected Impact:** Reduces merge abort rate below 25% while preserving heavy-tailed ESD spectra and multi-skill orthogonality.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [QUANTIZATION] knapsack_skill_alpha Hits Hard KL Floor Above 0.08 Despite Excessive 8-Bit Expansion
- **Insight:** All 8 Era-2 quantization runs used knapsack_skill_alpha and produced 0 promotions and 4 aborts (mean KL 0.4358). Expanding keep_8bit_count to 92/112 on Llama-3.2-1B-Instruct stalled at KL 0.12175, 90/196 on Llama-3.2-3B-Instruct stalled at KL 0.17212 (6.10 GB VRAM, triggering est_bpw=6.03 >= 5.00 abort), and 150/196 on Qwen2.5-1.5B-Instruct regressed from KL 0.28452 to 0.30139. Localized circuits are not weighted in layer selection (HYP-SKILL-2026-001 untested), and weight transforms like grasp_transform and mse_weight_clip remain unused.
- **Recommended Action:** Implement fisher_diag_knapsack, recon_err_knapsack, causal_circuit_knapsack (HYP-SKILL-2026-001), mse_weight_clip, and grasp_transform; evaluate them as primary selectors/transforms before expanding keep_8bit_count beyond 35%.
- **Expected Impact:** Breaks the 0.12 to 0.30 KL floor on Llama-3.2 and Qwen2.5-Instruct within <=5.00 average bpw and <3 GB VRAM.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Split-SHA Ledger Double-Counting and Zeroed R2 VRAM Telemetry
- **Insight:** cross_experiment_analytics.by_factory_git_sha contains four paired SHA entries with identical mean_kl, mean_canary, and mean_vram_gb where one SHA records aborted=0 and the paired SHA records aborted=1 (cb4149f/15d5ec7, 9092baf/df5cdb6, ccf8365/37c105e, 83cf452/7254b70). Additionally, all cloudflare_r2 runs in 05_surgical_quant log estimated_vram_gb=0.0.
- **Recommended Action:** Deduplicate ledger upsert keys by experiment_id rather than (experiment_id, step_git_sha), and compute estimated_vram_gb from tensor metadata prior to R2 upload.
- **Expected Impact:** Restores accurate per-SHA abort rates, promotion metrics, and VRAM estimation across distributed workers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [EFFICIENCY] Unbounded Retry Loops on Non-Convergent Models and Under-Trained Checkpoints
- **Insight:** The supervisor repeatedly runs 5 full quant+eval iterations even when KL trajectory cannot reach <=0.08 before hitting the 5.00 bpw cap, or when early TinyLlama checkpoints already score 0.0 to 0.1176 canary / 0.0 to 0.1429 JSON compliance despite passing KL (0.03217 to 0.06266).
- **Recommended Action:** Add an early-abort rule when linear KL extrapolation to max_avg_bpw=5.00 exceeds 0.10, and enforce a minimum FP16 baseline canary (>=0.25) gate before queuing surgical quantization.
- **Expected Impact:** Cuts wasted GPU quant iterations by ~40% and focuses compute on viable instruct and mature base models.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2, unsloth__llama-3.2-3b-instruct_p1quant_iter5`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Default 01b_skill_localization to wanda_forward and fix backward_atp by normalizing per-layer gradient magnitudes and weighting attribution by task-token KL sensitivity.
- Add a sharpness/kurtosis filter to Super Weight detection in 01b so models like Qwen2.5-0.5B and Qwen3-0.6B do not emit >140 spurious Super Weights.
- Implement layer_selector plugins for HYP-SKILL-2026-001 (causal_circuit_knapsack), HYP-QUANT-2026-009 (fisher_diag_knapsack), and HYP-QUANT-2026-011 (recon_err_knapsack).
- Implement weight_transform plugins for grasp_transform (arXiv:2612.30560) and mse_weight_clip (HYP-WEIGHT-2026-001), plus merge_operator plugin sp_lora_merge.
- Fix ledger logging to key rows by canonical experiment_id instead of step git SHA, record 01b skill_localizer telemetry into the technique matrix, and calculate estimated_vram_gb before cloudflare_r2 artifact upload.

### Policies & Declarative Config (`config/foundry.yaml`)
- Require minimum 01b-01c localization_causal_alignment >= 0.25 before trusting skill_map weights in knapsack selection, falling back to reconstruction-error or Fisher-diagonal selectors when alignment is low.
- Enforce an FP16 baseline gate (canary_pass_rate >= 0.25) prior to surgical quantization so under-trained intermediate checkpoints do not trigger fruitless quant retries.
- Add a supervisor early-stop policy: abort before max_iterations=5 if projected KL at max_avg_bpw=5.00 remains >0.10, and rotate transform/selector strategy after 1 failed expansion.
- Schedule at least one merge experiment cycle per family (testing subspace_projected_ties and dare_ties against ties) whenever >=2 models in a family have completed 01a-01c profiling.
- Deprecate super_weight_only in layer_selector registry as recommended by literature strategy (KL 4.86116).

### Priority Model Families to Discover Next
`qwen2`, `llama`, `gemma2`, `smollm`, `phi3`
