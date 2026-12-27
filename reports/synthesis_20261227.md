# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T19:57:51.360411+00:00`
- **Factory Git SHA:** `084ef20`
- **Experiments Reviewed:** `19`
- **Intermediate Trace Steps Inspected:** `648`

## Executive Summary
Across 19 logged ledger experiments and 648 trace steps (185 traced runs across 21 profiled models), the foundry has achieved zero promoted candidates (8 aborted, 11 non-promoted) and remains bottlenecked across all three research pillars. In Interpretability (Area 1), mean localization-to-causal alignment is critically low at 0.1588 across 18 patched models, with severe negative alignment on math and early checkpoints (-0.5315 on Qwen2.5-Math-1.5B-Instruct, -0.3077 on TinyLlama-50K) and missing causal patching on 3 models with inflated Super Weight counts (148 to 193); however, switching from backward_atp to wanda_forward on Llama-3.2-3B-Instruct improved alignment from -0.1049 to +0.3846. In Layer Merging (Area 2), only TIES has been evaluated in the current ledger, while historical usage shows a 62.9% abort rate for TIES and 0 runs for subspace_projected_ties, leaving high ESD spectral trap fractions (31.8% to 35.2% alpha < 2) unmitigated. In Surgical Quantization (Area 3), AWQ_W4A16 with knapsack_skill_alpha and outlier_smooth hits an empirical KL floor between 0.12175 and 0.30139 on 1B to 3B instruct models, repeatedly failing the <= 0.08 KL gate and triggering max-BPW guardrail aborts (6.03 bpw vs 5.00 limit) despite expanding keep_8bit_layers up to 150. Backlog hygiene for the 10 pending models is clean (all recent <7B general base, instruct, or coding models across Qwen3, Llama-3.2, Qwen2.5-Coder, Gemma-3, SmolLM3, and Phi-4-mini), though legacy/specialist known_model_ids must remain excluded from future queueing.

