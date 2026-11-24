# client — Web UI (React + Vite + TS)

Browser front-end for MoshiVis: captures mic audio, sends an image (or
webcam frame), streams duplex audio + text with the backend over
WebSocket. Package `kyutai-client`. Stack: React 18, Vite 6, TS,
Tailwind + daisyUI, Zod, opus-recorder.

Dev: `npm run dev`. Build: `npm run build` (`tsc && vite build`).
Lint/format: `npm run lint:fix`, `npm run prettier`.
Built bundle can be served by the Rust backend (fetched via
`scripts/get_static_client.py` at repo root). Also buildable via
`docker buildx bake client`.

## Layout

- `src/protocol/` — wire protocol with the backend. **Source of truth
  for client↔server framing**; must stay in sync with `stream_both.rs`
  (rs) / server loops in the Python backends. Validate with Zod.
- `src/decoder/decoderWorker.ts` + `src/audio-processor.ts` — Opus audio
  decode (Web Worker) and capture/processing.
- `src/pages/Conversation/` — main session: `SocketContext.ts`,
  `MediaContext.ts`, `components/` (AudioVisualizer, ServerAudio,
  UserAudio, TextDisplay, Controls, ModelParams, ServerInfo).
- `src/pages/Queue/` — entry/queue page. `hooks/useWebcam.ts`,
  `hooks/useUserEmail.ts`. **Branch `feat/webcam-no-email`** edits here:
  adds webcam capture, removes the email-gate step.
- `src/components/` — shared (Button, Input, ImageGallery).
- `public/assets/images/demo/` — Unsplash demo images (see
  `attribution.txt`; free Unsplash license — keep attribution).

## Anti-Patterns

- Don't change message framing in `protocol/` without updating every
  backend in lockstep — silent desync breaks streaming.
- Audio decode runs in a Web Worker; don't move it onto the main thread
  (UI jank / dropped frames at low latency).
- Don't request webcam/mic outside a user gesture — browsers block it;
  gate `getUserMedia` behind explicit user action (Queue page).
- Release MediaStream tracks on unmount (`useWebcam`) — leaked tracks
  keep the camera light on.
- Validate all inbound socket messages with Zod before use; never trust
  raw frames.
- Don't hardcode the backend URL — read from `src/env.ts`.
