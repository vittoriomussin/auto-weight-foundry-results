# Causally Critical Circuit in Layer 22 and Layer 0

- **Experiment ID:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-26T23:36:17.186909+00:00`

## Summary
Causal patching reveals layer 22 and layer 0 as critical circuits impacting coding and structured JSON generation. Expanding 8-bit protection to these layers is expected to recover KL divergence.

## Affected Layers
- `model.layers.0`
- `model.layers.22`

## Spectral / Causal Evidence
Activation patching recovery scores highlight layer 22 and layer 0 with high logit diff recovery.

## Recommended Mitigation
Protect attention and MLP projections in layers 0 and 22 within keep_8bit_layers.
