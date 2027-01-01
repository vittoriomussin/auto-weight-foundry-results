# Causally Critical Circuit Layers in Qwen3-1.7B-Base

- **Experiment ID:** `qwen__qwen3-1.7b-base_p1quant_iter1`
- **Recorded At (UTC):** `2027-01-01T13:10:26.604836+00:00`

## Summary
Activation patching identified layers 0, 18, and 22 as causally critical for structured JSON and instruction following recovery.

## Affected Layers
- `model.layers.0`
- `model.layers.18`
- `model.layers.22`

## Spectral / Causal Evidence
Low alpha (< 2.3) and high causal patch logit recovery scores in early and deep residual streams.

## Recommended Mitigation
Protect attention projections and MLP down_projs in layers 0, 18, and 22 with 8-bit precision.
