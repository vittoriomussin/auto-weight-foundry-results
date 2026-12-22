# Severe 4-Bit AWQ Degradation in Qwen2.5-1.5B

- **Experiment ID:** `qwen__qwen2.5-1.5b_p1quant_iter4`
- **Recorded At (UTC):** `2026-12-22T07:29:10.538161+00:00`

## Summary
Quantizing Qwen2.5-1.5B via AWQ_W4A16 heavily degrades structured JSON schema compliance and logit fidelity despite protecting up to 136 layers including critical self_attn and mlp projections.

## Affected Layers
- `model.layers.27`
- `model.layers.15.self_attn.q_proj`
- `model.layers.27.mlp.down_proj`

## Spectral / Causal Evidence
Power-law exponent alpha and correlation traps in early/final layers indicate high sensitivity to 4-bit precision loss.

## Recommended Mitigation
Consider GGUF Q4_K_M or mixed precision with higher layer retention, or switch base model target.
