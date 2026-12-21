# Top Super-Weight MLP Gates in Upper Layers

- **Experiment ID:** `qwen__qwen3-0.6b_p1quant_iter3`
- **Recorded At (UTC):** `2026-12-21T12:27:16.389973+00:00`

## Summary
Outlier analysis via wanda_forward reveals extreme activation amplitudes in model.layers.27.mlp.up_proj and gate_proj, acting as critical bottlenecks for structured tool-calling and JSON compliance.

## Affected Layers
- `model.layers.27.mlp.up_proj`
- `model.layers.27.mlp.gate_proj`
- `model.layers.26.mlp.gate_proj`
- `model.layers.16.self_attn.k_proj`

## Spectral / Causal Evidence
Outlier sigma values exceed 32.0 in top MLP gate/up projections.

## Recommended Mitigation
Protect these specific layers in keep_8bit_layers during AWQ quantization.
