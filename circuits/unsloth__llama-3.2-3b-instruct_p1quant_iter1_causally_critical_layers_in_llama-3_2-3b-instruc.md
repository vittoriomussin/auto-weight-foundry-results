# Causally Critical Layers in Llama-3.2-3B-Instruct Quantization

- **Experiment ID:** `unsloth__llama-3.2-3b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-27T18:50:39.911744+00:00`

## Summary
Causal patching identified layers 14, 18, and 27 as critical circuits responsible for factual knowledge retrieval and instruction following maintenance. Protecting their down_proj and o_proj modules prevents KL divergence regression during AWQ 4-bit compression.

## Affected Layers
- `model.layers.14`
- `model.layers.18`
- `model.layers.27`

## Spectral / Causal Evidence
Layers 14, 18, and 27 show high logit recovery and significant drop in fidelity under 4-bit quantization without 8-bit retention.

## Recommended Mitigation
Add down_proj and o_proj layers for layers 14, 18, and 27 into keep_8bit_layers.
