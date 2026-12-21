# Early-Layer Correlation Trap Cluster in Qwen2.5-0.5B Merge

- **Experiment ID:** `p2merge_qwen2_20261221_102025_iter3`
- **Recorded At (UTC):** `2026-12-21T10:38:29.511958+00:00`

## Summary
Layers 0 through 9 exhibit severe alpha < 2.0 correlation traps and heavy spectral compression during skill merging.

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
- `model.layers.4.self_attn.q_proj`
- `model.layers.4.self_attn.o_proj`
- `model.layers.5.self_attn.q_proj`
- `model.layers.5.self_attn.o_proj`
- `model.layers.6.self_attn.q_proj`
- `model.layers.6.self_attn.o_proj`
- `model.layers.7.self_attn.q_proj`
- `model.layers.7.self_attn.o_proj`
- `model.layers.8.self_attn.q_proj`
- `model.layers.8.self_attn.o_proj`
- `model.layers.9.self_attn.q_proj`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 across 31.55% of total layers.

## Recommended Mitigation
Apply aggressive pruning (density <= 0.2) via TIES operator on layers 0 to 9.
