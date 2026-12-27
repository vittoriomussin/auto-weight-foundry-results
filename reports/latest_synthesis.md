# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T20:52:21.106989+00:00`
- **Factory Git SHA:** `6afce81`
- **Experiments Reviewed:** `29`
- **Intermediate Trace Steps Inspected:** `667`

## Executive Summary
Across 29 logged experiments (191 traced runs, 667 trace steps) at factory SHA 6afce81, zero runs achieved promotion (0/29 promoted, 12 aborted). All three pillars show clear systemic bottlenecks. In Area 1 (Interpretability), mean localization-causal alignment across 18 patched models is critically low at 0.1588: backward_atp produced negative or near-zero alignment (-0.1049 on Llama-3.2-3B-Instruct, 0.0559 on Qwen2.5-1.5B-Instruct) whereas wanda_forward improved Llama-3.2-3B-Instruct alignment to 0.3846, and 3 small models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) suffered Super Weight explosion (148 to 193 flagged vs 9 to 20 normally) with zero causal circuits recovered. In Area 2 (Layer Merging), experimentation is stalled on raw weight-space TIES (62.9% abort rate across 35 historical runs) with subspace_projected_ties unused (0 runs) and sp_lora_merge unimplemented. In Area 3 (Surgical Quantization), AWQ_W4A16 hits a hard KL floor of 0.12 to 0.30 on instruct models even with outlier_smooth and 90 to 150 8-bit layers (violating the 5.00 max_avg_bpw guardrail on Llama-3.2-3B-Instruct), while base checkpoints like TinyLlama-1.1B-step-50K-105b pass KL (0.03217) but fail instruct/JSON canaries (0.0%). Backlog hygiene is clean: all 10 pending backlog models are recent (<7B) general base, instruct, or coding models, so none require skipping.

## Factory Version Comparisons (`factory_git_sha`)
- 3e02471 vs e7b1a5e (Llama-3.2-3B-Instruct profiling): Era 2 SHA e7b1a5e switched 01b from backward_atp to wanda_forward, raising localization_causal_alignment from -0.1049 to +0.3846, and enforced the 25% 01a cap reducing recommended_keep_8bit_count from 118 to 49.
- 1caae5f / 34991cc vs 90300f6 / 972b9fa (recent low-KL qwen2 runs): 1caae5f achieved the lowest recent mean_kl (0.15987, canary=0.625, VRAM=0.474GB), outperforming d730d11 (0.17194), d742983 (0.18749), and 972b9fa (0.19234), though all still exceeded the 0.08 KL gate.
- 04c5874 / 28a14e0 vs 3604df1 / dc3d3ea (qwen2 regressions): 04c5874 and 28a14e0 regressed catastrophically to mean_kl=15.14237 and canary=0.0 compared to 3604df1 (KL=0.67634, canary=0.50), highlighting an unguarded quantization collapse bug.
- 9092baf / df5cdb6 vs fdd32b3 trace series (Llama-3.2-3B-Instruct): 9092baf/df5cdb6 (keep_8bit=75, KL=0.21223, VRAM=6.178GB) triggered the new max_avg_bpw=5.00 guardrail (est_bpw=6.03), whereas the sha=d307967..11a39f5 5-iteration run expanded keep_8bit from 65 to 90 without hitting the BPW guardrail and plateaued at KL=0.17212.
- cb4149f / 15d5ec7 vs 9092baf / df5cdb6 (high-VRAM runs): Llama-3.2-3B-Instruct on 9092baf improved KL from 0.49357 (cb4149f) to 0.21223 at ~6.1GB peak VRAM, but canary dipped slightly from 0.875 to 0.75.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Mean Localization-Causal Alignment (0.1588) and backward_atp Degradation vs wanda_forward
- **Insight:** Mean Spearman alignment between 01b localization saliency and 01c causal recovery across 18 profiled models is only 0.1588, with severe anti-correlation on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-1.1B-step-50K-105b (-0.3077). Controlled comparison on Llama-3.2-3B-Instruct shows backward_atp yielded alignment=-0.1049 (sha=3e02471) while wanda_forward yielded +0.3846 (sha=e7b1a5e). Poor localization causes knapsack_skill_alpha to protect non-causal layers, forcing repeated quantization iterations up to 150 protected layers without resolving KL divergence.
- **Recommended Action:** Deprecate backward_atp as default 01b localizer in favor of wanda_forward, fix technique_usage_matrix telemetry where wanda_forward shows run_count=0 despite active trace runs, and implement HYP-SKILL-2026-001 (causal-circuit-weighted knapsack selection) to weight 01c recovery scores directly in layer protection.
- **Expected Impact:** Raise mean localization_causal_alignment above 0.40 and reduce wasted 8-bit layer allocations during surgical quantization.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [INTERPRETABILITY] Super Weight Threshold Collapse and Missing Causal Circuits on Small Base/Chat Models
- **Insight:** Three of 21 profiled models (Qwen2.5-0.5B, Qwen3-0.6B, TinyLlama-1.1B-Chat-v1.0) flagged 162, 193, and 148 Super Weights respectively (roughly 10x the normal 9 to 20 range) and recorded 0 causal critical circuits and null localization_causal_alignment in 01c. This indicates an uncalibrated relative outlier threshold in 01b Super Weight detection combined with missing or failing 01c patching completion.
- **Recommended Action:** Calibrate Super Weight detection with a per-layer z-score / kurtosis sharpness gate and hard top-k cap (e.g., max 2% of layers), and enforce a 01c causal patching retry/assertion when causal_critical_count=0.
- **Expected Impact:** Eliminates null alignment gaps across the 21-model registry and prevents super_weight_only or knapsack selectors from over-protecting or mis-protecting layers.
- **Evidence IDs:** `Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama/TinyLlama-1.1B-Chat-v1.0`

