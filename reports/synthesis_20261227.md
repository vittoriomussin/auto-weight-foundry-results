# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T21:32:18.679352+00:00`
- **Factory Git SHA:** `5323a78`
- **Experiments Reviewed:** `40`
- **Intermediate Trace Steps Inspected:** `694`

## Executive Summary
Across 40 logged experiments and 694 intermediate trace steps spanning 21 profiled models (llama and qwen2), only 1 run (sha=e0ab42e, KL=0.07997, canary=0.625, VRAM=0.516 GB) achieved promotion while 13 of 40 runs aborted (32.5%). All three research pillars face structural bottlenecks: (1) Interpretability suffers from weak localization-to-causal alignment (mean Spearman r=0.1588 across 18 patched models, with negative correlations on Qwen2.5-Math and TinyLlama and noisy backward_atp alignment of -0.1049 on Llama-3.2-3B-Instruct vs 0.3846 for wanda_forward) plus anomalous Super Weight spikes (148 to 193) on 3 unpatched models; (2) Layer Merging is stalled, with zero merge steps in recent traces, a 62.9% abort rate on TIES, and unused subspace-projection operators (subspace_projected_ties, sp_lora_merge); (3) Surgical Quantization hits an AWQ_W4A16 + outlier_smooth KL floor of 0.12 to 0.30 on 1B-3B instruct models, exhausting MAX_ITERATIONS=5 or tripping the 5.00 max_avg_bpw guardrail, while Fisher/reconstruction-error knapsack selectors and weight transforms (GRASP, MSE clipping, Hadamard rotation) remain untested. All 10 pending_backlog_models are recent general base, instruct, or coding models under 7B and pass backlog hygiene.

