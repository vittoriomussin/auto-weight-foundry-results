# Correlation Traps in Early Attention Layers

- **Experiment ID:** `p2merge_qwen2_20261221_102025_iter2`
- **Recorded At (UTC):** `2026-12-21T10:33:23.858635+00:00`

## Summary
Over 31.5% of layers exhibit alpha < 2.0, primarily concentrated in early self-attention q_proj, k_proj, and o_proj layers, indicating rigid memorization and severe correlation traps.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.o_proj`
- `model.layers.2.self_attn.q_proj`
- `model.layers.2.self_attn.o_proj`
- `model.layers.3.self_attn.q_proj`
- `model.layers.3.self_attn.o_proj`

## Spectral / Causal Evidence
Power-law exponent alpha falls below 2.0 (mean alpha 2.74, 31.55% lt 2.0), pointing to over-correlation and anomalous spectral spikes.

## Recommended Mitigation
Apply strict ties merging with density <= 0.3 and protect these suspect layers during subsequent quantization.
