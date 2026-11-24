# kyuteye_rs — Rust backend (production / online demo)

MoshiVis in Rust on **candle** (0.8.3). Cargo workspace, two members:
`moshi-core` (model/inference lib) and `moshi-backend` (server binary).
This is the backend powering the hosted demo.

Run (CUDA): `cargo run --features cuda --bin moshi-backend -r -- \
--config configs/config-moshika-vis.json standalone --vis`.
Q8 variant: swap to `config-moshika-vis-q8.json`. The `--vis` flag enables
the vision path. Needs `pkg-config`. Weights from HF
`kyutai/moshika-vis-candle-{bf16,q8}`.

## Layout

- `moshi-core/src/`
  - `lm.rs`, `lm_generate.rs`, `lm_generate_multistream.rs` — LM +
    streaming generation (multistream = audio + text + vision).
  - `transformer.rs` — transformer incl. gated, layer-shared
    cross-attention (the VSM core).
  - `mimi.rs`, `seanet.rs`, `conv.rs` — Mimi neural audio codec.
  - `quantization.rs` (Q8 path), `streaming.rs`, `nn.rs`,
    `dynamic_logits_processor.rs`.
- `moshi-backend/src/`
  - `main.rs`, `standalone.rs` — server entry / standalone mode.
  - `stream_both.rs` — duplex audio streaming (server ↔ client ws).
  - `image_embedder.rs` — vision encoder front-end → token stream.
  - `audio.rs`, `metrics.rs`, `build.rs`, `utils.rs`.
- `configs/` — JSON model configs (bf16 / q8).

## Anti-Patterns

- Don't enable `cuda`/`flash-attn` features when building CPU/other —
  candle feature flags must match target hardware (`--features cuda`).
- Streaming is real-time, low-latency: no blocking allocs or heavy work
  in the per-step generate loop (`lm_generate*.rs`); don't hold locks
  across `.await` in `stream_both.rs`.
- Vision encoder is frozen — `image_embedder.rs` is inference-only.
- Q8 path (`quantization.rs`) and bf16 path diverge; changing tensor
  loading means testing both configs.
- Keep the cross-attention adapter weight-shared across layers (matches
  pt/mlx + released checkpoints) — don't materialize per-layer.
- Candle pinned at 0.8.3 across the workspace — bump all candle-* crates
  together or builds break.
