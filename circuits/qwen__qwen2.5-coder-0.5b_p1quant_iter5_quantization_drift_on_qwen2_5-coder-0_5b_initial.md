# Quantization Drift on Qwen2.5-Coder-0.5B Initial Layers

- **Experiment ID:** `qwen__qwen2.5-coder-0.5b_p1quant_iter5`
- **Recorded At (UTC):** `2026-12-23T18:08:02.445049+00:00`

## Summary
Deep precision retention on layers 0, 16, and 23 successfully improved KL divergence from 0.259 down to 0.0925 across 5 iterations, but fell just short of the 0.08 strict target due to residual activation scale discrepancies.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`

## Spectral / Causal Evidence
Power-law alpha values remain clustered around 2.70, indicating heavy-tailed distribution where standard AWQ 4-bit simulation introduces non-negligible logit divergence.

## Recommended Mitigation
Switch to GGUF per-tensor mixed precision (e.g. Q4_K_M with Q6_K/Q8_0 on critical self-attn and MLP projections) for future runs on 0.5B models.
