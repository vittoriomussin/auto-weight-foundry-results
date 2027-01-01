# Auto-Weight-Foundry — Meta-Research Synthesis

- **Generated At (UTC):** `2027-01-01T12:16:43.954866+00:00`
- **Factory Git SHA:** `d36aa20`
- **Experiments Reviewed:** `58`
- **Intermediate Trace Steps Inspected:** `739`

## Executive Summary
Across 58 logged experiments and 739 trace steps (through SHA d36aa20), only 1 run achieved promotion (e0ab42e, KL=0.07997, canary=0.625, VRAM=0.516GB using knapsack_skill_alpha with outlier_smooth). Pillar 1 Interpretability is the primary upstream bottleneck: mean localization-causal alignment is only 0.1442 across 18 patched models, with backward_atp producing near-zero or negative alignment (-0.1049 on Llama-3.2-3B-Instruct, 0.0559 on Qwen2.5-1.5B-Instruct) and 3 models exhibiting uncalibrated Super Weight explosions (148-193 super weights) with zero causal circuits patched. Pillar 2 Merging shows extreme fragility: ties has a 94.4% abort rate over 18 runs while dare_ties and subspace_projected_ties remain at 0 runs. Pillar 3 Quantization hits a hard KL plateau (0.12-0.30) on 1B-3B instruct models under AWQ_W4A16 even when protecting 90-150 layers in 8-bit, while hadamard_rotation caused total model collapse (KL > 15.1, canary 0.0). All 8 pending backlog models pass freshness, generality, and <7B criteria.

## Factory Version Comparisons (`factory_git_sha`)
- e0ab42e (PROMOTED, KL=0.07997, canary=0.625, VRAM=0.516GB) & e7f5fb1 (KL=0.07997) vs d4ba1b2/1fddc5d/2629308/63f063b (KL=0.08306, canary=0.625, VRAM=0.528GB): outlier_smooth combined with knapsack_skill_alpha broke the 0.08306 identity/alpha_only KL floor.
- 3e02471 (backward_atp on Llama-3.2-3B-Instruct, alignment=-0.1049, rec_keep_8bit=118) vs e7b1a5e (wanda_forward on Llama-3.2-3B-Instruct, alignment=0.3846, rec_keep_8bit=49): wanda_forward improved causal alignment by +0.4895 and reduced excessive 8-bit layer recommendations by 58%.
- 04c5874/28a14e0 (KL=15.14237, canary=0.0) & cbdc9fa/f97582f (KL=15.19761, canary=0.0) vs 4f315c3/0d37517 (KL=0.14665, canary=0.625): hadamard_rotation introduced a 100x KL regression compared to non-rotated baselines.
- 9092baf/df5cdb6 (Llama-3.2-3B-Instruct, 75 keep_8bit, KL=0.21223, est_bpw=6.03 abort) vs 181651a/11a39f5 (Llama-3.2-3B-Instruct, 87-90 keep_8bit, KL=0.17004-0.17212, VRAM=6.097GB): expanding 8-bit layers lowered KL slightly but plateaued far above 0.08.
- 2e3cf58/30932d0/ef649de/885f6f2 (recent SHAs, KL=0.18908-0.20957, canary=0.875, VRAM=3.267GB) vs 5e57a9a/33c64d1 (older SHAs, KL=0.14171-0.15468, canary=0.625, VRAM=0.497-0.508GB): recent larger-model runs achieve strong canary pass rates (0.875) at 3.27GB VRAM but still fail the 0.08 KL gate.

