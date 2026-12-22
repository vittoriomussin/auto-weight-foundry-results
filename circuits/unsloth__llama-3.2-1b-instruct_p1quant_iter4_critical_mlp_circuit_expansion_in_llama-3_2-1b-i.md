# Critical MLP Circuit Expansion in Llama-3.2-1B-Instruct

- **Experiment ID:** `unsloth__llama-3.2-1b-instruct_p1quant_iter4`
- **Recorded At (UTC):** `2026-12-22T21:44:19.792711+00:00`

## Summary
Causal patching and stability analysis indicate that layers 7, 3, and 14 MLP projections store critical representations for logical reasoning and instruction following.

## Affected Layers
- `model.layers.3.mlp.up_proj`
- `model.layers.7.mlp.up_proj`
- `model.layers.7.mlp.down_proj`
- `model.layers.14.mlp.up_proj`

## Spectral / Causal Evidence
High stable rank and heavy-tailed coefficients require 8-bit precision retention to prevent logit drift.

## Recommended Mitigation
Protect layers 3, 7, and 14 MLP projections in keep_8bit_layers.
