# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T18:51:47.845310+00:00`
- **Factory Git SHA:** `becbecc`
- **Experiments Reviewed:** `4`
- **Intermediate Trace Steps Inspected:** `620`

## Executive Summary
Across 4 Era 2 ledger experiments (620 trace steps across 176 traced experiments and 21 profiled models), promotion rate is 0% with 50% aborted due to AWQ W4A16 failing the strict KL <= 0.08 gate on Llama-3.2-3B-Instruct (best KL 0.17004) and Qwen2.5-1.5B-Instruct (best KL 0.28452) even with outlier_smooth and 90-150 protected 8-bit layers. Area 1 interpretability exhibits weak mean localization-causal alignment (0.1588 across 18 models), driven by negative correlations on Math specialists (-0.5315) and backward_atp underperforming wanda_forward (-0.1049 vs 0.3846 on Llama-3.2-3B-Instruct). Area 2 merging has zero Era 2 runs despite a 62.9% historical TIES abort rate and unimplemented/unused subspace-projection operators (sp_lora_merge, subspace_projected_ties). Backlog hygiene is clean: all 10 pending models are recent general base, instruct, or coding models under 7B.

## Factory Version Comparisons (`factory_git_sha`)
- cb4149f vs 15d5ec7 (Qwen2.5-1.5B-Instruct): identical mean_kl=0.49357, mean_canary=0.875, and mean_vram_gb=6.037, shifting from non-aborted in cb4149f to aborted in 15d5ec7 after guardrail/iteration enforcement.
- 9092baf vs df5cdb6 (Llama-3.2-3B-Instruct): identical mean_kl=0.21223, mean_canary=0.75, and mean_vram_gb=6.178 at keep_8bit=75, where df5cdb6 introduced the est_bpw=6.03 >= max_avg_bpw=5.00 guardrail abort.
- 3e02471 vs e7b1a5e (Llama-3.2-3B-Instruct profiling): 01a recommended_keep_8bit_count dropped from 118 to 49 under the Era 2 25% 01a cap, and switching 01b from backward_atp (3e02471) to wanda_forward (e7b1a5e) improved localization_causal_alignment from -0.1049 to 0.3846.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low localization-causal alignment (0.1588) and backward_atp regression vs wanda_forward
- **Insight:** Mean Spearman alignment between 01b saliency and 01c causal patching across 18 models is only 0.1588. Switching to backward_atp dropped Llama-3.2-3B-Instruct alignment to -0.1049 (sha=3e02471) compared to 0.3846 under wanda_forward (sha=e7b1a5e), and yielded 0.0559 on Qwen2.5-1.5B-Instruct. Math models (Qwen2.5-Math-1.5B at -0.4336, Instruct at -0.5315) show strong inverse correlation, while 3 legacy profiles (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) have anomalous super_weights_count (148-193 vs 9-20) and zero causal_critical_count.
- **Recommended Action:** Default 01b_skill_localization to wanda_forward or activation-norm-weighted gradient saliency, fix the Super Weight threshold on legacy Qwen/TinyLlama runs, and re-run 01c causal patching on the 3 models with null alignment.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.45 and eliminate misranked layers in downstream knapsack protection.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [QUANTIZATION] knapsack_skill_alpha + AWQ W4A16 hits a KL floor above 0.08 and triggers bpw guardrails
- **Insight:** All 4 Era 2 runs rely exclusively on knapsack_skill_alpha with AWQ_W4A16 and outlier_smooth. Even when canary retention (1.0) and JSON retention (1.0) pass, KL bottoms out at 0.17004 on Llama-3.2-3B-Instruct (iter 4, 87 protected layers) and 0.28452 on Qwen2.5-1.5B-Instruct (iter 4, 146 protected layers), and even rises slightly at higher protection (0.17212 at 90 layers; 0.30139 at 150 layers). Under sha=df5cdb6, keep_8bit=75 already breaches est_bpw=6.03 >= max_avg_bpw=5.00.
- **Recommended Action:** Implement and test direct quantization error and Fisher-based layer selectors (recon_err_knapsack, fisher_diag_knapsack, causal_circuit_weighted) plus weight transforms (grasp_transform, mse_weight_clip, spectral_trap_dampening) and NVFP4 instead of expanding W8A16 protection past 5.0 bpw.
- **Expected Impact:** Break the AWQ W4A16 KL divergence floor below 0.08 without violating the 5.00 bpw compression guardrail.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1`

### [MERGE] Zero Era 2 merge coverage despite 62.9% historical TIES abort rate and unused subspace operators
- **Insight:** No merge experiments appear in the current 4-row Era 2 ledger or intermediate trace digest. Historically, TIES suffered a 62.9% abort rate across 35 runs, super_weight_only was falsified (best_kl=4.86116), subspace_projected_ties remains registered with 0 runs, and sp_lora_merge is an unimplemented HIGH-priority literature gap.
- **Recommended Action:** Implement sp_lora_merge, deprecate super_weight_only, and schedule Era 2 comparative merge trials comparing ties, dare_ties, subspace_projected_ties, and sp_lora_merge with post-merge ESD alpha-trap checks.
- **Expected Impact:** Reduce merge abort rate below 25% and validate subspace orthogonality preservation across Qwen3, Llama-3.2, and SmolLM3 checkpoints.
- **Evidence IDs:** `ties_historical_35runs, dare_ties_historical_2runs`

### [EFFICIENCY] Zeroed VRAM estimates on R2 storage runs and missing localizer usage telemetry
- **Insight:** Across all cloudflare_r2 quantization steps (shas d307967, 9092baf, f3a2412, 18b03d5), 05_surgical_quant logs estimated_vram_gb=0.0 even though 05b_fast_eval measures 6.10-6.18 GB (Llama-3.2-3B) and 2.93-2.94 GB (Qwen2.5-1.5B). Additionally, technique_usage_matrix reports run_count=0 for wanda_forward despite active 01b traces, and 01a_svd_audit consumes 268-315s per model.
- **Recommended Action:** Compute analytical estimated_vram_gb directly from tensor bitwidths before R2 upload, log skill_localizer plugin names from 01b traces into technique_usage_matrix, and parallelize/GPU-batch SVD eigendecomposition in 01a_svd_audit.
- **Expected Impact:** Restore accurate pre-eval memory accounting, fix plugin usage analytics, and cut 01a profiling latency by 2-3x.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

### [REGRESSION] Non-monotonic KL degradation at high keep_8bit counts and 100% non-promotion across Era 2 SHAs
- **Insight:** Neither Llama-3.2 nor Qwen2.5-1.5B achieved promotion across shas cb4149f, 15d5ec7, 9092baf, and df5cdb6. Adding 8-bit layers beyond iter 4 degraded KL on both Llama-3.2-3B (0.17004 to 0.17212) and Qwen2.5-1.5B (0.28452 to 0.30139), indicating that knapsack_skill_alpha misprioritizes layers whose W4A16-to-W8A16 boundary introduces quantization mismatch.
- **Recommended Action:** Halt iterative keep_8bit expansion early when delta_kl < 0.005 or bpw exceeds 4.75 and pivot immediately to an alternative layer_selector or weight_transform plugin.
- **Expected Impact:** Eliminate wasted 5-iteration retry loops (saving ~15 min GPU time per failed model) and prevent bpw guardrail aborts.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix 05_surgical_quant to compute estimated_vram_gb from quantized parameter sizes when storage=cloudflare_r2 instead of emitting 0.0.
- Register and implement recon_err_knapsack, fisher_diag_knapsack, and causal_circuit_weighted layer_selector plugins to test HYP-QUANT-2026-011, HYP-QUANT-2026-009, and HYP-SKILL-2026-001.
- Implement HIGH-priority literature plugins grasp_transform (weight_transform) and sp_lora_merge (merge_operator) and deprecate super_weight_only in the plugin registry.
- Revert 01b_skill_localization default from backward_atp to wanda_forward (or gradient x activation hybrid) and record skill_localizer execution counts into technique_usage_matrix.
- Fix Super Weight outlier thresholding in 01b for small dense models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) so counts stay calibrated rather than spiking to 148-193.

### Policies & Declarative Config (`config/foundry.yaml`)
- Require bpw-aware early stopping in 06_supervisor_decision: if est_bpw >= 4.75 or KL worsens between iterations, switch layer_selector or weight_transform rather than expanding keep_8bit_layers up to max_iterations=5.
- Gate downstream surgical quantization on localization_causal_alignment >= 0.25 when using causal-circuit or skill-weighted selectors; fall back to recon_err_knapsack when alignment is negative or null.
- Mandate at least one Era 2 merge cycle (testing subspace_projected_ties and dare_ties against ties) per family once two checkpoints in that family complete 01a/01b/01c profiling.
- Re-evaluate whether kl_divergence_vs_fp16 <= 0.08 is physically achievable at <= 5.00 bpw for W4A16 on 1.5B-3B instruct models when canary retention is 1.0, or tier the KL gate by target bpw and model size.

### Priority Model Families to Discover Next
`gemma2`, `smollm`, `phi3`, `qwen2`
