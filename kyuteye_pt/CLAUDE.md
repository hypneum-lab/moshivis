# kyuteye_pt — PyTorch backend

Reference MoshiVis implementation. Package `kyuteye`. Runs CUDA. Pins
`moshi==0.1.0`, `torch==2.2.0`, `transformers==4.47.0`, `numpy<2` — these
versions are load-bearing; don't bump casually.

Entry points (pyproject scripts): `server` and `sanity-check`.
Run: `uv run server configs/moshika-vis.yaml --port 8088` (Fire CLI).
Weights auto-pulled from HF; config YAML names the repo, not a local path.

## Layout

- `config/` — typed config (`kyuteye_config.py`, `subconfigs.py`,
  `enums.py`). YAML in `configs/` is the user-facing entry.
- `models/` — `moshivis.py` (top model), `helium.py` (text LM backbone),
  `image_projection.py` (vision feats → token stream), `loaders.py`
  (HF checkpoint loading, weight-name mapping), `hf_model_configs.py`.
- `modules/` — the VSM core:
  - `cross_attention.py` — **gated cross-attention**. `XAGate` =
    learned multiplicative per-layer gate; `SharedModuleType` metaclass
    enforces **weights shared across layers** (singleton). This is the
    paper's central trick — treat with care.
  - `attention.py`, `transformer.py`, `image_encoder.py`,
    `image_transforms.py`, `streaming_utils.py`.
- `server.py` — streaming inference + serving loop.
- `utils/` — dist, logging, struct helpers.

## Anti-Patterns

- Don't instantiate the shared cross-attention module per-layer in a way
  that breaks the `SharedModuleType` singleton — silently duplicates the
  206M adapter weights and diverges from released checkpoints.
- Don't let the gate default to "always open"; preserving Moshi's
  text-only conversation quality depends on learned gating. Verify gate
  init when refactoring.
- Don't break streaming state: caches in `streaming_utils.py` assume
  step-by-step token decoding — no full-sequence shortcuts.
- Don't reorder/rename weight keys in `loaders.py` without checking the
  HF checkpoint layout (Mimi + Helium + vision + adapters bundled).
- Vision encoder is **frozen** — don't add it to optimizer/grad paths.
- numpy must stay `<2` (moshi 0.1.0 / torch 2.2 ABI).
