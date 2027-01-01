# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2027-01-01T12:46:14.252834+00:00`
- **Factory Git SHA:** `116d91f`
- **Experiments Reviewed:** `68`
- **Intermediate Trace Steps Inspected:** `763`

## Executive Summary
Across 68 ledger experiments (220 traced runs, 763 steps) at factory SHA 116d91f, only 1 run achieved promotion (sha=e0ab42e, qwen2, knapsack_skill_alpha + outlier_smooth, KL=0.07997, canary=0.625, VRAM=0.516GB), while 20 ledger runs aborted and qwen2 dominates execution volume (66 runs vs 2 for llama). Area 1 Interpretability is a primary bottleneck: mean localization_causal_alignment is 0.1442, three models produced 0 causal circuits with anomalous super_weights_count spikes (148-193 vs 9-20), math models exhibit strong negative alignment (-0.4336 to -0.5315), and backward_atp failed on Llama-3.2-3B-Instruct (-0.1049) where wanda_forward succeeded (0.3846). Area 2 Merging relies solely on ties (94.4% abort rate across 18 runs) while dare_ties and subspace_projected_ties remain unused. Area 3 Surgical Quantization faces a persistent KL floor above 0.08 on 1B-3B models despite expanding keep_8bit_count up to 90-150 layers, compounded by catastrophic hadamard_rotation failures (KL > 15.1, 0% canary). All 8 pending backlog models are recent base, instruct, or coding models under 7B and pass backlog hygiene.

## Factory Version Comparisons (`factory_git_sha`)
- e0ab42e vs e7f5fb1 vs 0c01d06/9f59a72: e0ab42e achieved the sole promoted baseline (KL=0.07997, canary=0.625, VRAM=0.516GB) while e7f5fb1 matched identical metrics without promotion and recent SHAs 0c01d06/9f59a72 regressed to KL=0.15568 and canary=0.5.
- e0ab42e (outlier_smooth, KL=0.07997) vs 04c5874/28a14e0/cbdc9fa/f97582f (hadamard_rotation, KL=15.14237-15.19761, canary=0.0): demonstrates severe quantization collapse under uncalibrated Hadamard rotation.
- 3e02471 (backward_atp, alignment=-0.1049, rec_keep_8bit=118) vs e7b1a5e (wanda_forward, alignment=+0.3846, rec_keep_8bit=49) on Llama-3.2-3B-Instruct: wanda_forward outperformed backward_atp by +0.4895 Spearman alignment while cutting recommended 8-bit protection count by 58%.
- 9092baf/df5cdb6 (VRAM=6.178GB, KL=0.21223, canary=0.75) vs 2e3cf58/30932d0/ef649de (VRAM=3.267GB, KL=0.18908-0.20957, canary=0.875): newer runs improved canary retention (+0.125) and cut peak VRAM by 47%.
- d4ba1b2/1fddc5d/2629308/63f063b (alpha_only, KL=0.08306, canary=0.625, VRAM=0.528GB) vs super_weight_only SHAs such as 0d37517/4f315c3 (KL=0.14665) and 3331a90/66ed5f3 (KL=0.19585): ESD alpha-driven selection consistently beat super-weight-only selection on KL.

## Cross-Experiment Findings
### [INTERPRETABILITY] Weak Localization-Causal Alignment and Super-Weight Detection Spikes Undermine Protected Layer Selection
- **Insight:** Mean localization_causal_alignment across 18 patched models is only 0.1442, with severe negative correlations on Qwen2.5-Math-1.5B (-0.4336), Qwen2.5-Math-1.5B-Instruct (-0.5315), and TinyLlama-1.1B-step-50K (-0.3077). On unsloth/Llama-3.2-3B-Instruct, backward_atp produced -0.1049 alignment and recommended 118 8-bit layers, whereas wanda_forward achieved +0.3846 alignment and recommended 49 layers. Additionally, Qwen2.5-0.5B (162), Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) triggered super-weight count explosions alongside 0 causal_critical_count, and technique_usage_matrix erroneously reports 0 runs for both wanda_forward and backward_atp.
- **Recommended Action:** Default to wanda_forward or hybrid causal-circuit weighting (HYP-SKILL-2026-001) instead of backward_atp, fix the super-weight threshold calibration that flags 148-193 weights on small models, investigate gradient sign/scaling in backward_atp for math/reasoning prompts, and wire 01b_skill_localization telemetry into technique_usage_matrix.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.40, eliminate spurious super-weight bloat, and enable knapsack selectors to protect true causal bottlenecks with fewer 8-bit layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [MERGE] Unconstrained TIES Merging Exhibits 94.4% Abort Rate While Orthogonal Alternatives Remain Unused
- **Insight:** In technique_usage_matrix, ties is the only merge operator exercised (18 runs) and suffers a 94.4% abort rate despite yielding the single promoted baseline (KL=0.07997). Registered subspace-preserving operators dare_ties and subspace_projected_ties have 0 runs, leaving subspace interference and ESD alpha degradation unmitigated during multi-model merges.
- **Recommended Action:** Run controlled A/B merge experiments comparing ties against dare_ties and subspace_projected_ties with strict post-merge ESD alpha-preservation and orthogonality checks before surgical quantization.
- **Expected Impact:** Reduce merge abort rate from 94.4% to below 40% by pruning sign-conflicting noise and isolating orthogonal task subspaces.
- **Evidence IDs:** `sha:e0ab42e, sha:116d91f`