## Cross-Experiment Findings
### [INTERPRETABILITY] Severe Localization-Causal Misalignment Undermines Knapsack Layer Protection
- **Insight:** Mean localization_causal_alignment across 18 models is 0.1442, with negative correlations on Qwen2.5-Math-1.5B-Instruct (-0.5315), Qwen2.5-Math-1.5B (-0.4336), and early TinyLlama checkpoints (-0.3077). On Llama-3.2-3B-Instruct, backward_atp scored -0.1049 alignment and over-recommended 118 keep_8bit layers, whereas wanda_forward scored +0.3846 and recommended 49 layers. On Qwen2.5-1.5B-Instruct, backward_atp yielded 0.0559 alignment, causing downstream surgical quant to protect 150 of 196 layers while still failing at KL=0.30139. Meanwhile alpha_only achieved 0.08306 mean KL without relying on noisy skill maps.
- **Recommended Action:** Deprioritize backward_atp as default localizer, standardize on wanda_forward augmented with causal-recovery reweighting, and implement causal-circuit-weighted and reconstruction-error knapsack selectors (HYP-SKILL-2026-001, HYP-QUANT-2026-011).
- **Expected Impact:** Raise mean localization_causal_alignment above 0.40 and reduce wasted 8-bit layer allocations on non-causal projections.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instru_20261227_094601_iter1, unsloth__llama-3.2-3b-instru_20261227_183720_iter1, unsloth__qwen2.5-1.5b-instru_20261226_231232_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [INTERPRETABILITY] Uncalibrated Super Weight Sharpness and Missing Causal Patching on Three Models
- **Insight:** Three of 21 profiled models (Qwen/Qwen2.5-0.5B with 162, Qwen/Qwen3-0.6B with 193, and TinyLlama-1.1B-Chat-v1.0 with 148) exhibit 10x inflated super_weights_count compared to peers (9-20) and recorded 0 causal critical circuits with null localization_causal_alignment. Flat outlier thresholds dilute Super Weight sharpness and break super_weight_only protection (mean KL=0.22207).
- **Recommended Action:** Enforce a relative z-score or top-k percentile sharpness cap (max 24 super weights per model) in 01b_skill_localization and make 01c_causal_patching retry with expanded block-level sweep whenever causal_critical_count equals 0.
- **Expected Impact:** Eliminate null causal patching profiles and restore sharp Super Weight identification across sub-1B models.
- **Evidence IDs:** `Qwen/Qwen2.5-0.5B, Qwen/Qwen3-0.6B, TinyLlama/TinyLlama-1.1B-Chat-v1.0, tinyllama__tinyllama-1.1b-st_20261222_121940_iter1`

### [MERGE] TIES Merge Suffers 94.4% Abort Rate While Orthogonal Alternatives Remain Unused
- **Insight:** Only ties has been evaluated in the merge_operator slot (18 runs, 94.4% abort rate), while registered operators dare_ties and subspace_projected_ties have 0 runs. Pre-merge WeightWatcher ESD audits show 31.8% to 35.2% of layers have alpha < 2 (38 to 69 spectral traps across Llama-3.2 and Qwen2.5 models), indicating severe weight-space interference when unprojected TIES merges collide with heavy-tailed ESD layers.
- **Recommended Action:** Run controlled A/B experiments activating dare_ties and subspace_projected_ties with ESD-weighted task-vector dampening on spectral trap layers (alpha < 2).
- **Expected Impact:** Cut merge abort rate from 94.4% below 40% while preserving post-merge canary pass rates and ESD alpha stability.
- **Evidence IDs:** `sha:e0ab42e, sha:885f6f2, sha:ef649de`

### [QUANTIZATION] AWQ_W4A16 Hits Hard KL Plateau on 1B-3B Models Despite Monotonic 8-Bit Expansion
- **Insight:** Although outlier_smooth enabled the single promoted run (e0ab42e, KL=0.07997), it plateaus well above the 0.08 KL gate on larger instruct models: Llama-3.2-1B-Instruct stalled at KL=0.12175 (92 protected layers), Llama-3.2-3B-Instruct stalled at KL=0.17004-0.17212 (87-90 layers, triggering est_bpw=6.03 >= 5.00 override at 75 layers), and Qwen2.5-1.5B-Instruct stalled at KL=0.28452-0.30139 (146-150 layers). Simply adding more 8-bit layers cannot fix groupwise 4-bit scale clipping error on remaining layers.
- **Recommended Action:** Implement and test per-channel MSE weight clipping (HYP-WEIGHT-2026-001), spectral trap singular-value dampening (HYP-WEIGHT-2026-002), and Fisher/reconstruction-error knapsack solvers (HYP-QUANT-2026-009, HYP-QUANT-2026-011) instead of retrying pure keep_8bit expansion beyond iteration 3.
- **Expected Impact:** Break the 0.12-0.30 KL plateau on 1B-3B instruct models while staying strictly below the 5.00 average bpw guardrail.
- **Evidence IDs:** `unsloth__llama-3.2-1b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter5, unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter5`

