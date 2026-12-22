# Causal Circuits and Super-Weight Localization for Llama-3.2-1B-Instruct

- **Experiment ID:** `unsloth__llama-3.2-1b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-22T21:15:10.031900+00:00`

## Summary
Identified critical causal layers (0, 9, 10, 15) and top MLP super-weights in layers 1 and 15 driving instruction following, factual knowledge, and tool use.

## Affected Layers
- `model.layers.0`
- `model.layers.1.mlp.up_proj`
- `model.layers.9`
- `model.layers.10`
- `model.layers.15`
- `model.layers.15.mlp.up_proj`

## Spectral / Causal Evidence
Causal patching revealed peak recovery in layers 9, 10, and 15 with logit recovery scores exceeding 0.23 and KL recovery up to 1.92.

## Recommended Mitigation
Protect attention projections and MLP up/down projections for layers 0, 1, 9, 10, and 15 under 8-bit precision with outlier smoothing.
