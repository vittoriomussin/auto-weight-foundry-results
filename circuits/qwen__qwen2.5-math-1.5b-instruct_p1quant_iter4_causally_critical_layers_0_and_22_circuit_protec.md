# Causally Critical Layers 0 and 22 Circuit Protection

- **Experiment ID:** `qwen__qwen2.5-math-1.5b-instruct_p1quant_iter4`
- **Recorded At (UTC):** `2026-12-26T23:19:48.330623+00:00`

## Summary
Causal patching identifies layers 0 and 22 as critical circuit nodes for structured json and coding tasks, exhibiting high alpha sensitivity and correlation trap characteristics.

## Affected Layers
- `model.layers.0`
- `model.layers.22`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 and high stable rank in early and deep layers.

## Recommended Mitigation
Protect attention and MLP projections in layers 0 and 22 under 8-bit precision.
