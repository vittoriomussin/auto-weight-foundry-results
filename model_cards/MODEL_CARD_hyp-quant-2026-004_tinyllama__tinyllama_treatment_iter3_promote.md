# Model Card — `hyp-quant-2026-004_tinyllama__tinyllama_treatment_iter3_promote`

> Generated automatically by **Auto-Weight-Foundry** (`publish_promoted.yml`) on `2026-12-27T10:53:52.398046+00:00`.

## 1. Experiment Lineage
- **Experiment ID:** `hyp-quant-2026-004_tinyllama__tinyllama_treatment_iter3_promote`
- **Iteration:** `3 / 5`
- **Parent Experiment:** `hyp-quant-2026-004_tinyllama__tinyllama_treatment_iter3`
- **Execution Mode:** `self_hosted`
- **Base Model:** `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
- **Stored Weights URI:** `r2://auto-weight-foundry/quantized/hyp-quant-2026-004_tinyllama__tinyllama_treatment_iter3/`
- **Candidate Models:**
- `TinyLlama/TinyLlama-1.1B-Chat-v1.0`

## 2. Evolutionary Merge & Task-Vector Orthogonality
- **Merge Method:** `ties`
- **Default Density:** `0.5`
- **Granular Merge Slices:** `0`
- _Orthogonality analysis not attached._

## 3. Spectral Interpretability Audit (WeightWatcher HTSR / RMT)
- **Mean Alpha (HTSR):** `2.4943` (median `2.5346`)
- **Layers with `alpha > 6.0`:** `0.00%`
- **Layers with `alpha < 2.0` (Anti-grokking/Traps):** `31.17%`
- **Correlation Traps Detected:** `48`

## 4. Surgical Mixed-Precision Quantization
- **Quantization Method:** `AWQ_W4A16`
- **Target Hardware Budget:** `<= 16.0 GB VRAM` (24 GB GPU + 128 GB RAM target)
- **Protected High-Precision Layers (`keep_8bit_layers` + `lm_head`):**
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.k_proj`
- `model.layers.1.self_attn.o_proj`
- `model.layers.2.self_attn.q_proj`
- `model.layers.2.self_attn.k_proj`
- `model.layers.2.self_attn.o_proj`
- `model.layers.3.self_attn.q_proj`
- `model.layers.3.self_attn.k_proj`
- `model.layers.3.self_attn.o_proj`
- `model.layers.4.self_attn.q_proj`
- `model.layers.4.self_attn.o_proj`
- `model.layers.5.self_attn.q_proj`
- `model.layers.5.self_attn.o_proj`
- `model.layers.6.self_attn.q_proj`
- `model.layers.6.self_attn.k_proj`
- `model.layers.6.self_attn.o_proj`
- `model.layers.7.self_attn.q_proj`
- `model.layers.7.self_attn.k_proj`
- `model.layers.7.self_attn.o_proj`
- `model.layers.8.self_attn.q_proj`
- `model.layers.8.self_attn.o_proj`
- `model.layers.9.self_attn.q_proj`
- `model.layers.4.mlp.up_proj`
- `model.layers.20.mlp.down_proj`
- `model.layers.6.mlp.up_proj`
- `model.layers.5.mlp.up_proj`
- `model.layers.9.mlp.up_proj`
- `model.layers.10.mlp.up_proj`
- `model.layers.19.mlp.down_proj`
- `model.layers.3.mlp.up_proj`
- `model.layers.12.mlp.up_proj`
- `model.layers.11.mlp.up_proj`
- `model.layers.4.self_attn.k_proj`
- `model.layers.5.self_attn.k_proj`
- `model.layers.8.self_attn.k_proj`
- `model.layers.9.self_attn.k_proj`
- `model.layers.9.self_attn.o_proj`
- `model.layers.13.mlp.up_proj`
- `model.layers.8.mlp.up_proj`
- `model.layers.2.mlp.up_proj`
- `model.layers.18.mlp.down_proj`
- `model.layers.7.mlp.up_proj`
- `model.layers.1.mlp.up_proj`
- `model.layers.17.mlp.down_proj`
- `model.layers.18.mlp.up_proj`
- `model.layers.17.mlp.up_proj`
- `model.layers.14.mlp.up_proj`
- `model.layers.18.self_attn.k_proj`
- `model.layers.19.self_attn.k_proj`
- `model.layers.15.mlp.down_proj`
- `model.layers.10.mlp.down_proj`
- `model.layers.16.mlp.down_proj`
- `model.layers.10.self_attn.o_proj`
- `model.layers.19.self_attn.o_proj`
- `model.layers.15.self_attn.o_proj`
- `model.layers.11.self_attn.o_proj`
- `model.layers.11.self_attn.k_proj`
- `model.layers.10.self_attn.k_proj`
- `model.layers.21.mlp.down_proj`
- `model.layers.4.mlp.down_proj`
- `model.layers.2.mlp.down_proj`
- `model.layers.1.mlp.down_proj`
- `model.layers.5.mlp.down_proj`
- `model.layers.7.mlp.down_proj`

## 5. Fast Evaluation Telemetry
- **KL Divergence vs FP16:** `0.06177`
- **Canary Pass Rate:** `50.00%` (FP16 baseline `25.00%`, retention `100.0%`)
- **JSON Schema Compliance:** `80.00%` (FP16 baseline `20.00%`, retention `100.0%`)
- **Throughput:** `33.99 tok/s`
- **Peak VRAM:** `2.09 GB` (measured on CUDA)

## 6. Full Benchmark Suite (`lm_eval` — `lm_eval_full`)
- **Evaluated Checkpoint:** `quantized_models/hyp-quant-2026-004_tinyllama__tinyllama_treatment_iter3_promote`

| Benchmark | Score |
| --- | ---: |
| `gsm8k` | `0.0000` |
| `ifeval` | `0.0000` |
| `mmlu` | `0.2105` |

## 7. Notes & Governance
- **Supervisor Notes:** Model successfully promotes after passing all quality gates at iteration 3.
- **Reproducibility:** Full experiment YAML, sensitivity map, orthogonality report, and supervisor decision trace are archived in the repository.
