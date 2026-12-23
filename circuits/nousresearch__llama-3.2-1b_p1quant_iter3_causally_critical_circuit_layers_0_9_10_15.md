# Causally Critical Circuit Layers 0, 9, 10, 15

- **Experiment ID:** `nousresearch__llama-3.2-1b_p1quant_iter3`
- **Recorded At (UTC):** `2026-12-23T01:36:51.348195+00:00`

## Summary
Causal tracing reveals layers 0, 9, 10, and 15 dominate factual knowledge and structured JSON tool-calling recovery.

## Affected Layers
- `model.layers.0`
- `model.layers.9`
- `model.layers.10`
- `model.layers.15`

## Spectral / Causal Evidence
High outlier sigma and strong recovery logits during activation patching.

## Recommended Mitigation
Protect all projection matrices and MLP gates in layers 0, 9, 10, and 15 within keep_8bit_layers.
