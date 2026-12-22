# Causally Critical Circuit Discovery for Italian Morphology & Math

- **Experiment ID:** `qwen__qwen2.5-coder-1.5b-instruc_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-22T22:17:21.742524+00:00`

## Summary
Causal patching identifies layers 0, 2, and 27 as critical circuits responsible for instruction following and structured generation, while skill localization highlights specific attention projections. Protecting these layers in 8-bit prevents precision degradation on complex linguistic and arithmetic tasks.

## Affected Layers
- `model.layers.0.self_attn.k_proj`
- `model.layers.2.self_attn.k_proj`
- `model.layers.27.self_attn.k_proj`
- `model.layers.0.mlp.down_proj`
- `model.layers.2.mlp.down_proj`
- `model.layers.27.mlp.up_proj`

## Spectral / Causal Evidence
Power-law alpha values and causal patching recovery scores indicate high sensitivity in early and final layers.

## Recommended Mitigation
Add these critical layers to keep_8bit_layers to ensure lossless precision retention during AWQ quantization.
