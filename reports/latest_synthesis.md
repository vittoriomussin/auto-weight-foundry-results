# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2026-12-28T13:04:07.601842+00:00`
- **Factory Git SHA:** `e260094`
- **Experiments Reviewed:** `44`
- **Intermediate Trace Steps Inspected:** `700`

## Executive Summary
Across 44 logged experiments and 700 trace steps up to sha e260094, promotion yield remains critically low (1 of 44 promoted, e0ab42e with KL=0.07997; 15+ aborted). Area 1 interpretability shows weak mean localization-causal alignment (0.1588 across 18 patched models), severe negative alignment on math and early checkpoints (-0.5315 on Qwen2.5-Math-1.5B-Instruct, -0.3077 on TinyLlama-1.1B-step-50K-105b), backward_atp underperforming wanda_forward (-0.1049 vs 0.3846 on Llama-3.2-3B-Instruct), and Super Weight detector saturation (148-193 super weights with 0 causal circuits on 3 models). Area 2 merging over-relies on ties (62.9% abort rate across 35 runs) while subspace_projected_ties remains unused and sp_lora_merge is unimplemented. Area 3 quantization hits an AWQ_W4A16 KL plateau (>0.12-0.30 vs the <=0.08 gate) despite outlier_smooth and monotonic 8-bit expansion up to 90-150 layers, alongside 4 catastrophic KL~15.14-15.19 failures under knapsack_skill_alpha and a telemetry bug reporting estimated_vram_gb=0.0 when using cloudflare_r2 storage. All 10 pending_backlog_models are recent general base, instruct, or coding models under 7B and should be retained.

## Factory Version Comparisons (`factory_git_sha`)
- Pre-Era-2 local_fs shas (e.g., 743848c, 7a7180e, 45f2d04) logged non-zero estimated_vram_gb (0.91-1.61 GB) and reached 91-92 protected layers, whereas later cloudflare_r2 shas (d307967, 9092baf, 18b03d5, 4b6724b) logged estimated_vram_gb=0.0 while peak_vram_gb rose to 2.93-6.18 GB.
- Only sha e0ab42e achieved full promotion (KL=0.07997, canary=0.625, VRAM=0.516 GB) while near-identical shas (e7f5fb1, d4ba1b2, 1fddc5d, 2629308, 63f063b) achieved 0.07997-0.08306 KL without promotion, indicating razor-thin gate sensitivity.
- On unsloth/Llama-3.2-3B-Instruct, sha 3e02471 (backward_atp, uncapped 01a keep_8bit=118) produced negative localization-causal alignment (-0.1049), whereas sha e7b1a5e (wanda_forward, Era 2 25% 01a cap keep_8bit=49) improved alignment to +0.3846.
- Catastrophic regression cluster in shas 04c5874, 28a14e0, f97582f, and cbdc9fa produced KL=15.14237-15.19761 and canary=0.0, highlighting unguarded scale corruption in knapsack_skill_alpha runs.
- Sha df5cdb6 enforced the Era 2 est_bpw guardrail (6.03 >= 5.00 max_avg_bpw at keep_8bit=75, KL=0.2122), whereas later Llama-3.2-3B shas (d307967..11a39f5) expanded to keep_8bit=90 with KL=0.17212 before hitting MAX_ITERATIONS=5.

