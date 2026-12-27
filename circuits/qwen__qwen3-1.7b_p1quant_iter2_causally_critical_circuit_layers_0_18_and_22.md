# Causally Critical Circuit Layers 0, 18, and 22

- **Experiment ID:** `qwen__qwen3-1.7b_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-27T17:42:25.395603+00:00`

## Summary
Activation patching identifies layers 0, 18, and 22 as crucial circuit bottlenecks for structured JSON tools, coding, and multilingual reasoning tasks.

## Affected Layers
- `model.layers.0`
- `model.layers.18`
- `model.layers.22`

## Spectral / Causal Evidence
Low alpha and high stable rank in initial and intermediate layers correlate with severe logit degradation under 4-bit uniform quantization.

## Recommended Mitigation
Protect attention and MLP projections in layers 0, 18, and 22 using 8-bit precision.
