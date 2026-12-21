# Early Attention Projection & MLP Up-Projection Sensitivity

- **Experiment ID:** `tinyllama__tinyllama-1.1b-chat-v_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-21T13:02:57.195166+00:00`

## Summary
High correlation-trap concentration in early attention projections and high stable rank in MLP up_projections cause increased KL divergence when quantized under pure 4-bit without selective protection.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.4.mlp.up_proj`
- `model.layers.6.mlp.up_proj`

## Spectral / Causal Evidence
Heavy-tailed alpha < 2.3 combined with high stable rank in early self-attention and MLP up_projections.

## Recommended Mitigation
Protect these specific layers in 8-bit precision during AWQ_W4A16 quantization.