## Factory Version Comparisons (`factory_git_sha`)
- sha=e0ab42e and sha=e7f5fb1 achieved the lowest KL (0.07997, canary=0.625, VRAM=0.516 GB), with e0ab42e yielding the sole promoted model.
- shas 1fddc5d, 2629308, 63f063b, d4ba1b2, and ebb38e7 clustered tightly at KL=0.08306 (canary=0.625, VRAM=0.528 GB), missing the 0.08 gate by 0.00306.
- shas 04c5874 and 28a14e0 represent severe regressions with mean_kl=15.14237 and 0.0 canary pass rate.
- shas 9092baf and df5cdb6 (Llama-3.2-3B-Instruct, Era 2) ran at KL=0.21223 with 0.75 canary retention and 6.178 GB VRAM, aborting on est_bpw=6.03 >= 5.00.
- shas e7b1a5e (wanda_forward, 01a 25% cap=49, alignment=0.3846) outperformed sha 3e02471 (backward_atp, 01a cap=118, alignment=-0.1049) on Llama-3.2-3B-Instruct.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-to-Causal Alignment and Super Weight Threshold Anomalies
- **Insight:** Mean Spearman alignment between 01b skill localization and 01c causal patching across 18 models is only 0.1588. On unsloth/Llama-3.2-3B-Instruct, backward_atp dropped alignment to -0.1049 whereas wanda_forward reached 0.3846; backward_atp on unsloth/Qwen2.5-1.5B-Instruct also scored 0.0559. Negative alignments on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and TinyLlama-1.1B-step-50K (-0.3077) show saliency maps anti-correlate with causal circuits on math/undertrained models. Additionally, Qwen2.5-0.5B (162), Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) show 10x Super Weight inflation alongside 0 causal_critical_count and null alignment, and wanda_forward logs run_count=0 in technique_usage_matrix despite active trace execution.
- **Recommended Action:** Standardize 01b localization on calibrated wanda_forward or hybrid causal-weighted saliency (HYP-SKILL-2026-001), enforce quantile-capped Super Weight detection (max 24 per model) with mandatory 01c patching verification, and fix telemetry attribution so wanda_forward and backward_atp runs increment technique_usage_matrix.
- **Expected Impact:** Raises mean_localization_causal_alignment above 0.45 and prevents misallocated 8-bit protection budgets on noisy Super Weight or anti-correlated saliency layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1, tinyllama__tinyllama-1.1b-in_20261223_020455_iter1`

### [QUANTIZATION] AWQ_W4A16 + outlier_smooth Hits a KL Floor Above 0.08 on 1B-3B Instruct Models
- **Insight:** Despite monotonic 8-bit layer expansion and full canary/JSON retention, 1B-3B instruct models plateau well above the 0.08 KL gate: Llama-3.2-1B-Instruct stalled at KL=0.12175 (92 protected layers), Llama-3.2-3B-Instruct hit KL=0.17212 (90 layers) and tripped est_bpw=6.03 >= 5.00 at 75 layers (sha=df5cdb6), and Qwen2.5-1.5B-Instruct plateaued at KL=0.28452 to 0.30139 (146 to 150 layers). Meanwhile, knapsack_skill_alpha averaged KL=1.5169 across 25 ledger runs (10 aborts) vs 0.08306 for alpha_only (5 runs), and 6 open quantization/weight-transform hypotheses remain untested.
- **Recommended Action:** Implement and benchmark fisher_diag_knapsack (HYP-QUANT-2026-009), recon_err_knapsack (HYP-QUANT-2026-011), causal-circuit-weighted knapsack (HYP-SKILL-2026-001), and closed-form weight transforms (grasp_transform, mse_weight_clip, Hadamard rotation) instead of monotonically inflating keep_8bit_layers past 5.0 bpw.
- **Expected Impact:** Breaks the 0.12 to 0.30 KL plateau under AWQ_W4A16 within the 5.0 bpw budget and reduces MAX_ITERATIONS=5 aborts.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] Layer Merging Pipeline Stalled with High TIES Abort Rate and Unused Subspace Operators
- **Insight:** Recent experiment traces jump directly from 01c_causal_patching to 05_surgical_quant without executing orthogonality, merge, or post-merge ESD steps. Historically, only TIES has meaningful coverage (35 runs) with a 62.9% abort rate, while dare_ties has only 2 runs (KL=0.15134, 0% aborts), subspace_projected_ties has 0 runs, and sp_lora_merge remains unimplemented. Pre-merge WeightWatcher ESD audits also reveal severe heavy-tail instability (32.14% to 35.2% layers with alpha < 2 and 38 to 69 spectral traps).
- **Recommended Action:** Implement sp_lora_merge and route multi-checkpoint/instruct-coder pairs through subspace_projected_ties and dare_ties with spectral_trap_dampening (HYP-WEIGHT-2026-002) and post-merge ESD gating.
- **Expected Impact:** Cuts merge abort rate from 62.9% toward <20% and unlocks functional subspace preservation across Qwen3, Llama-3.2, and SmolLM3 families.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [REGRESSION] Catastrophic KL Regressions and Un-Reported estimated_vram_gb in R2 Storage Runs
- **Insight:** Two ledger revisions (sha=04c5874 and sha=28a14e0) suffered catastrophic divergence (mean_kl=15.14237, canary=0.0), pulling knapsack_skill_alpha mean KL up to 1.5169. Additionally, all recent cloudflare_r2 runs (shas d307967, 9092baf, 18b03d5, and iterations 1-5) report estimated_vram_gb=0.0 in 05_surgical_quant even though 05b_fast_eval measures 2.93 GB on Qwen2.5-1.5B-Instruct and 6.10 to 6.18 GB on Llama-3.2-3B-Instruct.
- **Recommended Action:** Add a pre-eval quantization sanity check that aborts if dequantized norm drift exceeds 5x before logging KL=15.14, and fix 05_surgical_quant to compute estimated_vram_gb directly from tensor byte sizes regardless of cloudflare_r2 vs local_fs storage.
- **Expected Impact:** Eliminates 0.0 GB VRAM telemetry blind spots and catches broken scale/zero-point states before full fast_eval runs.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [EFFICIENCY] Early Pretraining Checkpoints Waste Quant Iterations on Non-Instructional Canaries
- **Insight:** TinyLlama-1.1B-step-50K and intermediate-1195k passed KL gates easily (KL=0.03217 to 0.06266) yet were aborted for canary_pass_rate=0.0 to 0.0556 and json_schema_compliance=0.0 to 0.0625. Evaluating absolute canary thresholds instead of retention relative to FP16 baseline (when FP16 itself lacks JSON/instruct capability) triggers futile protected-layer retries.
- **Recommended Action:** Gate 05b_fast_eval and 06_supervisor_decision on relative canary/JSON retention (quant_score / fp16_score >= 0.85) when FP16 baseline compliance is below 0.25, and enforce early abort after iteration 1 if FP16 canary pass rate is zero.
- **Expected Impact:** Eliminates wasted GPU evaluation cycles on undertrained base checkpoints while preserving strict retention gates for instruct models.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter1, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Implement plugins for sp_lora_merge (merge_operator) and grasp_transform (weight_transform) alongside fisher_diag_knapsack, recon_err_knapsack, and mse_weight_clip/hadamard_rotation to resolve pending_plugin_gaps and open hypotheses.
- Fix 01b_skill_localization telemetry so wanda_forward and backward_atp runs are accurately recorded in technique_usage_matrix, and cap outlier Super Weight detection via robust z-score/quantile thresholding before 01c_causal_patching.
- Update 05_surgical_quant to populate estimated_vram_gb and est_bpw consistently when storage=cloudflare_r2, and add causal_critical_circuit scores directly into knapsack_skill_alpha layer weights (HYP-SKILL-2026-001).
- Add a pre-evaluation weight/logit finite-norm assertion in 05_surgical_quant to prevent KL=15.14 catastrophic quant states from entering fast_eval.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only and restrict backward_atp until its Spearman alignment against 01c causal patching matches or exceeds wanda_forward (>=0.30).
- Require 06_supervisor_decision to switch weight_transform (e.g., grasp_transform, mse_weight_clip, or Hadamard rotation) on iteration 2 whenever iteration 1 KL > 0.15 instead of repeating outlier_smooth with incremental keep_8bit_layers expansion.
- Switch fast_eval canary and JSON gating for base/pretraining checkpoints to relative retention vs FP16 baseline to avoid false-negative aborts on models lacking native JSON instruction tuning.
- Ensure all 10 current pending_backlog_models (Qwen3, Qwen2.5-Coder, SmolLM3, Gemma-3, Phi-4-mini, Llama-3.2) remain prioritized while blocking re-queueing of already-profiled TinyLlama and Qwen2.5-Math models.

### Priority Model Families to Discover Next
`smollm`, `gemma2`, `phi3`
