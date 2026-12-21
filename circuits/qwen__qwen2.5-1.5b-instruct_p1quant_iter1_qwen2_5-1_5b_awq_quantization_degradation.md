# Qwen2.5-1.5B AWQ Quantization Degradation

- **Experiment ID:** `qwen__qwen2.5-1.5b-instruct_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-21T15:05:09.973119+00:00`

## Summary
Standard AWQ quantization with initial knapsack layer selector caused catastrophic failure across logic and JSON schema compliance.

## Affected Layers
- `model.layers.0`
- `model.layers.1`
- `model.layers.2`
- `model.layers.3`

## Spectral / Causal Evidence
High concentration of alpha < 2.0 correlation trap layers and low preservation rate under 4-bit AWQ.

## Recommended Mitigation
Increase layer protection or switch quantization method to GGUF Q4_K_M.
