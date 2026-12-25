# Merged Model Spectral & Causal Protection

- **Experiment ID:** `p2merge_qwen2_20261225_110712_iter1`
- **Recorded At (UTC):** `2026-12-25T11:18:02.137143+00:00`

## Summary
Merged model inherits robust heavy-tailed self-regularization with alpha values well-aligned in the 2.0-6.0 range. Critical layers identified via spectral sensitivity and causal patching are protected under 8-bit precision for subsequent AWQ compression.

## Affected Layers
- `model.layers.27.self_attn.q_proj`
- `model.layers.27.mlp.down_proj`

## Spectral / Causal Evidence
Mean post-merge alpha is 2.83, maintaining healthy structural scaling.

## Recommended Mitigation
Protect layers with alpha < 2.3 and top super-weights in keep_8bit_layers during AWQ_W4A16 quantization.
