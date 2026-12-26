# Causal Circuit Refinement for Structured JSON and Reasoning in Qwen2.5-0.5B

- **Experiment ID:** `hyp-quant-2026-005_qwen__qwen2.5-0.5b-i_treatment_iter3`
- **Recorded At (UTC):** `2026-12-26T18:38:50.988630+00:00`

## Summary
Layers 0, 16, and 23 form the primary causal backbone for structured JSON tool calling and multi-step reasoning. Expanding 8-bit precision protection to these layers' key/value/down projections addresses residual KL divergence drift.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`
- `model.layers.14`
- `model.layers.17`

## Spectral / Causal Evidence
Power-law alpha exponents show critical correlation traps and high stable rank in early and late self-attention/MLP projection blocks.

## Recommended Mitigation
Keep 8-bit precision on attention projections (q, k, v, o) and mlp projections (up, down) for layers 0, 16, 23, 12, 14, 17 during GGUF Q4_K_M quantization.
