# Agent handoff · project scope

This is a Kyutai vision-speech inference project. The Hypneum checkout defines no P1bis or memory-consolidation experiment here. Keep changes in this fork tied to speech-plus-image inference.

For backend comparisons, record the model, quantization, backend, input set, latency boundary and quality measure. Use the same inputs and run this repository's checks. Token counts and wall time alone do not measure energy. Follow the model and checkpoint guidance in `README.md`.

## Reading guide · 2026-12-28

```mermaid
flowchart TD
    A["Pin inference inputs"] --> B["Image and speech"]
    A --> C["Backend and model"]
    B --> D["Reuse the same examples"]
    C --> E["Record precision and latency boundary"]
```

[Back to the README](../README.md) · [Logo (SVG)](assets/hypneum-logo.svg)
