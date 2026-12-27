# Causally Critical Circuit Layers 0, 24, 35 in Qwen2.5-3B-Instruct Quantization

- **Experiment ID:** `qwen__qwen2.5-3b-instruct_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-27T08:14:33.756656+00:00`

## Summary
Causal patching and spectral analysis indicate that layers 0, 24, and 35 harbour major skill circuits (coding, structured json tools, instruction following) whose precision degradation drives KL divergence spikes.

## Affected Layers
- `model.layers.0`
- `model.layers.24`
- `model.layers.35`

## Spectral / Causal Evidence
Power-law exponent alpha < 2.3 and high stable-rank MLP up_proj / gate_proj layers.

## Recommended Mitigation
Protect these layers in 8-bit precision during AWQ quantization to preserve logit fidelity.
