# Early-Layer Correlation Traps in Qwen2.5-0.5B Merge

- **Experiment ID:** `p2merge_qwen2_20261221_083729_iter2`
- **Recorded At (UTC):** `2026-12-21T10:04:51.957734+00:00`

## Summary
Over 31.55% of layers exhibit alpha < 2.0 (correlation traps), concentrated heavily in early self-attention projections (layers 0-9 q_proj, k_proj, o_proj), leading to degradation in structured JSON and canary tasks.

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

## Spectral / Causal Evidence
Power-law exponent alpha < 2.0 across 31.55% of inspected layers, indicating rigid memorization and spike anomalies.

## Recommended Mitigation
Apply ties merging with density <= 0.3 and protect these layers during subsequent quantization.
