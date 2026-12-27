# Quantization Divergence Circuit in Llama-3.2-3B-Instruct Iteration 5

- **Experiment ID:** `unsloth__llama-3.2-3b-instruct_p1quant_iter5`
- **Recorded At (UTC):** `2026-12-27T10:21:34.172302+00:00`

## Summary
Persistent KL divergence elevation (approx 0.17) under AWQ 4-bit quantization despite exhaustive monotonic protection of up to 90 critical layers. Causal patching highlights layers 14, 18, and 27 as critical circuits.

## Affected Layers
- `model.layers.14`
- `model.layers.18`
- `model.layers.27`

## Spectral / Causal Evidence
Heavy-tailed self-regularization alpha values indicate high correlation sensitivity in early attention projections and late MLP layers.

## Recommended Mitigation
Switch quantization method or increase precision for attention projection blocks beyond 4-bit when KL divergence remains above threshold.
