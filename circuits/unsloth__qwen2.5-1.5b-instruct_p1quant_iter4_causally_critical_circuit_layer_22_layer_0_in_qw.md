# Causally Critical Circuit Layer 22 & Layer 0 in Qwen2.5-1.5B-Instruct

- **Experiment ID:** `unsloth__qwen2.5-1.5b-instruct_p1quant_iter4`
- **Recorded At (UTC):** `2026-12-26T23:49:06.496753+00:00`

## Summary
Causal patching reveals that model.layers.22 and model.layers.0 are highly critical for reasoning and tool-calling recovery, aligning with high KL recovery scores.

## Affected Layers
- `model.layers.0`
- `model.layers.22`

## Spectral / Causal Evidence
Layer 22 exhibits massive recovery score and kl_recovery during activation patching.

## Recommended Mitigation
Always include layer 22 and layer 0 projections in keep_8bit_layers during 4-bit AWQ quantization.
