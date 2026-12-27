# Causally Critical Circuit & Spectral Anomaly Protection

- **Experiment ID:** `hyp-quant-2026-010_qwen__qwen2.5-0.5b-i_control_iter1`
- **Recorded At (UTC):** `2026-12-27T17:18:35.469212+00:00`

## Summary
Layers 0, 16, and 23 along with high stable rank mlp up_proj/down_proj projections and alpha<2.3 layers were identified as critical circuits for structured JSON and logic capabilities under quantization.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.16.self_attn.o_proj`
- `model.layers.23.self_attn.o_proj`

## Spectral / Causal Evidence
Power-law exponent alpha shows significant correlation traps in early layers and high stable rank in mlp up_proj blocks.

## Recommended Mitigation
Protect these layers in 8-bit precision during GGUF quantization to preserve task performance and JSON compliance.
