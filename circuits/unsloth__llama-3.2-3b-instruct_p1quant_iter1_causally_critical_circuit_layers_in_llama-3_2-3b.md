# Causally Critical Circuit Layers in Llama-3.2-3B-Instruct

- **Experiment ID:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-27T09:59:16.082278+00:00`

## Summary
Causal patching identifies layers 14, 18, and 27 as critical circuits responsible for instruction following, factual knowledge, and JSON structured tool calling recovery.

## Affected Layers
- `model.layers.14`
- `model.layers.18`
- `model.layers.27`

## Spectral / Causal Evidence
High outlier sigma and significant logit recovery during causal patching.

## Recommended Mitigation
Protect attention projections and down projections in layers 14, 18, and 27 within keep_8bit_layers.
