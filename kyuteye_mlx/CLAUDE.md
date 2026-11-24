# kyuteye_mlx — MLX backend (Apple Silicon)

MoshiVis on macOS / M-series via MLX. Package `kyuteye_mlx`. Tested on
MacBook Pro M3. Python 3.10–3.12.

Run: `uv run server` (bf16). Quantized: `uv run server -q 4` or `-q 8`.
Bundled `*.config` files (`pixtral-12b-8bit.config`, `siglip448.config`)
select the vision encoder. Weights from HF `kyutai/moshika-vis-mlx-bf16`.

**`mlx==0.23.1` is pinned deliberately** — newer versions (up to 0.22.1
range noted upstream) are SLOWER for this codebase. Do not upgrade mlx.
Also pinned: `numpy<2.2`, `safetensors<0.5`, `huggingface-hub<0.25`,
`rustymimi==0.2.2`. Uses `jaxtyping` + `beartype` for runtime shape checks.

## Layout

- `models/` — `lm.py` (Moshi LM), `generate.py` (streaming loop),
  `pixtral.py`, `siglip.py` (vision encoder front-ends).
- `modules/` — `cross_attention.py` (gated, layer-shared adapters — the
  VSM core), `transformer.py`, `kv_cache.py`, `config.py`.
- `mlx_vlm/` — **vendored** MLX-VLM vision models (`models/pixtral/`,
  `models/siglip/`). Has its own LICENSE; treat as third-party, minimize
  edits, keep upstream-compatible.
- `utils/` — `loading.py` (HF weight load + quant), `sampling.py`,
  `profiling.py`.
- `quantize.py`, `benchmark.py`, `local_web.py`.

## Anti-Patterns

- Don't bump `mlx` — perf regression is the whole reason for the pin.
- Don't fight `jaxtyping`/`beartype` shape asserts by widening types;
  fix the actual tensor shape instead.
- MLX is lazy — don't assume arrays are materialized; force eval at
  streaming step boundaries (see `generate.py` / `kv_cache.py`).
- Keep `mlx_vlm/` edits minimal and upstream-shaped; it's a vendored
  fork, not first-party code.
- Quantization (`-q 4/-q 8`) changes weight loading paths in
  `utils/loading.py` — test both bf16 and quantized after loader changes.
- Mind the layer-shared cross-attention adapter (same constraint as the
  PyTorch backend): one shared module, not per-layer copies.
