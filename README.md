<div align="center">

<br />

<img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 88 88'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%2364d2ff'/%3E%3Cstop offset='100%25' stop-color='%230a84ff'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='88' height='88' rx='22' fill='%230d0f16' stroke='%2364d2ff' stroke-opacity='0.35' stroke-width='2'/%3E%3Crect x='21' y='35' width='7' height='18' rx='3.5' fill='url(%23g)' opacity='0.85'/%3E%3Crect x='33' y='24' width='7' height='40' rx='3.5' fill='url(%23g)'/%3E%3Crect x='45' y='15' width='7' height='58' rx='3.5' fill='%2364d2ff'/%3E%3Crect x='57' y='28' width='7' height='32' rx='3.5' fill='url(%23g)' opacity='0.92'/%3E%3C/svg%3E" alt="Sonora" width="82" height="82" />

# SONORA

### *Where every layer resonates.*

**A full-stack, zero-dependency multitrack Digital Audio Workstation, stem separator, and mastering suite living inside a single self-contained HTML file.**

<p>
  <code>32-bit Float DSP</code> &nbsp;·&nbsp;
  <code>Pure-JS AudioWorklet &amp; Worker</code> &nbsp;·&nbsp;
  <code>100% Local &amp; Private</code> &nbsp;·&nbsp;
  <code>43,600+ Lines · Single File</code>
</p>

<p>
  <a href="#-quickstart">Quickstart</a> &nbsp;•&nbsp;
  <a href="#-studio-architecture">Architecture</a> &nbsp;•&nbsp;
  <a href="#%EF%B8%8F-record-studio">Record Studio</a> &nbsp;•&nbsp;
  <a href="#-dsp--effects-rack">DSP &amp; FX Rack</a> &nbsp;•&nbsp;
  <a href="#-metering--scopes">Metering</a> &nbsp;•&nbsp;
  <a href="#-export--project-bundles">Export</a> &nbsp;•&nbsp;
  <a href="#%EF%B8%8F-keyboard-shortcuts">Shortcuts</a>
</p>

</div>

---

## Why Sonora?

Most web audio tools wrap thin UI around a single `GainNode` or ship hundreds of megabytes of server-bound dependencies. **Sonora** compiles an entire refractive **OLED Liquid-Glass Studio**—pure-JS FFT, polyphase resampling, HPSS 4-stem separation, real-time `AudioWorklet` FX, ITU-R BS.1770 loudness metering, pure-JS RFC 9639 FLAC encoding, and multi-track timeline editing—into **one portable `index.html`** (`~1.93 MB`) with **zero external runtime dependencies**.

> **Privacy by physics:** Audio is decoded, edited, mastered, and encoded entirely on your device. Nothing is ever uploaded to a server.

---

## 🚀 Quickstart

Because Sonora has **no build step**, **no `node_modules`**, and **no backend**, you can launch it in seconds:

```bash
# Option 1 — Serve locally (recommended for Mic, AudioWorklet, Web MIDI & OPFS)
npx serve .
# or with Python:
python3 -m http.server 8080
```

Then open **`http://localhost:8080`** in Chromium, Safari, or Firefox (desktop or mobile).

> **Tip:** Direct `file://` opening works for editing and offline DSP, while `http://localhost` or `https://` unlocks `getUserMedia` microphone recording, `AudioWorklet` zero-bake FX, and Web MIDI Learn.

---

## 🧠 Studio Architecture

