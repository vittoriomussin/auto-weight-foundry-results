# Critical Circuit Layers and Correlation Traps in Qwen2.5-0.5B-Instruct Quantization

- **Experiment ID:** `hyp-quant-2026-001_qwen__qwen2.5-0.5b-i_treatment_iter1`
- **Recorded At (UTC):** `2026-12-22T23:08:49.040151+00:00`

## Summary
Causal patching and HTSR spectral audits revealed that layers 0, 16, and 23 form a causally critical circuit for structured json and reasoning tasks, while multiple early attention projections suffer from alpha < 2.3 correlation traps.

## Affected Layers
- `model.layers.0`
- `model.layers.16`
- `model.layers.23`
- `model.layers.0.self_attn.q_proj`
- `model.layers.1.self_attn.q_proj`

## Spectral / Causal Evidence
31.55% of layers exhibit alpha < 2.0 or correlation traps, heavily impacting 4-bit quantization drift.

## Recommended Mitigation
Protect all identified correlation-trap layers and causally critical layers within keep_8bit_layers.