### [QUANTIZATION] AWQ_W4A16 Hits an Unbreakable KL Floor (0.12 to 0.30) Despite Aggressive 8-Bit Protection
- **Insight:** All recent instruct AWQ_W4A16 runs aborted at MAX_ITERATIONS=5 or hit the max_avg_bpw=5.00 guardrail (est_bpw=6.03 on sha=df5cdb6) while still failing the strict kl_divergence_vs_fp16 <= 0.08 gate: Llama-3.2-1B-Instruct plateaued at KL=0.12175 (92 protected layers), Llama-3.2-3B-Instruct at KL=0.17212 (90 protected layers, 100% canary/JSON retention), and Qwen2.5-1.5B-Instruct at KL=0.30139 (150 protected layers, 100% canary/JSON retention). Monotonically expanding keep_8bit_layers with outlier_smooth cannot overcome AWQ groupwise quantization error on residual/non-protected blocks.
- **Recommended Action:** Prioritize implementing and testing weight transforms from open hypotheses: grasp_transform (HYP-LIT-2612_30560), hadamard_rotation (HYP-WEIGHT-2026-004), mse_weight_clip (HYP-WEIGHT-2026-001), and recon_err_knapsack (HYP-QUANT-2026-011), while testing GGUF_Q4_K_M and NVFP4 on Llama to establish cross-format baselines.
- **Expected Impact:** Breaks the AWQ_W4A16 KL plateau below 0.08 at <=4.5 average BPW, unlocking the first promoted quantized models.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic Qwen2 Quantization Collapse (KL=15.14) and Base-Model Canary Mismatch
- **Insight:** Factory SHAs 04c5874 and 28a14e0 suffered catastrophic divergence on qwen2 (mean_kl=15.14237, mean_canary=0.0), inflating overall qwen2 mean_kl to 1.44855 and knapsack_skill_alpha mean_kl to 1.86471. Separately, early pretraining checkpoints (TinyLlama-1.1B-step-50K-105b and intermediate-1195k) achieved excellent KL (0.03217 and 0.06266) but scored 0.0 to 0.0556 on instruct/JSON canaries because base checkpoints lack instruction-following capability even in FP16.
- **Recommended Action:** Add an FP16 baseline canary pre-check in 05b_fast_eval so base models are gated on relative canary retention (quant/fp16) rather than absolute instruct canary pass rate, and bisect SHAs 04c5874/28a14e0 to add a post-quant weight sanity check (NaN/norm explosion) before fast_eval.
- **Expected Impact:** Prevents false aborts on valid base-model quantizations and catches numerical collapse early.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [MERGE] Area 2 Merging Stalled on High-Abort Raw TIES With Unused Subspace Projections
- **Insight:** Only TIES has been tested across both llama and qwen2 families, exhibiting a 62.9% abort rate across 35 historical runs due to raw weight-space vector interference and ESD alpha degradation (32 to 35% of layers already show alpha < 2 spectral traps pre-merge). Meanwhile, dare_ties has only 2 runs (0.0% abort rate, best_kl=0.15134), subspace_projected_ties has 0 runs, sp_lora_merge remains unimplemented, and recent trace digests contain zero merge experiments.
- **Recommended Action:** Implement the HIGH-priority sp_lora_merge plugin, run systematic benchmarking of dare_ties and subspace_projected_ties on Qwen2.5-1.5B-Instruct/Coder/Math and Llama-3.2-1B/3B checkpoints, and enforce a pre/post-merge ESD alpha-preservation gate.
- **Expected Impact:** Reduces merge abort rate from >60% toward <20% and unlocks functional multi-skill merged candidates for surgical quantization.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

