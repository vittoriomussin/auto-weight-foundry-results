# Causally Critical Circuit Layers 16 and 23 in Quantization

- **Experiment ID:** `hyp-quant-2026-001_qwen__qwen2.5-0.5b-i_control_iter2`
- **Recorded At (UTC):** `2026-12-22T23:03:03.137704+00:00`

## Summary
Causal patching and localization indicate that layers 16 and 23 are critical for instruction following, reasoning, and tool calling. Protecting these layers in 8-bit prevents severe logit deviation.

## Affected Layers
- `model.layers.16`
- `model.layers.23`

## Spectral / Causal Evidence
High sensitivity and high recovery scores during causal patching.

## Recommended Mitigation
Include layers 16 and 23 in keep_8bit_layers.
