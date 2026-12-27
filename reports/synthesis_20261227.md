# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-27T20:16:27.214289+00:00`
- **Factory Git SHA:** `ab21432`
- **Experiments Reviewed:** `25`
- **Intermediate Trace Steps Inspected:** `660`

## Executive Summary
Across 25 logged experiments (660 trace steps spanning 189 traced runs and 21 profiled models), the foundry achieved 0 promotions and a 40% abort rate. All three research pillars face distinct bottlenecks: (1) Area 1 Interpretability suffers from weak localization-to-causal alignment (mean Spearman 0.1588), a regression in backward_atp (-0.1049 on Llama-3.2-3B-Instruct vs +0.3846 for wanda_forward), and uncalibrated Super Weight spikes (148-193 counts) on three models lacking causal patching; (2) Area 2 Layer Merging has zero recent merge runs in the 25-row ledger while historical TIES exhibits a 62.9% abort rate and subspace_projected_ties/sp_lora_merge remain untested; (3) Area 3 Surgical Quantization under AWQ_W4A16 + outlier_smooth + knapsack_skill_alpha hits an irreducible KL floor above the 0.08 gate (0.1218-0.3014) even when protecting 90-150 layers, underscoring the urgent need for Fisher/reconstruction-error knapsack selectors and Hadamard/GRASP weight transforms. All 10 pending backlog models pass size (<7B) and domain hygiene checks.