## Cross-Experiment Findings
### [INTERPRETABILITY] Low localization-causal alignment and backward_atp regression vs wanda_forward
- **Insight:** Mean localization-causal alignment across 18 patched models is only 0.1588. Direct A/B comparison on Llama-3.2-3B-Instruct shows backward_atp (sha 3e02471) yielded -0.1049 alignment while wanda_forward (sha e7b1a5e) achieved 0.3846. Similarly, backward_atp on Qwen2.5-1.5B-Instruct yielded 0.0559 alignment, and TinyLlama-1.1B-step-50K-105b plus Qwen2.5-Math models show strongly negative correlations (-0.3077 to -0.5315).
- **Recommended Action:** Default 01b_skill_localization to wanda_forward instead of backward_atp, fix skill_localizer tracking in technique_usage_matrix (currently showing 0 runs for wanda_forward), and implement causal_circuit_knapsack (HYP-SKILL-2026-001) to weight layer selection by empirical 01c causal recovery.
- **Expected Impact:** Raise mean localization-causal alignment above 0.40 and prevent misallocated 8-bit protection budgets on non-causal layers.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [INTERPRETABILITY] Super Weight detector saturation on 3 models with zero causal circuits
- **Insight:** Three profiled models (Qwen/Qwen2.5-0.5B with 162, Qwen/Qwen3-0.6B with 193, and TinyLlama-1.1B-Chat-v1.0 with 148) exhibit an order-of-magnitude explosion in super_weights_count (versus 9-20 for all other models) alongside 0 causal_critical_count and null alignment. Concurrently, super_weight_only selection is falsified in literature (best_kl=4.86116) and unpromoted across 10 ledger runs (mean_kl=0.24623).
- **Recommended Action:** Replace absolute threshold super-weight detection in 01b with per-layer IQR or Z-score outlier sharpness gating capped per block, and formally deprecate super_weight_only in layer_selector.
- **Expected Impact:** Eliminates false-positive super-weight saturation on small models and removes a falsified selector from automated search.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-in_20261223_020455_iter1, unsloth__llama-3.2-1b-instru_20261222_203059_iter1`

### [QUANTIZATION] AWQ_W4A16 hits KL divergence plateau above 0.08 gate despite Era 2 cap and outlier_smooth
- **Insight:** Even with outlier_smooth enabled and monotonic expansion of keep_8bit_layers up to 90-150 layers, Llama-3.2-1B-Instruct plateaued at KL=0.12175, Llama-3.2-3B-Instruct at KL=0.17212 (after a BPW guardrail override at 6.03 bpw in df5cdb6), and Qwen2.5-1.5B-Instruct at KL=0.28452-0.30139, all aborting at MAX_ITERATIONS=5.
- **Recommended Action:** Implement grasp_transform (target-aware nullspace selection), mse_weight_clip (HYP-WEIGHT-2026-001), and recon_err_knapsack / fisher_diag_knapsack selectors to minimize quantization reconstruction error within the <=5.0 bpw budget.
- **Expected Impact:** Breaks the 0.12-0.30 AWQ_W4A16 KL floor to bring instruct models under the 0.08 promotion threshold without exceeding BPW caps.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Catastrophic KL~15.14-15.19 explosions and TinyLlama low-KL canary collapse
- **Insight:** Four ledger revisions (04c5874, 28a14e0, f97582f, cbdc9fa) using knapsack_skill_alpha suffered catastrophic KL=15.14237-15.19761 with 0.0 canary retention, skewing knapsack_skill_alpha mean_kl to 2.40152. Separately, TinyLlama checkpoints passed KL<=0.08 (0.03217-0.06266) yet scored 0.0-0.0556 canary and 0.0-0.0625 JSON compliance.
- **Recommended Action:** Add an activation/logit sanity check and pre-quant weight scale validation in 05_surgical_quant to fast-abort NaN/scale collapses, and gate TinyLlama early checkpoints when FP16 baseline canary pass rate is near zero.
- **Expected Impact:** Prevents wasted evaluation compute on broken quantizations and noisy failures in selector statistics.
- **Evidence IDs:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

### [MERGE] Layer merging bottlenecked on ties with 62.9% abort rate and unused subspace operators
- **Insight:** Only ties has been systematically exercised across llama and qwen2 families, carrying a 62.9% abort rate across 35 literature matrix runs despite achieving a 0.03217 best KL. Meanwhile, subspace_projected_ties has 0 runs, dare_ties only 2 runs (best_kl=0.15134), and sp_lora_merge remains unimplemented.
- **Recommended Action:** Activate subspace_projected_ties in the merge experiment queue and implement the sp_lora_merge plugin to mitigate subspace interference across multi-skill donors.
- **Expected Impact:** Reduces merge abort rates below 30% and improves ESD alpha preservation and orthogonality in merged checkpoints.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_183720_iter1`

