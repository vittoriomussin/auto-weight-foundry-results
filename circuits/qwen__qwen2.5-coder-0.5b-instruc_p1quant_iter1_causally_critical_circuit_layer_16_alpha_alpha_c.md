# Causally Critical Circuit Layer 16 & Alpha Alpha Correlation Traps

- **Experiment ID:** `qwen__qwen2.5-coder-0.5b-instruc_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-23T02:00:41.285671+00:00`

## Summary
Causal patching identified model.layers.16 and model.layers.0 as highly critical circuits affecting coding and JSON tool calling accuracy. Expanding protection to layer 16 components.

## Affected Layers
- `model.layers.16.self_attn.q_proj`
- `model.layers.16.self_attn.k_proj`
- `model.layers.16.self_attn.v_proj`
- `model.layers.16.self_attn.o_proj`

## Spectral / Causal Evidence
Alpha values < 2.3 and high causal recovery scores on layer 16.

## Recommended Mitigation
Keep layer 16 in 8-bit precision and enable outlier_smooth.
