# Voice Refinery

**Live Demo:** https://alimkhalelov.github.io/voice-refinery/

A full-viewport HTML5 Canvas pixel-art factory simulation exploring sovereign European voice AI workflows across three regulated enterprise verticals: **Hospital / Klinik**, **Bank**, and **Telecom**.

## What Happens Inside the Canvas

1. **Multilingual Enterprise Streams (EN / DE):** Calls enter from regulated European buildings and break down into live extracted entities (**Consent**, **Medication / Entity / Service**, and **Slot**).
2. **Spectrogram & Conveyor Pipeline:** Real-time dot-matrix audio particles stream across laser inspection gates onto structured verification belts.
3. **Human-in-the-Loop Escalation:** High-confidence payloads pass automatically (`100%`), while noisy amber packets (`74%`, e.g., ambiguous medication names or partial IBANs) pause for operator inspection.
4. **Soft Web Audio Telemetry:** Synthesized Web Audio cues reflect stream extraction and approval events cleanly without external audio files.

## Controls

- **Click / Tap any canvas area:** Unlock Web Audio telemetry; click any noisy amber packet to manually repair and stamp it approved.
- **`L` key:** Toggle live dialogue language between **EN** and **DE** (`Sprache: DE`).
- **`M` key:** Mute / unmute synthesized audio telemetry.

## Run Locally

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. Zero build steps, zero dependencies, pure client-side canvas.
