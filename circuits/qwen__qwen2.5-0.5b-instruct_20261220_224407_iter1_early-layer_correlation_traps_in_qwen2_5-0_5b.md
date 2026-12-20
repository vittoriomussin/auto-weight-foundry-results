# Early-layer Correlation Traps in Qwen2.5-0.5B

- **Experiment ID:** `qwen__qwen2.5-0.5b-instruct_20261220_224407_iter1`
- **Recorded At (UTC):** `2026-12-20T22:51:06.780466+00:00`

## Summary
Layers 0 through 10 exhibit severe alpha < 2.0 power-law exponents, correlating with rigid memorization and severe structured output degradation under naive 4-bit AWQ quantization.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.2.self_attn.q_proj`
- `model.layers.3.self_attn.q_proj`
- `model.layers.4.self_attn.q_proj`
- `model.layers.5.self_attn.q_proj`
- `model.layers.6.self_attn.q_proj`
- `model.layers.7.self_attn.q_proj`
- `model.layers.8.self_attn.q_proj`
- `model.layers.9.self_attn.q_proj`

## Spectral / Causal Evidence
Power-law alpha < 2.0 combined with high stable rank in early attention projections.

## Recommended Mitigation
Include affected projection layers in keep_8bit_layers during AWQ quantization.
