# Early MLP Down-Proj Sensitivity in AWQ Quantization

- **Experiment ID:** `tinyllama__tinyllama-1.1b-interm_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-21T19:58:16.139111+00:00`

## Summary
High stable rank MLP down_proj layers in lower blocks exhibit sensitivity under AWQ W4A16 compression, contributing to KL divergence drift.

## Affected Layers
- `model.layers.2.mlp.down_proj`
- `model.layers.1.mlp.down_proj`
- `model.layers.7.mlp.down_proj`

## Spectral / Causal Evidence
Alpha < 2.3 and elevated stable rank across layers 1, 2, and 7 down_proj.

## Recommended Mitigation
Protect these layers in keep_8bit_layers list for subsequent quantization iterations.
