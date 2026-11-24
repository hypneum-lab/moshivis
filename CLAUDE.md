# MoshiVis

Vision Speech Model (VSM): extends the Moshi speech-text foundation model
with the ability to discuss an image while keeping real-time, low-latency
spoken dialogue. Adds ~206M cross-attention adapter params on top of frozen
7B Moshi + frozen ~400M PaliGemma2 vision encoder.

How it works: visual tokens are infused into the speech-token stream via a
**cross-attention** mechanism whose projection weights are **shared across
layers** (memory/latency). A **gating mechanism** lets the model modulate
the visual stream so Moshi's original conversational ability is preserved.
Released checkpoint = MoshikaVis (female voice); each checkpoint bundles the
full model (Mimi codec + Helium tokenizer + image encoder + base Moshi +
vision adapters).

## Repo shape

Four independent backends implementing the same model + one web client.
They do NOT share code — pick one per platform.

| Tree | Stack | Use |
|------|-------|-----|
| `kyuteye_pt/` | PyTorch (uv, `moshi==0.1.0`, torch 2.2) | reference impl, CUDA |
| `kyuteye_rs/` | Rust (candle workspace) | production/online demo backend |
| `kyuteye_mlx/` | Python + MLX | Apple Silicon (M-series) |
| `client/` | TS + React + Vite | browser UI (audio + image + webcam) |
| `ssvd/` | Python (uv) | synthetic visual-dialogue data pipeline |
| `scripts/` | Python | checkpoint conversion, static client fetch |

Each backend has its own CLAUDE.md with run commands and pitfalls.

## Development

- **uv** drives all Python trees (`kyuteye_pt`, `kyuteye_mlx`, `ssvd`).
  No manual venv — `uv run <script>` resolves deps transparently.
- **Model weights are NOT in the repo.** Pulled from HuggingFace
  (`kyutai/moshika-vis-*`, one repo per backend: pytorch-bf16,
  candle-bf16/q8, mlx-bf16). Configs reference HF repos; don't hardcode
  local checkpoint paths.
- Vision encoder weights = PaliGemma2 (Gemma license); model weights
  excluding vision = CC-BY 4.0. Keep the split intact when touching
  loaders or docs.
- Client served as static files; the Rust backend can serve a prebuilt
  client bundle (fetched via `scripts/get_static_client.py`).
- Current branch `feat/webcam-no-email`: webcam capture in the client
  Queue page, removing the email-gate step.

## Where to Look

- Cross-attention / gating (the VSM core): `modules/cross_attention.py`
  in `kyuteye_pt` and `kyuteye_mlx`; `transformer.rs` / `lm.rs` in
  `kyuteye_rs/moshi-core`.
- Image encoder + projection into token stream: `modules/image_encoder.py`
  + `models/image_projection.py` (pt); `image_embedder.rs` (rs backend);
  `mlx_vlm/` (mlx, vendored Pixtral/SigLIP vision).
- Streaming inference loop: `*server.py` / `lm_generate*.rs` /
  `models/generate.py`.
- Client ↔ backend wire protocol: `client/src/protocol/`.

## Conventions

- CLAUDE.md files are English. Telegraphic, no hardcoded absolute paths.
- **Closest CLAUDE.md wins** — a nested file overrides this root for its
  subtree. Read the nested one before editing inside a backend.
