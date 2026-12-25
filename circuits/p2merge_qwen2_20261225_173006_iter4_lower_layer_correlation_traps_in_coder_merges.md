# Lower Layer Correlation Traps in Coder Merges

- **Experiment ID:** `p2merge_qwen2_20261225_173006_iter4`
- **Recorded At (UTC):** `2026-12-25T17:46:42.920261+00:00`

## Summary
Merging Qwen2.5-Coder and its Instruct variant using dense operators introduces severe divergence in early self_attn projections (alpha < 2.0). Reducing density to 0.25 helps mitigate this.

## Affected Layers
- `model.layers.0.self_attn.q_proj`
- `model.layers.0.self_attn.k_proj`
- `model.layers.0.self_attn.o_proj`
- `model.layers.1.self_attn.q_proj`
- `model.layers.1.self_attn.o_proj`

## Spectral / Causal Evidence
30.95% of layers exhibit alpha < 2.0, indicating correlation traps during vector merging.

## Recommended Mitigation
Apply ties merge with strict density capping (<= 0.25) across all layers.
