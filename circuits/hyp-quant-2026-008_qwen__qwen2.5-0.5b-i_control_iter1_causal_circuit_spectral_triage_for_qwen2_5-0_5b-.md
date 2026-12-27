# Causal Circuit & Spectral Triage for Qwen2.5-0.5B-Instruct Quantization

- **Experiment ID:** `hyp-quant-2026-008_qwen__qwen2.5-0.5b-i_control_iter1`
- **Recorded At (UTC):** `2026-12-27T12:46:50.115898+00:00`

## Summary
Identified critical causal layers at model.layers.0, 16, and 23 alongside alpha < 2.3 correlation trap projections causing KL divergence and JSON formatting regression.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`
- `model.layers.5.mlp.up_proj`
- `model.layers.8.self_attn.q_proj`

## Spectral / Causal Evidence
31.55% of layers exhibit alpha < 2.0/2.3 indicating high sensitivity to 4-bit uniform quantization error.

## Recommended Mitigation
Retain sensitive attention projections and high stable rank MLP up_projs in 8-bit precision.