Sonora splits audio work across three isolated execution lanes so the timeline remains fluid at 60 fps even during heavy spectral processing:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                         SONORA WORKSPACE  (index.html)                       │
├────────────────────┬─────────────────────────────────────────────────────────┤
│  MAIN THREAD UI    │  OLED Canvas Timeline · 4 View Modes · Drag/Trim Clips  │
│  4-Lane Mixer      │  T1 Main  ·  T2 Overdub Layer  ·  T3 Stems & Soundboard │
├────────────────────┼─────────────────────────────────────────────────────────┤
│  AUDIO WORKLET     │  SonoraLiveFxProcessor (Zero-Bake Real-Time Chain)      │
│  Live Signal Path  │  EQ · Comp · Saturation · Reverb · Delay · Width        │
├────────────────────┼─────────────────────────────────────────────────────────┤
│  WEB WORKER DSP    │  SonicDSP Pure-JS Engine (Non-Blocking Float32 Buffers) │
│  Offline & Stems   │  Radix-2 FFT · Polyphase Resampler · HPSS 4-Stem Split  │
├────────────────────┼─────────────────────────────────────────────────────────┤
│  STORAGE & SAFETY  │  OPFS Swap (`sonora-swap`) · IndexedDB Crash Autosave   │
│  Output Protection │  4× Oversampled True-Peak Meter & -1.0 dBTP Clip Guard  │
└────────────────────┴─────────────────────────────────────────────────────────┘
```

---

## 🎙️ Record Studio

Built for instant overdubbing, podcasting, and punch-in vocal tracking—right from mobile or desktop:

| Feature | How It Works |
| :--- | :--- |
| **`＋ New Track` Default Routing** | **1st option & default (`layer`)** records you onto a new non-destructive multitrack layer over Track 1 (or cleanly starts Track 1 when the workspace is empty). Switch anytime to **Stem T3**, **Insert T1**, or **Solo Fresh**. |
| **OLED Analyzer & LED Peak Strip** | Real-time rounded-bar waveform monitor, corner `dBFS` peak meter, tap-to-reset `CLIP` latch, quick preset pill, and a live green-to-red bottom LED VU strip. |
| **Hardware Transport Pod** | High-contrast tabular timecode, `3s` countdown timer, contextual `Pre-roll` (`Off / 1s / 2s / 4s / 1 Bar`) with optional metronome click, and a tactile glowing Record Halo. |
| **Anchor & Auto-Punch `[IN→OUT]`** | Snap recording starts to the Playhead, any Marker/Section chip, or a loop selection for automatic punch-in & punch-out with `15 ms` equal-power crossfades. |
| **Live Soundboard & Speech Cues** | 8 customizable Jingle/SFX pads printed directly onto **Track 3**, plus optional live **Auto Speech-to-Markers** transcription. |
| **USB Interface & Voice Presets** | Device picker, channel routing (`Auto / Mono`, `Input 1`, `Input 2`, `Stereo 1–2`), input gain trim, zero-latency headphone monitor, and `Podcast / Clean / Singing / Raw` profiles. |

---

## 🎛️ DSP & Effects Rack

Organizable via category pills (**All · New · EQ · Dynamics · Vocal · Master · FX**) and backed by hold-to-bypass **Original A/B** comparison:

<details open>
<summary><b>Explore all 18 DSP &amp; Mastering Modules</b></summary>

| Category | Modules Included |
| :--- | :--- |
| **EQ & Tone Matching** | • **5-Band Parametric EQ & RTA** — Interactive vertical console fader bank, real-time spectrum analyzer, Tilt EQ (`±6 dB/oct`), and fine frequency/Q trim<br>• **Match EQ & Reference Mastering** — Capture spectral fingerprint from any reference track and match tone automatically |
| **Dynamics & Mastering** | • **Level & Fades** — Gain, DC offset removal, exponential/S-curve/linear fades<br>• **Normalize & LUFS** — True-peak safe `-14 / -16 / -24 LUFS` loudness targeting<br>• **Dynamics, Limiter & De-Esser** — Threshold/ratio compression + sibilance reduction<br>• **3-Band Multiband Mastering** — Independent Low / Mid / High crossover dynamics<br>• **Master Imager, Brickwall & Reference A/B** — Stereo width sculpting & ceiling control |
| **Vocal & Dialogue** | • **Smart Stem Separation** — Pure-JS chunked dual-mono HPSS isolation for **Vocals, Drums, Bass, and Other** stems<br>• **Dialogue Auto-Leveler & Crosstalk Gate** — Broadcast voice leveling & bleed suppression<br>• **De-Plosive (P/B) & Breath Tamer** — Transient low-end thump & breath cleanup<br>• **Noise, De-Reverb & Room-Tone** — Spectral noise profiling + room tail tightening<br>• **Stereo Vocal Doubler & Harmony** — Pitch-shifted/micro-delayed vocal thickening |
| **Creative & Spatial FX** | • **Binaural 3D Spatial & Custom IR** — HRTF spatial placement + user Impulse Response convolution<br>• **Live AudioWorklet FX (Zero-Bake)** — Audition full FX chain in real time before committing<br>• **Reverb**, **Tempo & Pitch** (Varispeed / Pitch-shift), **Channels & Stereo**, **Creative Voice & Sound FX** |

</details>

---

## ✂️ Editing, Tools & Transcript Cut (`TxEd`)

- **4 Timeline Visualization Modes**: Classic **Waveform**, **Stereo L / R** split view, **Spectrogram** frequency heat map, and **Spec + Wave Mix**.
- **Word-Chip Transcript Editor (`TxEd`)**: Inspect spoken-word segments with `[Pause]` chips, skip or cut dead air in one tap, and track the active word against the live playhead (`syncTxActivePlayhead`).
- **Smart Creator & Cleanup Tools**: Auto **Find Silence** (`N`/`P` jump), **Markers & Split** (with chapter cues & notes), **Project Merge** (sequential or overlapping crossfades), and **Batch Chapter Splitter**.
- **Unified `⌘ Tools` Command Palette (`Ctrl+K`)**: Fuzzy-search every action across **New**, **Smart**, **Macros**, **Edit**, **Effects**, **Playback**, **Track**, and **View**.

---

## 📊 Metering & Hardware Control

- **True-Peak Clip Guard (`-1.0 dBTP`)**: Always-visible top-bar 4× oversampled true-peak badge (`#btnClipGuard`) protecting renders from inter-sample clipping.
- **Broadcast Meters Drawer**: Integrated & short-term **LUFS**, **dBTP**, **RMS**, **Phase Correlation**, and a live **Vector Goniometer Scope** (`drawGoniometer`) for stereo image diagnostics.
- **Web MIDI Tap-to-Learn**: Map physical MIDI controllers (knobs, faders, transport pads) straight to Sonora controls via click-to-assign MIDI learn.

