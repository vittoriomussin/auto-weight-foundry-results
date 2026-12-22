# Quantization Resistance in Qwen2.5-0.5B-Instruct Deep Layers

- **Experiment ID:** `hyp-quant-2026-004_qwen__qwen2.5-0.5b-i_treatment_iter3`
- **Recorded At (UTC):** `2026-12-22T20:24:01.387627+00:00`

## Summary
Expanding 8-bit layer protection to 119 layers fails to bring KL divergence below the 0.08 threshold, indicating that weight compression in intermediate attention and MLP blocks introduces persistent logit drift under AWQ W4A16 simulation.

## Affected Layers
- `model.layers.16.self_attn.o_proj`
- `model.layers.23.self_attn.o_proj`
- `model.layers.5.mlp.up_proj`

## Spectral / Causal Evidence
Mean alpha remains around 2.74 with significant correlation traps in early attention projections.

## Recommended Mitigation
Switch quantization backend from simulated AWQ to native Marlin/GGUF or apply selective SVD rank-reduction before quantization.
