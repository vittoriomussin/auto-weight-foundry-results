# Early Attention Projection Correlation Traps

- **Experiment ID:** `tinyllama__tinyllama-1.1b-chat-v_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-21T12:50:47.111217+00:00`

## Summary
Layers 0-7 self_attn query, key, and output projections exhibit extreme alpha compression (< 2.0), causing severe degradation in json parsing and downstream canary tasks under naive 4-bit quantization.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.k_proj`
- `model.layers.1.self_attn.o_proj`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 indicating rigid memorization and heavy quantization sensitivity.

## Recommended Mitigation
Enforce 8-bit precision on all correlation-trap layers in early self-attention blocks.
