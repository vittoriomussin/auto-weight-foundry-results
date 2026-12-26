# Quantization KL Divergence Stagnation at Max Iterations

- **Experiment ID:** `hyp-quant-2026-005_qwen__qwen2.5-0.5b-i_control_iter5`
- **Recorded At (UTC):** `2026-12-25T18:13:18.914972+00:00`

## Summary
AWQ 4-bit compression on Qwen2.5-0.5B-Instruct reached maximum iteration 5 while failing to reduce KL divergence below 0.08 (achieved ~0.62). High sensitivity in attention and MLP layers prevented low-distortion 4-bit representation.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.16.self_attn.q_proj`
- `model.layers.23.self_attn.k_proj`

## Spectral / Causal Evidence
Power-law alpha values in early and deep layers indicate severe sensitivity and correlation traps requiring excessive 8-bit fallback.

## Recommended Mitigation
Switch target architecture or apply outlier smoothing / alternative compression pipelines for small models.