## Factory Version Comparisons (`factory_git_sha`)
- sha=3e02471 vs sha=e7b1a5e (Llama-3.2-3B-Instruct 01a/01b/01c): backward_atp on 3e02471 yielded -0.1049 causal alignment and uncapped 01a recommended 118 8-bit layers; wanda_forward + 25% 01a cap on e7b1a5e improved alignment to +0.3846 and reduced 01a recommendation to 49 layers.
- sha=15d5ec7/cb4149f vs sha=9092baf/df5cdb6 vs sha=d307967..11a39f5 (Llama-3.2-3B-Instruct quant): mean KL improved from 0.49357 (vram 6.037GB, canary 0.875) to 0.21223 (df5cdb6 aborted by est_bpw=6.03 guardrail at 75 layers) and 0.17212 at iter 5 (11a39f5, 90 layers, canary 0.75), still failing <= 0.08.
- sha=1caae5f/34991cc vs sha=972b9fa/90300f6 (Qwen2 0.5B/1.5B tier): mean_kl shifted from 0.15987 (vram 0.474GB, canary 0.625) to 0.19234 (vram 0.485GB, canary 0.625), showing no breakthrough on the KL plateau across recent SHAs.
- Paired SHA ledger duplication: ten SHA pairs (e.g., cb4149f/15d5ec7, 9092baf/df5cdb6, 1caae5f/34991cc, 972b9fa/90300f6) log identical KL, canary, and VRAM metrics with one marked aborted and one non-aborted, reflecting separate worker vs supervisor commit logging.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low Localization-to-Causal Alignment and Super Weight Calibration Spikes
- **Insight:** Mean localization_causal_alignment across 18 patched models is only 0.1588, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), TinyLlama-1.1B-step-50K-105b (-0.3077), and Llama-3.2-3B-Instruct under backward_atp (-0.1049). Additionally, Qwen/Qwen2.5-0.5B (162), Qwen/Qwen3-0.6B (193), and TinyLlama-1.1B-Chat-v1.0 (148) show 8x-15x inflated super_weights_count with 0 causal_critical_count and skipped 01c_causal_patching, indicating an uncalibrated outlier threshold on earlier SHAs and noisy 01b saliency maps that fail to guide downstream 8-bit layer protection.
- **Recommended Action:** Enforce wanda_forward or causal-circuit-weighted saliency over backward_atp as default, normalize Super Weight detection via per-layer z-score MAD thresholding (target <=25 weights), backfill 01c_causal_patching on the 3 unpatched models, and activate HYP-SKILL-2026-001 (causal-circuit-weighted knapsack).
- **Expected Impact:** Raises mean localization_causal_alignment above 0.45 and prevents knapsack_skill_alpha from wasting 8-bit budget on non-causal projections.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [REGRESSION] backward_atp Localization Regression and Uncapped 01a Protection Bloat
- **Insight:** Comparing Llama-3.2-3B-Instruct profiling runs, sha=3e02471 switched 01b to backward_atp and dropped alignment to -0.1049 while 01a recommended 118 keep_8bit layers; sha=e7b1a5e restored wanda_forward (+0.3846 alignment) and capped 01a recommendations at 49 layers (25% cap). Similarly, unsloth/Qwen2.5-1.5B-Instruct under backward_atp (sha=d7148e9) achieved only 0.0559 alignment and later required 150/196 layers in 8-bit without passing KL <= 0.08. Uncapped protection on sha=9092baf/df5cdb6 triggered the est_bpw=6.03 >= 5.00 guardrail abort.
- **Recommended Action:** Deprecate backward_atp until gradient-norm scaling per block is fixed, enforce the 25% 01a cap and est_bpw < 5.00 pre-flight check before running 05_surgical_quant, and re-profile unsloth/Qwen2.5-1.5B-Instruct with wanda_forward.
- **Expected Impact:** Eliminates negative-alignment profiling runs and prevents pointless >5.0 bpw quantization loops.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1`

### [QUANTIZATION] AWQ_W4A16 + outlier_smooth Hits Irreducible KL Floor Above 0.08
- **Insight:** Across all 25 ledger rows, 0 experiments were promoted. Even with monotonic keep_8bit expansion up to 90-150 layers and outlier_smooth enabled, AWQ_W4A16 plateaus at KL=0.12175 (Llama-3.2-1B-Instruct, 92 layers), KL=0.17212 (Llama-3.2-3B-Instruct, 90 layers), and KL=0.28452-0.30139 (Qwen2.5-1.5B-Instruct, 146-150/196 layers). Meanwhile, super_weight_only remains in 9/25 ledger runs despite being FALSIFIED in the technique matrix (best_kl=4.86116), and zero Fisher/reconstruction-error knapsack or Hadamard/GRASP transform runs have been executed.
- **Recommended Action:** Remove super_weight_only from active scheduling immediately, implement and run Hadamard rotation (HYP-WEIGHT-2026-004), grasp_transform, and recon_err_knapsack / fisher_diag_knapsack (HYP-QUANT-2026-011, HYP-QUANT-2026-009) to replace heuristic skill-alpha layer selection.
- **Expected Impact:** Breaks the 0.12-0.30 AWQ KL plateau to reach <= 0.08 while keeping 8-bit protected layers <= 25% of total projections.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [MERGE] Area 2 Merge Pipeline Idle in Ledger While TIES Shows 62.9% Abort Rate
- **Insight:** The 25-row experiment ledger and intermediate trace digest are completely dominated by standalone p1quant jobs, leaving Area 2 merge evaluation unexercised in recent factory SHAs. Historically, TIES has a 62.9% abort rate across 35 runs due to vector-space interference, dare_ties has only 2 runs, registered subspace_projected_ties has 0 runs (UNUSED), and recommended sp_lora_merge is not yet implemented.
- **Recommended Action:** Schedule immediate benchmark runs of subspace_projected_ties against ties and dare_ties on Qwen2.5 and Llama-3.2 instruct+coder pairs, and prioritize implementing the sp_lora_merge plugin.
- **Expected Impact:** Reduces merge abort rate from 62.9% toward <20% and validates ESD preservation and inter-skill orthogonality.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

### [EFFICIENCY] R2 Storage VRAM Telemetry Bug, Registry Blindspot, and Early-Checkpoint Waste
- **Insight:** Every 05_surgical_quant step using storage=cloudflare_r2 logs estimated_vram_gb=0.0 despite 05b_fast_eval measuring 2.93-6.18 GB peak VRAM. Additionally, wanda_forward shows run_count=0 in technique_usage_matrix despite running in 01b traces, and TinyLlama intermediate pretraining checkpoints (step-50K, step-1195k) consume multi-iteration quant cycles while yielding 0.0-0.0556 canary pass rates.
- **Recommended Action:** Fix VRAM estimation when artifacts stream to cloudflare_r2, wire 01b_skill_localization telemetry into technique_usage_matrix, and gate out base/intermediate checkpoints whose FP16 canary pass rate is <0.25 prior to 05_surgical_quant.
- **Expected Impact:** Restores accurate VRAM/BPW tracking before eval, unifies interpretability registry metrics, and saves ~25% GPU quantization time.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Fix Super Weight detector thresholding in 01b_skill_localization using per-layer MAD/z-score normalization so Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-1.1B-Chat-v1.0 do not emit 148-193 false-positive super weights, and require 01c_causal_patching whenever 01b finishes.
- Implement recon_err_knapsack and fisher_diag_knapsack in layer_selector (HYP-QUANT-2026-011, HYP-QUANT-2026-009) plus causal-circuit weighting (HYP-SKILL-2026-001) to replace heuristic skill-alpha scoring.
- Implement Hadamard rotation (HYP-WEIGHT-2026-004) and grasp_transform weight_transform plugins for transformers runtime, and implement sp_lora_merge in merge_operator.
- Fix estimated_vram_gb=0.0 calculation in 05_surgical_quant when storage=cloudflare_r2 by computing parameter byte footprint before R2 upload.
- Wire 01b_skill_localization plugin names (wanda_forward, backward_atp) into technique_usage_matrix accounting and unify ledger/supervisor commit SHAs to eliminate duplicate metric rows.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate and block super_weight_only in scheduler policies (falsified with 4.86116 best KL in technique matrix) and restrict backward_atp from production profiling until causal alignment exceeds 0.30.
- Enforce an FP16 canary pre-gate (fp16_canary >= 0.25) before launching multi-iteration 05_surgical_quant to avoid wasting iterations on broken/early checkpoints like TinyLlama step-50K.
- Enforce a hard bpw/layer-ratio stop inside the retry loop (abort if keep_8bit_count > 30% of linear projections or est_bpw >= 5.00 while KL > 0.12) and trigger weight_transform escalation (Hadamard/GRASP) at iteration 2 instead of repeating outlier_smooth.
- Allocate at least 25% of queue slots to Area 2 merges (testing registered subspace_projected_ties and dare_ties across Qwen2/Llama pairs) and enforce backlog deduplication when identical HF mirrors (e.g., unsloth/Llama-3.2-1B vs profiled NousResearch/Llama-3.2-1B) appear.

### Priority Model Families to Discover Next
`gemma2`, `smollm`, `phi3`, `qwen2`, `llama`
