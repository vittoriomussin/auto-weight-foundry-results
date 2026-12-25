# Causally Critical Circuit in Layers 0, 16, and 22

- **Experiment ID:** `qwen__qwen2.5-coder-0.5b_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-23T17:34:49.720471+00:00`

## Summary
Activation patching identifies layers 0, 16, and 22 as critical nodes driving logit recovery across structured JSON and coding tasks.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.22`

## Spectral / Causal Evidence
Correlation traps and high stable rank outlier activations cluster heavily in these attention and MLP blocks.

## Recommended Mitigation
Protect corresponding up/down and attention projections in 8-bit precision.
