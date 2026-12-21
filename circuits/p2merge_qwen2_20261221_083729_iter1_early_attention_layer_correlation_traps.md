# Early Attention Layer Correlation Traps

- **Experiment ID:** `p2merge_qwen2_20261221_083729_iter1`
- **Recorded At (UTC):** `2026-12-21T09:59:53.161670+00:00`

## Summary
Layers 0 through 9 show significant low alpha values (alpha < 2.0) concentrated in self-attention q_proj and o_proj, leading to degradation in structured JSON outputs and specific linguistic morphology checks.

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
Power-law exponent alpha dropped below 2.0 in 31.55% of the network layers, indicating severe memorization and correlation traps.

## Recommended Mitigation
Reduce merge density to 0.45 or lower using dare_ties and prepare to protect these specific layers during subsequent quantization.
