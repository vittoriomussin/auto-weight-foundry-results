# Causal Circuit and Alpha Sensitivity in Qwen2.5-0.5B Quantization

- **Experiment ID:** `hyp-quant-2026-004_qwen__qwen2.5-0.5b-i_treatment_iter1`
- **Recorded At (UTC):** `2026-12-22T20:14:33.235356+00:00`

## Summary
Low alpha layers and causal tracing identify model.layers.0, model.layers.16, and model.layers.23 as critical circuits driving logic and tool-calling failures under 4-bit compression.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.3 concentrated in early self-attention projections and super weights.

## Recommended Mitigation
Protect these critical layers in 8-bit precision and apply outlier smoothing.
