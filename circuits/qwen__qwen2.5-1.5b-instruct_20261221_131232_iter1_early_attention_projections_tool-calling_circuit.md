# Early Attention Projections & Tool-Calling Circuit Vulnerability

- **Experiment ID:** `qwen__qwen2.5-1.5b-instruct_20261221_131232_iter1`
- **Recorded At (UTC):** `2026-12-21T13:45:13.291145+00:00`

## Summary
Causal patching and alpha spectral analysis reveal that early self-attention q_proj/k_proj/o_proj layers (layers 0-10) exhibit high sensitivity and correlation trap characteristics, leading to schema compliance failures in tool-calling and structured JSON.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.k_proj`
- `model.layers.1.self_attn.o_proj`
- `model.layers.10.self_attn.o_proj`
- `model.layers.11.self_attn.o_proj`

## Spectral / Causal Evidence
Alpha values < 2.0 and high recovery score anomalies during causal tracing.

## Recommended Mitigation
Protect these layers using keep_8bit_layers during AWQ quantization.
