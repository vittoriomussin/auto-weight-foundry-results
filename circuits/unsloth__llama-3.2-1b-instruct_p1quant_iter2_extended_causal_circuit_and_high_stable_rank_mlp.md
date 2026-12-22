# Extended Causal Circuit and High Stable Rank MLP Protection in Llama-3.2-1B

- **Experiment ID:** `unsloth__llama-3.2-1b-instruct_p1quant_iter2`
- **Recorded At (UTC):** `2026-12-22T21:25:12.848562+00:00`

## Summary
Analysis of canary failures in iteration 2 reveals that nested JSON keys and reasoning substrings are sensitive to quantization loss in early layers (0) and middle layers (8, 12). Protecting corresponding MLP up/down projections stabilizes logit divergence.

## Affected Layers
- `model.layers.0.mlp.down_proj`
- `model.layers.0.mlp.up_proj`
- `model.layers.8.mlp.down_proj`
- `model.layers.8.mlp.up_proj`
- `model.layers.12.mlp.down_proj`
- `model.layers.12.mlp.up_proj`

## Spectral / Causal Evidence
High stable rank outlier projections in layers 8 and 12 correlate with reasoning and tool-calling errors when quantized to 4-bit without 8-bit precision retention.

## Recommended Mitigation
Include model.layers.0, 8, and 12 MLP projections in keep_8bit_layers.