## Factory Version Comparisons (`factory_git_sha`)
- Early SHAs (cb4149f, 15d5ec7, 83cf452, 7254b70, ccf8365, 37c105e) suffered severe KL divergence (0.4254 to 0.61199) and low canary pass rates (0.375 to 0.50 on 0.95 to 1.05 GB runs, 0.875 on 6.04 GB runs).
- Mid-cycle Llama-3.2-3B SHAs (9092baf, df5cdb6) improved KL to 0.21223 with 0.75 canary retention, but df5cdb6 introduced the max_avg_bpw=5.00 guardrail override after est_bpw reached 6.03 at keep_8bit=75.
- Small-model Qwen SHAs progressed from 0.22593 KL (b75b959, 4cce11b) and 0.22104 KL (3f6846c, 6c05536, 9368691) down to 0.18749 (d742983, a3b9e03), 0.17194 (d730d11, 9773108), and 0.15987 (1caae5f, 34991cc) at ~0.474 to 0.486 GB VRAM, but remained above the 0.08 KL gate with flat 0.625 canary.
- Interpretability SHA 3e02471 (backward_atp, uncapped 01a count=118) regressed localization_causal_alignment to -0.1049 on Llama-3.2-3B-Instruct, whereas SHA e7b1a5e (wanda_forward, Era 2 capped 01a count=49) improved alignment to +0.3846.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Mean Localization-Causal Alignment (0.1588) and Backward-ATP Regression
- **Insight:** Across 18 models with causal patching, mean Spearman alignment between 01b saliency and 01c causal recovery is 0.1588. While Qwen2.5-Coder-3B-Instruct reaches 0.718 and Llama-3.2-1B-Instruct reaches 0.4965, backward_atp produced -0.1049 on Llama-3.2-3B-Instruct and 0.0559 on Qwen2.5-1.5B-Instruct, whereas wanda_forward recovered +0.3846 on Llama-3.2-3B-Instruct. Additionally, Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 exhibit 148 to 193 Super Weights with 0 causal critical circuits and null alignment, indicating broken Super Weight outlier thresholding and skipped 01c patching.
- **Recommended Action:** Standardize 01b on wanda_forward (or implement causal-circuit-weighted saliency calibrated against 01c), enforce a strict Super Weight sharpness percentile filter (max 1 to 2% of layers), and require 01c causal patching completion before phase-1 quantization.
- **Expected Impact:** Raises mean localization_causal_alignment above 0.45 and prevents misallocating 8-bit protection budget to non-causal layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [QUANTIZATION] AWQ_W4A16 Hits 0.12 to 0.30 KL Floor Even at 90 to 150 Protected Layers
- **Insight:** Despite monotonically increasing keep_8bit_count to 92 (Llama-3.2-1B), 90 (Llama-3.2-3B), and 150 (Qwen2.5-1.5B) with outlier_smooth enabled, AWQ_W4A16 plateaus at KL=0.12175, 0.17212, and 0.30139 respectively, exhausting MAX_ITERATIONS=5 or hitting the 5.00 bpw guardrail override (est_bpw=6.03 at keep_8bit=75). Meanwhile, knapsack_skill_alpha shows higher mean KL (0.3287) than super_weight_only (0.20762 on smaller 0.5B/0.6B models) in the current 19-row ledger because skill-alpha protection fails to capture quantization reconstruction error.
- **Recommended Action:** Implement and benchmark recon_err_knapsack, fisher_diag_knapsack, mse_weight_clip, spectral_trap_dampening, act_col_reorder, grasp_transform, and GGUF_Q4_K_M baselines rather than retrying AWQ_W4A16 layer expansion beyond the bit-budget.
- **Expected Impact:** Breaks the AWQ_W4A16 KL floor below 0.08 while maintaining est_bpw <= 5.00 and eliminating wasted 5-iteration retry loops.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1`

### [MERGE] Over-Reliance on TIES Without Subspace Projection Leaves 62.9% Merge Abort Risk
- **Insight:** Current family records show only ties tested under merge_methods_tested, while historical strategy tracking shows ties has a 62.9% abort rate across 35 runs and subspace_projected_ties remains UNUSED (0 runs). SVD audits show 31.8% to 35.2% spectral traps (alpha < 2) across Llama-3.2 and Qwen2.5 models, causing severe subspace interference when raw weight-space TIES is applied.
- **Recommended Action:** Activate subspace_projected_ties on existing profiled families and implement the HIGH-priority sp_lora_merge plugin to preserve ESD alpha distributions and orthogonal skill subspaces during merging.
- **Expected Impact:** Reduces merge abort rate from 62.9% toward <20% and preserves post-merge ESD traps below baseline levels.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [EFFICIENCY] Cloudflare R2 Quantization Runs Report 0.0 GB Estimated VRAM and Undertrained Checkpoints Waste Budget
- **Insight:** Every 05_surgical_quant step using storage=cloudflare_r2 logs estimated_vram_gb=0.0 while 05b_fast_eval reports 2.93 GB (1.5B) to 6.18 GB (3B), masking pre-eval VRAM/size violations until after evaluation. Additionally, intermediate TinyLlama checkpoints achieve low KL (0.03217 to 0.06266) but 0.0 to 0.0556 canary pass rates due to near-zero FP16 baseline capability.
- **Recommended Action:** Fix VRAM/disk size estimation for cloudflare_r2 artifacts in 05_surgical_quant and gate out pre-training checkpoints with FP16 canary_pass_rate < 0.30 prior to quantization.
- **Expected Impact:** Restores accurate pre-eval bit-budget and VRAM enforcement on R2 runs and eliminates futile quant loops on incapable checkpoints.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [REGRESSION] Dual-SHA Ledger Accounting and Era 2 Bit-Budget Mismatches Across Llama-3.2-3B
- **Insight:** Multiple ledger pairs share identical KL, canary, and VRAM metrics across consecutive SHAs (e.g., cb4149f/15d5ec7 at KL=0.49357, 9092baf/df5cdb6 at KL=0.21223, 1caae5f/34991cc at KL=0.15987), where one SHA records aborted=0 and the paired SHA records aborted=1. Meanwhile, 01a_svd_audit under sha=3e02471 recommended 118 keep_8bit layers (exceeding 5.00 bpw) before sha=e7b1a5e applied the Era 2 25% cap (49 layers).
- **Recommended Action:** Deduplicate ledger row writes per experiment run so supervisor decisions update the active experiment record atomically rather than creating paired non-aborted/aborted SHA rows, and enforce the Era 2 25% 01a cap globally.
- **Expected Impact:** Produces accurate per-SHA abort rates and prevents inflated keep_8bit initialization in downstream quantization.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix estimated_vram_gb=0.0 bug in 05_surgical_quant when storage=cloudflare_r2 by computing tensor bit-width memory footprint directly from layer quantization metadata before upload.
- Deprecate backward_atp as default in 01b_skill_localization in favor of wanda_forward, tighten Super Weight detection threshold (top 1% activation-weight product peak ratio) to eliminate 148 to 193 false-positive Super Weights on Qwen2.5-0.5B/Qwen3-0.6B/TinyLlama-Chat, and add a causal_circuit_weighted knapsack selector.
- Implement HIGH-priority literature plugins: grasp_transform (weight_transform) and sp_lora_merge (merge_operator), plus recon_err_knapsack, fisher_diag_knapsack, mse_weight_clip, spectral_trap_dampening, and act_col_reorder to address open HYP-QUANT/HYP-WEIGHT hypotheses.
- Wire existing REGISTERED-but-UNUSED subspace_projected_ties into the merge orchestrator to test against ties across Llama-3.2 and Qwen2.5/Qwen3 families.
- Ensure atomic ledger updates per experiment_id so 06_supervisor_decision updates the existing experiment row instead of logging duplicate SHA rows with conflicting aborted flags.

### Policies & Declarative Config (`config/foundry.yaml`)
- Require 01c_causal_patching execution and localization_causal_alignment >= 0.25 quality audit logging before promoting any model's skill map to surgical quantization, triggering automatic wanda_forward fallback if backward_atp alignment falls below 0.20.
- Terminate AWQ_W4A16 retry loops early (after iteration 2) if KL remains > 0.12 and est_bpw >= 4.75, routing the model instead to GGUF_Q4_K_M, recon_err_knapsack, or weight_transform hypotheses (mse_weight_clip / grasp_transform).
- Deprecate super_weight_only layer selector in policy defaults and enforce the Era 2 25% cap on 01a recommended_keep_8bit_count globally.
- Add an FP16 baseline gate (fp16_canary_pass_rate >= 0.30) before scheduling quantization experiments to skip undertrained intermediate pre-training checkpoints.
- Maintain strict backlog admission filter blocking legacy TinyLlama, Phi-1.5/3, SmolLM1/2, single-language, and math-only models from re-entering the active queue.

### Priority Model Families to Discover Next
`qwen3 (Qwen/Qwen3-0.6B-Base, Qwen/Qwen3-1.7B, Qwen/Qwen3-1.7B-Base) and Qwen2.5-Coder (<7B) for high-alignment interpretability and coding benchmarks`, `llama (Llama-3.2-1B, Llama-3.2-3B-Instruct) for cross-family quantization and merge validation`, `gemma3 (unsloth/gemma-3-1b-it) to expand architectural diversity beyond llama and qwen2`, `smollm3 (HuggingFaceTB/SmolLM3-3B, SmolLM3-3B-Base) for modern 3B base-vs-instruct merge and quant evaluation`, `phi4 (microsoft/Phi-4-mini-instruct) for 3.8B high-density reasoning model evaluation under 7B`
