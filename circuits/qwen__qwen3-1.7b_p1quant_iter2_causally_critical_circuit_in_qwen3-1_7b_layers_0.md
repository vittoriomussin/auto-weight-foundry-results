# Causally Critical Circuit in Qwen3-1.7B Layers 0, 18, and 22

- **Experiment ID:** `qwen__qwen3-1.7b_p1quant_iter2`
- **Recorded At (UTC):** `2027-01-01T12:11:12.232934+00:00`

## Summary
Causal patching identifies layers 0, 18, and 22 as crucial circuit bottlenecks for instruction following, tool calling, and coding tasks.

## Affected Layers
- `model.layers.0`
- `model.layers.18`
- `model.layers.22`

## Spectral / Causal Evidence
Layers exhibit high sensitivity and specific logit recovery dynamics under activation patching.

## Recommended Mitigation
Protect attention projections in layers 0, 18, and 22 with 8-bit precision during quantization.
