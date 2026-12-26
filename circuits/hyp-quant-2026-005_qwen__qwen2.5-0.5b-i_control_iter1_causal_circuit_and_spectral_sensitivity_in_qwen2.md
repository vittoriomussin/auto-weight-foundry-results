# Causal Circuit and Spectral Sensitivity in Qwen2.5-0.5B Quantization

- **Experiment ID:** `hyp-quant-2026-005_qwen__qwen2.5-0.5b-i_control_iter1`
- **Recorded At (UTC):** `2026-12-25T17:59:39.338567+00:00`

## Summary
Layers 0, 16, and 23 show high causal importance for instruction following and structured JSON/tool tasks, while early layers exhibit low alpha (<2.0) correlation traps requiring 8-bit precision preservation.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`

## Spectral / Causal Evidence
Spike spettrali anomali e alfa < 2.0 concentrati nei layer iniziali di self-attention.

## Recommended Mitigation
Proteggere con keep_8bit_layers le proiezioni q_proj, k_proj e o_proj nei layer critici identificati da causal tracing e sensitivity analysis.