### [EFFICIENCY] Zeroed VRAM estimate telemetry on cloudflare_r2 storage and family imbalance
- **Insight:** Every 05_surgical_quant step using storage=cloudflare_r2 logged estimated_vram_gb=0.0 even when actual fast-eval peak_vram_gb reached 2.9365-6.1777 GB (shas d307967, 9092baf, 18b03d5). Additionally, 42 of 44 ledger runs are qwen2 with only 2 on llama and 0 on gemma2, smollm, or phi3.
- **Recommended Action:** Compute estimated_vram_gb from in-memory model tensor sizes and quantization bit-widths prior to remote R2 upload, and prioritize backlog expansion runs for gemma2, smollm, phi3, and llama.
- **Expected Impact:** Restores accurate pre-eval VRAM budget enforcement on R2 runs and validates surgical quantization across 5 distinct architectures.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- Switch default 01b_skill_localization method from backward_atp to wanda_forward and record localizer name into technique_usage_matrix so run_count is accurately tracked.
- Replace fixed-threshold Super Weight detection in 01b with per-layer robust Z-score/MAD outlier sharpness gating (capped per transformer block) to prevent 150+ super-weight false positives on Qwen2.5-0.5B, Qwen3-0.6B, and TinyLlama-Chat.
- Fix 05_surgical_quant telemetry so estimated_vram_gb is computed from parameter byte-size and quant bit-width independent of storage backend (cloudflare_r2 vs local_fs).
- Implement pending high-priority plugins: causal_circuit_knapsack (HYP-SKILL-2026-001), recon_err_knapsack (HYP-QUANT-2026-011), fisher_diag_knapsack (HYP-QUANT-2026-009), grasp_transform (HYP-LIT-2612_30560), mse_weight_clip (HYP-WEIGHT-2026-001), and sp_lora_merge.
- Add pre-eval logit-divergence sanity check and scale-collapse guard in 05_surgical_quant to abort KL>5.0 runs immediately without full canary evaluation.

### Policies & Declarative Config (`config/foundry.yaml`)
- Deprecate super_weight_only in layer_selector registry and forbid fallback to super_weight_only in automated retries.
- Require localization_causal_alignment >= 0.20 (or wanda_forward fallback re-profiling) before trusting 01b skill maps in knapsack_skill_alpha.
- Trigger early weight-transform switch (from outlier_smooth to grasp_transform or mse_weight_clip) after iteration 2 if KL reduction per step is < 0.02, rather than exhausting iterations 3-5 expanding keep_8bit_layers toward the BPW cap.
- Gate quantization candidates on minimum FP16 baseline canary_pass_rate >= 0.25 so under-trained intermediate checkpoints (e.g., TinyLlama-step-50K) do not consume multi-iteration quant retries.
- Enforce cross-family scheduling parity by routing at least 50% of queue slots to llama, gemma2, smollm, and phi3 until each has >= 5 promoted or falsified Era 2 runs.

### Priority Model Families to Discover Next
`gemma2 (unsloth/gemma-3-1b-it) for non-Qwen/Llama attention and RMSNorm outlier behavior`, `smollm (HuggingFaceTB/SmolLM3-3B, SmolLM3-3B-Base) for modern <4B GQA architectures`, `phi3 (microsoft/Phi-4-mini-instruct) for dense reasoning instruct under 4B`, `llama (unsloth/Llama-3.2-1B, Llama-3.2-3B-Instruct) to close the 2-vs-42 ledger gap against qwen2`, `qwen2 (Qwen/Qwen3-0.6B-Base, Qwen3-1.7B, Qwen3-1.7B-Base, Qwen2.5-Coder-3B-Instruct) for Qwen3 vs Qwen2.5 era comparisons`
