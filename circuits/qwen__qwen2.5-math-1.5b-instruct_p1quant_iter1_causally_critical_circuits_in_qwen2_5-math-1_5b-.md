# Causally Critical Circuits in Qwen2.5-Math-1.5B-Instruct Quantization

- **Experiment ID:** `qwen__qwen2.5-math-1.5b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-26T23:06:23.575972+00:00`

## Summary
Activation patching reveals that layers 0 and 22 act as critical hubs for coding and structured tool execution. Quantizing these layers aggressively in 4-bit leads to high KL drift.

## Affected Layers
- `model.layers.0`
- `model.layers.22`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 and high stable rank in early and middle mlp/attention projections.

## Recommended Mitigation
Protect entire block projections for layers 0 and 22 in 8-bit precision.
