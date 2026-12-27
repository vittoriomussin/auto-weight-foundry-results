# Causally Critical Circuit Layers in Qwen2.5-3B-Instruct Quantization

- **Experiment ID:** `qwen__qwen2.5-3b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-27T08:09:06.036416+00:00`

## Summary
Causal patching identified layers 0, 24, and 35 as crucial nodes for logit recovery, while spectral alpha analysis highlights low alpha correlation traps in early attention and MLP projections.

## Affected Layers
- `model.layers.0`
- `model.layers.24`
- `model.layers.35`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 in early attention projections and high super-weight outlier sigma in final MLP layers.

## Recommended Mitigation
Protect down_proj and o_proj layers in critical circuits within keep_8bit_layers.
