# Causally Critical Circuit Layers 0 and 22

- **Experiment ID:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-26T23:40:41.225239+00:00`

## Summary
Causal patching reveals that layers 0 and 22 are critically responsible for routing coding, instruction following, and structured JSON tool-calling capabilities. Protecting their gate, up, and down projections in 8-bit prevents quantization collapse in these circuits.

## Affected Layers
- `model.layers.0`
- `model.layers.22`

## Spectral / Causal Evidence
High recovery score and logit difference shifts during patching in layers 0 and 22.

## Recommended Mitigation
Add all projections of layers 0 and 22 to keep_8bit_layers.