### [QUANTIZATION] Iterative 8-Bit Expansion Hits KL Floor > 0.08 and Bit-Budget Guardrails on 1B-3B Models
- **Insight:** Across Llama-3.2-1B-Instruct (iter 5, keep_8bit=92, KL=0.12175), Llama-3.2-3B-Instruct (iter 5, keep_8bit=90, KL=0.17212; parallel iter 1 aborted at keep_8bit=75 with est_bpw=6.03 >= max_avg_bpw=5.00), and Qwen2.5-1.5B-Instruct (iter 5, keep_8bit=150, KL=0.30139), knapsack_skill_alpha + AWQ_W4A16 + outlier_smooth fails to break the KL <= 0.08 gate despite monotonic layer expansion. Meanwhile, alpha_only achieved lower mean KL (0.08306) than super_weight_only (0.21002) and knapsack_skill_alpha (1.8798 overall; 0.5724 canary), and only AWQ_W4A16 has been tested on llama.
- **Recommended Action:** Implement and prioritize open quantization-error selectors (recon_err_knapsack HYP-QUANT-2026-011, fisher_diag_knapsack HYP-QUANT-2026-009) and weight transforms (mse_weight_clip HYP-WEIGHT-2026-001, spectral_trap_dampening HYP-WEIGHT-2026-002, kurtosis_gated_outlier_smooth HYP-WEIGHT-2026-007), and expand llama evaluation to GGUF_Q4_K_M and NVFP4.
- **Expected Impact:** Break the 0.12-0.30 KL plateau on 1B-3B instruct models within the 5.00 bpw budget without wasting 5-iteration retry loops.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Hadamard Rotation Causes Catastrophic KL Divergence (>15.1) and 0% Canary Retention
- **Insight:** Every run using hadamard_rotation (100% abort/failure rate) suffered catastrophic collapse with mean_kl of 15.14237 to 15.19761 and mean_canary of 0.0, compared to KL 0.07997-0.22593 for outlier_smooth and identity transforms. This single transform heavily skews knapsack_skill_alpha and qwen2 aggregate KL averages.
- **Recommended Action:** Immediately deprecate and disable hadamard_rotation in the weight_transform registry and block its selection in supervisor retry policies until root-caused.
- **Expected Impact:** Eliminate catastrophic KL > 15 failures and prevent wasted compute on non-viable quantized artifacts.
- **Evidence IDs:** `sha:04c5874, sha:28a14e0, sha:cbdc9fa, sha:f97582f`

### [EFFICIENCY] Cloudflare R2 Storage Zeroes Out Estimated VRAM Telemetry and Qwen2 Skew Leaves Llama Underexplored
- **Insight:** In 05_surgical_quant steps using storage=cloudflare_r2, estimated_vram_gb is consistently logged as 0.0 instead of actual footprint (whereas 05b_fast_eval reports 2.93GB-6.18GB). Additionally, ledger experiments are heavily skewed (66 qwen2 vs 2 llama), and early-stage checkpoints like TinyLlama-1.1B-step-50K-105b pass KL (0.03217) while scoring 0.0 canary_pass_rate, wasting multi-iteration retries.
- **Recommended Action:** Compute estimated_vram_gb directly from tensor bitwidths before R2 upload, rebalance scheduler quotas toward llama and incoming smollm/phi3/gemma2 families, and add an early-abort gate when fp16 baseline canary_pass_rate is below 0.25.
- **Expected Impact:** Restore accurate VRAM tracking for remote artifacts, eliminate dead-end retries on undertrained checkpoints, and broaden cross-architecture empirical coverage.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Deprecate and remove hadamard_rotation from the active weight_transform candidate pool until calibration scaling is verified.
- Fix super-weight detection thresholding in 01b_skill_localization to prevent outlier spikes (148-193 super weights and 0 causal critical circuits) on Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0.
- Fix telemetry aggregation so 01b_skill_localization runs (wanda_forward, backward_atp) increment technique_usage_matrix counters accurately instead of showing run_count=0.
- Fix estimated_vram_gb calculation in 05_surgical_quant when storage=cloudflare_r2 by computing bit-packed weight memory prior to remote upload.
- Implement and register HYP-QUANT-2026-011 (recon_err_knapsack), HYP-QUANT-2026-009 (fisher_diag_knapsack), HYP-SKILL-2026-001 (causal-circuit-weighted knapsack), HYP-WEIGHT-2026-001 (mse_weight_clip), and HYP-WEIGHT-2026-007 (kurtosis_gated_outlier_smooth).
- Debug backward_atp gradient/logit-diff target formulation on math and instruct models where localization_causal_alignment turned negative (-0.1049 to -0.5315).

### Policies & Declarative Config (`config/foundry.yaml`)
- Switch default skill_localizer from backward_atp to wanda_forward and gate knapsack_skill_alpha on localization_causal_alignment >= 0.25 (falling back to alpha_only or recon_err_knapsack when alignment is low).
- Mandate A/B scheduling of dare_ties and subspace_projected_ties on all upcoming merge tasks and halt uncalibrated ties sweeps until abort rate drops below 50%.
- Add an early-abort supervisor rule when KL improvement across two consecutive protected-layer expansions is < 0.02 and est_bpw approaches max_avg_bpw (5.00), switching weight_transform or quant_method instead of exhausting MAX_ITERATIONS=5.
- Skip surgical quantization loops when the FP16 baseline canary_pass_rate is below 0.25 (e.g., undertrained pretraining checkpoints).
- Enforce cross-family scheduling quotas so llama, smollm, phi3, and gemma2 receive priority over additional qwen2 sweeps, and test GGUF_Q4_K_M and NVFP4 on llama.

### Priority Model Families to Discover Next
`llama`, `smollm`, `phi3`, `gemma2`, `qwen2`
