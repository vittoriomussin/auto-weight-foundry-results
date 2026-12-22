# Critical Circuit Layer 21 and Early Attention Correlation Traps

- **Experiment ID:** `tinyllama__tinyllama-1.1b-step-5_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-22T12:53:34.008197+00:00`

## Summary
Causal patching and spectral analysis identified layer 21 as a globally critical circuit hub influencing factual and logical reasoning, alongside early attention layers exhibiting low alpha power-law values (< 2.0).

## Affected Layers
- `model.layers.21`
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 in early self-attn projections and high logit recovery in layer 21 causal patching.

## Recommended Mitigation
Protect layer 21 modules and low-alpha attention layers in 8-bit precision during AWQ quantization.
