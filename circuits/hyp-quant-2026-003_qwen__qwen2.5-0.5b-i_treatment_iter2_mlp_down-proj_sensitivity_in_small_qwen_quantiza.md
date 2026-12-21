# MLP Down-Proj Sensitivity in Small Qwen Quantization

- **Experiment ID:** `hyp-quant-2026-003_qwen__qwen2.5-0.5b-i_treatment_iter2`
- **Recorded At (UTC):** `2026-12-21T06:19:34.872846+00:00`

## Summary
Quantizing Qwen2.5-0.5B-Instruct causes massive logit drift and zero-pass canary rates unless down_proj and attention output projections are jointly protected.

## Affected Layers
- `model.layers.0.mlp.down_proj`
- `model.layers.5.mlp.down_proj`
- `model.layers.10.mlp.down_proj`

## Spectral / Causal Evidence
KL divergence remains stubbornly high (~4.98) with attention-only protection, indicating significant representation collapse in MLP blocks.

## Recommended Mitigation
Protect corresponding down_proj layers in keep_8bit_layers alongside attention projections.
