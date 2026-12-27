# Causal Circuit & High-Alpha Quantization Sensitivity in Qwen2.5-0.5B

- **Experiment ID:** `hyp-quant-2026-006_qwen__qwen2.5-0.5b-i_control_iter4`
- **Recorded At (UTC):** `2026-12-27T07:11:19.759001+00:00`

## Summary
Analysis across iterations and causal patching reveals that layers 0, 16, and 23 as well as early attention projections and high stable-rank MLP up/down projections carry disproportionate weight sensitivity. Dropping protection on these layers causes sharp KL divergence spikes (up to 0.76).

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.16.self_attn.o_proj`
- `model.layers.23.self_attn.o_proj`
- `model.layers.22.mlp.down_proj`

## Spectral / Causal Evidence
Power-law alpha < 2.3 and high stable rank in initial and critical circuit layers.

## Recommended Mitigation
Enforce mandatory 8-bit precision on all identified critical layers and high stable-rank projections during AWQ quantization.
