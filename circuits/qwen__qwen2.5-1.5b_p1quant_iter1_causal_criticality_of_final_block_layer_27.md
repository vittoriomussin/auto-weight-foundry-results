# Causal Criticality of Final Block Layer 27

- **Experiment ID:** `qwen__qwen2.5-1.5b_p1quant_iter1`
- **Recorded At (UTC):** `2026-12-22T07:00:54.257309+00:00`

## Summary
Causal tracing demonstrates that model.layers.27 is critically responsible for logit recovery across multiple tasks (reasoning, structured JSON, factual knowledge).

## Affected Layers
- `model.layers.27`

## Spectral / Causal Evidence
High sensitivity and high KL recovery score (2.80) when patched.

## Recommended Mitigation
Always preserve model.layers.27 in 8-bit precision during quantization.
