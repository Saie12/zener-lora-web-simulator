# Hybrid Quantum-Secure LoRa — Benchtop Simulator

A single-file browser simulation of a Zener-diode true-random-number-generator (TRNG) based, post-quantum secure LoRa link. It walks through the complete transmit path end to end — physical entropy harvest, ML-KEM-512 encapsulation, HKDF-SHA256 key derivation, AES-128-GCM encryption, and 433 MHz SX1278 transmit/receive — with a dual-channel oscilloscope view, NIST SP 800-22 entropy analysis, circuit/pinout reference, bill of materials, phase tracker and examiner Q&A.

**Live demo: https://saie12.github.io/zener-lora-web-simulator/**

## What you can do

- Run the **6-stage transmit sequence** with *Next Step*, or *Auto-Run Sequence* / *Reset*, and watch each cryptographic stage light up.
- Switch the link direction between **Node A → Node B** and **Node B → Node A**.
- Open **Zener TRNG & Scope Lab** for the TRNG/oscilloscope panel and NIST SP 800-22 runs.
- Open **Circuit, Pinout & Architecture** for the system block diagram, the analog front-end (Zener + TL072), the RP2040 ↔ SX1278 pinout map and the ML-KEM packet fragmentation map.
- Open **LoRa RF & Framing Analyzer** for the link budget / time-on-air calculator and framing view.

## View it

**Option 1 — just open the file (easiest).**

Double-click `index.html`. It is fully self-contained, so it runs straight from disk with no server, install or build step. (It loads IBM Plex fonts from Google Fonts; everything else works offline.)

**Option 2 — local web server** (closer to how it is hosted):

```bash
cd path/to/folder
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## How it is put together

- One file: `index.html` — HTML, CSS and vanilla JavaScript, no frameworks, no dependencies, no build step.
- Canvas-based animations for the RF link, scope waveforms and spectrogram.
- All cryptography and physics are **simulated in the browser**. This is an educational benchtop model, not a production security implementation — do not use it to protect real data.
- The file is uploaded as `index.html` so GitHub Pages serves it at the site root. The content is the original single-file simulator, unchanged.

## Repository layout

| File | Purpose |
| --- | --- |
| `index.html` | The complete simulator (single self-contained file) |
| `README.md` | This file |
| `LICENSE` | MIT License |

## Updating the live site

GitHub Pages serves the `main` branch from the root. Edit `index.html`, commit and push:

```bash
git add index.html
git commit -m "Update simulator"
git push
```

The live site rebuilds automatically in about a minute. Hard-refresh (Ctrl/Cmd + Shift + R) if your browser caches the old version.

## License

MIT — see [LICENSE](LICENSE). © 2026 Saiesh.