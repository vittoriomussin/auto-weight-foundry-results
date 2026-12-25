# Initial Quantization KL Divergence Exceedance

- **Experiment ID:** `qwen__qwen2.5-coder-0.5b_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-23T16:54:47.438570+00:00`

## Summary
Iteration 1 achieved low VRAM and valid JSON/canary retention rates, but kl_divergence_vs_fp16 (0.2591) exceeded the 0.08 ceiling due to unshielded high-stable-rank MLP layers.

## Affected Layers
- `model.layers.0.mlp.up_proj`
- `model.layers.1.mlp.up_proj`
- `model.layers.3.mlp.up_proj`
- `model.layers.4.mlp.up_proj`

## Spectral / Causal Evidence
High stable rank MLP up-projections suffer from information loss during AWQ W4A16 quantization.

## Recommended Mitigation
Protect additional high stable rank layers in keep_8bit_layers and apply outlier_smooth.