### [REGRESSION] Hadamard Rotation Causes Total Quantization Collapse Across Four Revisions
- **Insight:** All runs using hadamard_rotation produced catastrophic KL divergence spikes of 15.14237 to 15.19761 and 0.0 canary pass rate (100% abort/failure rate), skewing knapsack_skill_alpha mean KL to 1.8798 and qwen2 family mean KL to 1.3349.
- **Recommended Action:** Remove hadamard_rotation from active rotation/transform candidate pools immediately and mark it deprecated in the plugin registry until inverse-transform scale calibration is verified in unit tests.
- **Expected Impact:** Eliminate catastrophic KL > 15 failures and prevent wasted GPU eval cycles.
- **Evidence IDs:** `sha:04c5874, sha:28a14e0, sha:cbdc9fa, sha:f97582f`

### [EFFICIENCY] Telemetry Blind Spots in R2 VRAM Estimation, Localizer Accounting, and Untrained Checkpoints
- **Insight:** When storage=cloudflare_r2, 05_surgical_quant reports estimated_vram_gb=0.0 instead of actual quantized weight footprint. Additionally, technique_usage_matrix logs 0 runs for wanda_forward and backward_atp despite extensive execution in 01b traces, blocking automated literature feedback. Finally, 4 iterations were spent quantizing intermediate TinyLlama checkpoints whose FP16 baseline had near-zero canary capability (0.0-0.0556).
- **Recommended Action:** Fix R2 artifact size accounting in 05_surgical_quant, emit skill_localizer plugin tags into the experiment ledger for technique_usage_matrix aggregation, and add an FP16 baseline canary pre-check (>= 0.25) before launching surgical quant loops.
- **Expected Impact:** Restore accurate VRAM/bpw telemetry, close the interpretability plugin feedback loop, and eliminate futile quant loops on incapable checkpoints.
- **Evidence IDs:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1, unsloth__qwen2.5-1.5b-instruct_p1quant_iter1, tinyllama__tinyllama-1.1b-step-5_p1quant_iter2, tinyllama__tinyllama-1.1b-interm_p1quant_iter2`

## Recommended Improvements to the Foundry
### Code & Algorithmic Plugins
- In 01b_skill_localization, switch default localizer from backward_atp to wanda_forward (or hybrid wanda_forward + causal patching feedback) and cap Super Weight extraction via adaptive z-score/top-k sharpness filtering (max 24 weights) to prevent 148-193 super-weight explosions.
- In 01c_causal_patching, trigger an automatic fallback sweep with lowered recovery delta threshold whenever causal_critical_count == 0 so localization_causal_alignment is never null.
- Implement new registered plugins for recon_err_knapsack (HYP-QUANT-2026-011), fisher_diag_knapsack (HYP-QUANT-2026-009), mse_weight_clip (HYP-WEIGHT-2026-001), and spectral_trap_dampening (HYP-WEIGHT-2026-002) in the quant_solver/layer_selector/weight_transform registries.
- Hard-disable hadamard_rotation in the weight_transform plugin selector until post-rotation AWQ group scale alignment is fixed and covered by unit tests.
- Fix 05_surgical_quant to compute and log estimated_vram_gb and est_bpw from tensor metadata before uploading to cloudflare_r2 so R2 runs do not emit estimated_vram_gb=0.0.
- Record skill_localizer and merge_operator metadata consistently in ledger rows so technique_usage_matrix accurately tracks wanda_forward, backward_atp, dare_ties, and subspace_projected_ties.

### Policies & Declarative Config (`config/foundry.yaml`)
- Require an FP16 baseline canary_pass_rate >= 0.25 gate before running multi-iteration surgical quantization so intermediate pretraining checkpoints like TinyLlama-50K are skipped cleanly.
- Cap pure keep_8bit layer expansion retries at 2 iterations when KL reduction per added layer is < 0.005, and pivot iteration 3 to mse_weight_clip or recon_err_knapsack instead of exhausting 5 iterations near est_bpw=5.00.
- Mandate A/B scheduling of dare_ties and subspace_projected_ties whenever ties abort rate exceeds 50% on a model family.
- Prioritize Llama-family and newly onboarded families (gemma2, smollm, phi3) in the quant queue to close the 56-vs-2 run imbalance between qwen2 and llama.

### Priority Model Families to Discover Next
`qwen2`, `llama`, `gemma2`, `smollm`, `phi3`
