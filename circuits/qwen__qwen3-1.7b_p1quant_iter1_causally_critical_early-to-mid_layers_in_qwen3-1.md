# Causally Critical Early-to-Mid Layers in Qwen3-1.7B

- **Experiment ID:** `qwen__qwen3-1.7b_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-27T17:32:54.319702+00:00`

## Summary
Causal patching and spectral audit identified layers 0, 18, and 22 as critical circuits for structured JSON tool-calling and multilingual stability, exhibiting high correlation sensitivity under 4-bit compression.

## Affected Layers
- `model.layers.0`
- `model.layers.18`
- `model.layers.22`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.3 and correlation trap spikes detected across early attention query/key projections.

## Recommended Mitigation
Protect attention projections and MLP down-projections in layers 0, 18, and 22 with 8-bit precision.
