# AWQ 4-bit Quantization Degradation on Early Attention Projections

- **Experiment ID:** `qwen__qwen2.5-1.5b-instruct_20261221_131232_iter2`
- **Recorded At (UTC):** `2026-12-21T15:22:13.037818+00:00`

## Summary
Protecting 25 early attention projections was insufficient to prevent severe divergence in logit distribution and canary pass rate drops under 4-bit AWQ compression for Qwen2.5-1.5B-Instruct.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.k_proj`
- `model.layers.1.self_attn.o_proj`

## Spectral / Causal Evidence
High concentration of correlation trap layers (alpha < 2.0) in early self-attention projections leading to high sensitivity under 4-bit quantization.

## Recommended Mitigation
Increase mixed-precision protection or switch quantization method to GGUF_Q4_K_M with selective 8-bit tensor types.
