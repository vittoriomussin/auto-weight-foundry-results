# Layer 0 and Low-Alpha Correlation Traps in Qwen2.5-Math-1.5B

- **Experiment ID:** `qwen__qwen2.5-math-1.5b_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-22T23:54:46.928752+00:00`

## Summary
Causal patching and HTSR spectral analysis identified Layer 0 self-attention and MLP projections as critical circuits driving JSON formatting and logic tasks, requiring explicit 8-bit protection.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.0.mlp.gate_proj`
- `model.layers.0.mlp.up_proj`

## Spectral / Causal Evidence
Alpha < 2.3 and high outlier sigma observed in early layers causing severe JSON formatting regressions under 4-bit AWQ.

## Recommended Mitigation
Protect layer 0 projections in keep_8bit_layers and apply outlier smoothing.
