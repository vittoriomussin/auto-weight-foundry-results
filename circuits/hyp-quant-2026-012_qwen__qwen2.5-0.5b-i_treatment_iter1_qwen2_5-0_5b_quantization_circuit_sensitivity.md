# Qwen2.5-0.5B Quantization Circuit Sensitivity

- **Experiment ID:** `hyp-quant-2026-012_qwen__qwen2.5-0.5b-i_treatment_iter1`
- **Recorded At (UTC):** `2026-12-27T19:35:02.863926+00:00`

## Summary
High KL divergence and JSON parsing errors identified under standard GGUF Q4_K_M quantization. Protection expanded to include critical attention and MLP projection layers corresponding to layers 0, 16, and 23.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.16.self_attn.q_proj`
- `model.layers.23.self_attn.o_proj`

## Spectral / Causal Evidence
Alpha power-law exponents show severe correlation traps in early attention projections combined with high stable rank in mlp up/down projections.

## Recommended Mitigation
Retain 8-bit precision on identified high-sensitivity and causally critical layers during GGUF quantization.
