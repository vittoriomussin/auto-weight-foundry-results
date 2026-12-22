# Causal Criticality of Layer 27 in Qwen2.5-1.5B Quantization

- **Experiment ID:** `qwen__qwen2.5-1.5b_p1quant_iter3`
- **Recorded At (UTC):** `2026-12-22T07:19:36.243452+00:00`

## Summary
Causal tracing reveals model.layers.27 as the primary bottleneck for logit recovery and task preservation across reasoning and json generation skills.

## Affected Layers
- `model.layers.27`

## Spectral / Causal Evidence
Layer 27 exhibits extreme sensitivity and high stable rank in residual stream aggregation.

## Recommended Mitigation
Protect all projection sublayers in layer 27 in 8-bit precision during AWQ quantization.