### [EFFICIENCY] Telemetry Bugs in cloudflare_r2 VRAM Estimation, Duplicate Ledger Commits, and Uncapped 01a Audits
- **Insight:** All 05_surgical_quant steps using cloudflare_r2 storage log estimated_vram_gb=0.0, blinding pre-eval VRAM guardrails while actual peak_vram_gb reaches 6.18 GB on Llama-3.2-3B-Instruct and 2.94 GB on Qwen2.5-1.5B-Instruct. Additionally, Era 2 fixed the 01a recommended_keep_8bit_count cap (dropping Llama-3.2-3B-Instruct from 118 to 49 layers on sha=e7b1a5e), and the ledger shows paired SHAs with identical metrics where one is aborted and one is not (e.g., 1caae5f vs 34991cc, 04c5874 vs 28a14e0, 9092baf vs df5cdb6).
- **Recommended Action:** Fix VRAM/size estimation in 05_surgical_quant when storage=cloudflare_r2, deduplicate two-phase ledger logging per experiment_id so aborted overrides update the existing row instead of creating twin SHA entries, and purge pre-Era-2 cached 01a profiles with >25% keep_8bit recommendations.
- **Expected Impact:** Restores accurate pre-eval bit-budget/VRAM telemetry and eliminates skew in per-SHA and per-selector analytics.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Set wanda_forward as the mandatory default 01b skill_localizer, remove or quarantine backward_atp until gradient-hook alignment is validated >0.30, and fix the plugin usage logger so wanda_forward increments run_count accurately.
- Calibrate Super Weight detection in 01b with per-layer z-score sharpness filtering and a strict top-k layer cap (<=2% of layers) to prevent 148 to 193 false-positive Super Weights on <1B models, and require 01c to retry or flag failed patching when causal_critical_count=0.
- Implement the three top-priority missing plugins: sp_lora_merge (Area 2 merge_operator), grasp_transform (Area 3 weight_transform), and causal_circuit_knapsack / recon_err_knapsack (Area 1/3 layer_selector).
- Fix estimated_vram_gb=0.0 reporting in 05_surgical_quant for cloudflare_r2 storage backends by computing tensor byte footprints prior to upload.
- Add a post-quantization tensor sanity check (finite check and logit-norm bound) before 05b_fast_eval to abort KL=15.14 collapses immediately, and enforce atomic upsert in the experiment ledger to prevent twin SHA rows (e.g., 04c5874 and 28a14e0).

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only layer_selector in policy (move from active rotation to disabled) and block runs without valid non-null 01c causal patching alignment.
- Gate 05b_fast_eval canary checks on relative canary retention (quant_canary / fp16_canary >= 0.90) rather than absolute pass rate so base pretraining checkpoints are not falsely penalized for zero FP16 instruction-following.
- Relax or stratify the strict kl_divergence_vs_fp16 <= 0.08 gate when canary_retention=1.0 and json_retention=1.0, or cap keep_8bit_layers strictly at <=25% / avg_bpw <=4.75 and force supervisor switching to alternative weight_transforms (Hadamard/GRASP/MSE-clip) after iter 2 if KL reduction per iter is <0.03.
- Mandate a merge-pillar quota (at least 30% of queued experiments) evaluating dare_ties, subspace_projected_ties, and sp_lora_merge with pre/post-merge WeightWatcher ESD alpha tracking.
- Expand quantization coverage on llama beyond AWQ_W4A16 to include GGUF_Q4_K_M and NVFP4 to test HYP-QUANT-2026-016 and establish non-AWQ KL floors.

### Priority Model Families to Discover Next
`qwen2`, `llama`, `smollm`, `phi3`, `gemma2`
