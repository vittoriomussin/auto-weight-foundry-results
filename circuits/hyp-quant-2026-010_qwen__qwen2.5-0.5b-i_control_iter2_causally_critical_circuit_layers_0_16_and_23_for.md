# Causally Critical Circuit Layers 0, 16, and 23 for Structured JSON & Reasoning

- **Experiment ID:** `hyp-quant-2026-010_qwen__qwen2.5-0.5b-i_control_iter2`
- **Recorded At (UTC):** `2026-12-27T17:27:34.305125+00:00`

## Summary
Activation patching identifies layers 0, 16, and 23 as critical for instruction following and structured JSON tasks. Protecting these layers in 8-bit prevents severe logit divergence during GGUF quantization.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`

## Spectral / Causal Evidence
Layers exhibit high causal recovery scores and localized anomaly spikes in alpha and stable rank.

## Recommended Mitigation
Add all projections of layers 0, 16, and 23 to keep_8bit_layers during aggressive 4-bit quantization.