---

## 📦 Export & Project Bundles

| Output | Specs & Capabilities |
| :--- | :--- |
| **Lossless WAV** | `16-bit PCM`, `24-bit PCM`, or **`32-bit IEEE Float`** studio master + RIFF `INFO` metadata |
| **Lossless FLAC** | Pure-JS **RFC 9639** encoder (`16-bit` / `24-bit`, `~50%` smaller than WAV, zero WASM needed) |
| **MP3 / Opus / AAC / M4R** | Configurable `64–320 kbps` bitrates, sample rates (`8–48 kHz`), embedded **ID3 tags + Cover Art**, and `.m4r` ringtone export |
| **Chapters ZIP** | Splits and exports marker-defined chapters into a numbered `.zip` archive in one pass |
| **`.sonora` Project Bundle** | Lossless `.zip` session bundle preserving Track 1, Track 2 layers, Track 3 stems, split regions, markers, cover art, and live FX rack |

---

## ⌨️ Keyboard Shortcuts

<details>
<summary><b>Full Studio Hotkey Reference (press <code>?</code> in-app)</b></summary>

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| `Space` | Play / pause | `Ctrl + K` | Open `⌘ Tools` Command Palette |
| `Home` / `End` | Jump to start / end | `Ctrl + Z` / `Ctrl+Shift+Z` | Undo / Redo |
| `←` / `→` | Move selection edges `200 ms` (`Shift`: `10 ms`) | `Ctrl + C` / `V` / `M` | Copy / Paste / Mix |
| `↑` / `↓` | Nudge playhead `1 s` (`Shift`: `50 ms`) | `Ctrl + A` | Select all |
| `L` / `[` `]` | Toggle Loop / Set A & B loop points | `T` / `Delete` | Trim to selection / Delete |
| `I` / `R` | Insert silence / Reverse selection | `+` / `−` / `0` | Zoom in / out / fit |
| `K` / `N` / `P` | Add marker / Next / Prev silence | `M` / `Ctrl + O` / `Ctrl + E` | Mute / Open / Export |

</details>

---

## 🗂️ Repository Map

This repository is intentionally structured as a **single portable studio file** (`index.html`, ~43,600 lines) for instant deployment anywhere:

```text
/
├── index.html   # Complete Sonora Studio:
│                #   ├── <style>         OLED Liquid-Glass design system & responsive layouts
│                #   ├── <body>          Workspace, 4-lane timeline, Record Studio, Drawers & Modals
│                #   ├── <script #1>     SonicDSP pure-JS audio engine, FFT, HPSS stems & FLAC/WAV codecs
│                #   ├── <script #2>     MP3 / media encoder helpers
│                #   └── <script #3>     SonoraLiveFxProcessor AudioWorklet, UI state, TxEd, MIDI & OPFS
└── README.md    # Studio overview, architecture & quickstart guide
```

---

<div align="center">

**Sonora** — *Precision multitrack audio, entirely in your browser.*

</div>
