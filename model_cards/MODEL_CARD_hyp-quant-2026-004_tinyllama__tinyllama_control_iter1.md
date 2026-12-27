# Model Card — `hyp-quant-2026-004_tinyllama__tinyllama_control_iter1`

> Generated automatically by **Auto-Weight-Foundry** (`publish_promoted.yml`) on `2026-12-27T10:37:34.837757+00:00`.

## 1. Experiment Lineage
- **Experiment ID:** `hyp-quant-2026-004_tinyllama__tinyllama_control_iter1`
- **Iteration:** `1 / 5`
- **Parent Experiment:** `None`
- **Execution Mode:** `self_hosted`
- **Base Model:** `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
- **Stored Weights URI:** `r2://auto-weight-foundry/quantized/hyp-quant-2026-004_tinyllama__tinyllama_control_iter1/`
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
- `lm_head` (default)

## 5. Fast Evaluation Telemetry
- **KL Divergence vs FP16:** `0.05789`
- **Canary Pass Rate:** `25.00%` (FP16 baseline `25.00%`, retention `100.0%`)
- **JSON Schema Compliance:** `40.00%` (FP16 baseline `20.00%`, retention `100.0%`)
- **Throughput:** `35.74 tok/s`
- **Peak VRAM:** `2.09 GB` (measured on CUDA)

## 6. Full Benchmark Suite (`lm_eval` — `lm_eval_full`)
- **Evaluated Checkpoint:** `quantized_models/hyp-quant-2026-004_tinyllama__tinyllama_control_iter1`

| Benchmark | Score |
| --- | ---: |
| `gsm8k` | `0.0000` |
| `ifeval` | `0.0000` |
| `mmlu` | `0.2281` |

## 7. Notes & Governance
- **Supervisor Notes:** Model successfully meets all quantization quality and VRAM budgets on iteration 1 and is promoted.
- **Reproducibility:** Full experiment YAML, sensitivity map, orthogonality report, and supervisor decision trace are archived in the repository.
