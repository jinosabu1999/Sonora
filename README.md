<div align="center">

<br />

# SONORA

### *Where every layer resonates.*

**An offline-first multitrack Digital Audio Workstation, stem separator, and mastering suite running natively in your browser.**

<p>
  <code>32-bit Float DSP</code> &nbsp;·&nbsp;
  <code>Live AudioWorklet FX</code> &nbsp;·&nbsp;
  <code>Web Worker Engine</code> &nbsp;·&nbsp;
  <code>100% Local &amp; Private</code>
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

Most browser audio tools wrap thin controls around a single playback node or send your tracks to remote servers. **Sonora** brings an entire refractive **OLED Liquid-Glass Studio**—pure-JS FFT, polyphase resampling, HPSS 4-stem separation, real-time `AudioWorklet` FX, ITU-R BS.1770 loudness metering, pure-JS RFC 9639 FLAC encoding, and multitrack timeline editing—directly to your device with **zero external runtime dependencies**.

> **Privacy by physics:** Audio is decoded, edited, mastered, and encoded entirely on your device. Nothing is ever uploaded to a server.

---

## 🚀 Quickstart

Sonora requires **no build step**, **no package installs**, and **no backend**—serve the repository locally and open it in any modern browser:

```bash
# Serve locally (recommended for Mic, Bluetooth/Wired Headsets, AudioWorklet, Web MIDI & OPFS)
npx serve .
# or with Python:
python3 -m http.server 8080
```

Then open **`http://localhost:8080`** on desktop or mobile.

> **Tip:** `http://localhost` or `https://` unlocks microphone access (`getUserMedia`) for device, Bluetooth, and wired headset recording, real-time `AudioWorklet` FX, and Web MIDI Learn.

---

## 🧠 Studio Architecture

Sonora separates audio work across dedicated browser execution lanes so the timeline remains fluid at 60 fps even during heavy spectral processing:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                              SONORA STUDIO                                   │
├────────────────────┬─────────────────────────────────────────────────────────┤
│  MAIN THREAD UI    │  OLED Canvas Timeline · 4 View Modes · Drag/Trim Clips  │
│  Multitrack Mixer  │  T1 Main  ·  T2 Overdub Layer  ·  T3 Stems & Soundboard │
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

Built for clean solo voice capture, instant multi-layer overdubbing, and punch-in tracking across mobile and desktop:

| Feature | How It Works |
| :--- | :--- |
| **Voice-First Capture (`＋ New Track`)** | Defaults to **Solo Voice Mic** onto a new multitrack layer (or Track 1 when empty). Optionally toggle **Hear Track 1** for headphone overdubbing or **Mix Track Audio** to capture track + voice together. |
| **Automatic Mic Routing** | Automatically uses your connected wired or Bluetooth headset microphone, and falls back to your built-in device microphone when no headset is connected. |
| **OLED Analyzer & LED Peak Strip** | Real-time rounded-bar mic waveform, corner `dBFS` peak readout, tap-to-reset `CLIP` latch, quick preset switcher, and a live bottom LED peak strip. |
| **Hardware Transport Pod** | High-contrast tabular timecode, `3s` countdown timer, optional `Pre-roll` (`Off / 1s / 2s / 4s / 1 Bar`) with metronome cue, and a glowing Record Halo. |
| **Anchor & Auto-Punch `[IN→OUT]`** | Lock recording starts to the Playhead, any Marker/Section chip, or a loop selection for automatic punch-in & punch-out with `15 ms` equal-power crossfades. |
| **Live Soundboard & Speech Cues** | 8 customizable Jingle/SFX pads printed directly onto **Track 3**, plus optional live **Auto Speech-to-Markers** transcription. |

---

## 🎛️ DSP & Effects Rack

Filterable by category (**All · New · EQ · Dynamics · Vocal · Master · FX**) with hold-to-bypass **Original A/B** comparison:

<details open>
<summary><b>Explore all 18 DSP &amp; Mastering Modules</b></summary>

| Category | Modules Included |
| :--- | :--- |
| **EQ & Tone Matching** | • **5-Band Parametric EQ & RTA** — Vertical console fader bank, real-time spectrum analyzer, Tilt EQ (`±6 dB/oct`), and fine frequency/Q trim<br>• **Match EQ & Reference Mastering** — Capture spectral fingerprint from any reference track and match tone automatically |
| **Dynamics & Mastering** | • **Level & Fades** — Gain, DC offset removal, exponential/S-curve/linear fades<br>• **Normalize & LUFS** — True-peak safe `-14 / -16 / -24 LUFS` loudness targeting<br>• **Dynamics, Limiter & De-Esser** — Threshold/ratio compression + sibilance reduction<br>• **3-Band Multiband Mastering** — Independent Low / Mid / High crossover dynamics<br>• **Master Imager, Brickwall & Reference A/B** — Stereo width sculpting & ceiling control |
| **Vocal & Dialogue** | • **Smart Stem Separation** — Pure-JS chunked dual-mono HPSS isolation for **Vocals, Drums, Bass, and Other** stems<br>• **Dialogue Auto-Leveler & Crosstalk Gate** — Broadcast voice leveling & bleed suppression<br>• **De-Plosive (P/B) & Breath Tamer** — Transient low-end thump & breath cleanup<br>• **Noise, De-Reverb & Room-Tone** — Spectral noise profiling + room tail tightening<br>• **Stereo Vocal Doubler & Harmony** — Pitch-shifted/micro-delayed vocal thickening |
| **Creative & Spatial FX** | • **Binaural 3D Spatial & Custom IR** — HRTF spatial placement + user Impulse Response convolution<br>• **Live AudioWorklet FX (Zero-Bake)** — Audition full FX chain in real time before committing<br>• **Reverb**, **Tempo & Pitch** (Varispeed / Pitch-shift), **Channels & Stereo**, **Creative Voice & Sound FX** |

</details>

---

## ✂️ Editing, Tools & Transcript Cut (`TxEd`)

- **4 Timeline Visualization Modes**: Classic **Waveform**, **Stereo L / R** split view, **Spectrogram** frequency heat map, and **Spec + Wave Mix**.
- **Word-Chip Transcript Editor (`TxEd`)**: Inspect spoken-word segments with `[Pause]` chips, skip or cut dead air in one tap, and track the active word against the live playhead.
- **Smart Creator & Cleanup Tools**: Auto **Find Silence** (`N`/`P` jump), **Markers & Split** (with chapter cues & notes), **Project Merge** (sequential or overlapping crossfades), and **Batch Chapter Splitter**.
- **Unified `⌘ Tools` Command Palette (`Ctrl+K`)**: Fuzzy-search every action across **New**, **Smart**, **Macros**, **Edit**, **Effects**, **Playback**, **Track**, and **View**.

---

## 📊 Metering & Hardware Control

- **True-Peak Clip Guard (`-1.0 dBTP`)**: Always-visible top-bar 4× oversampled true-peak badge protecting renders from inter-sample clipping.
- **Broadcast Meters Drawer**: Integrated & short-term **LUFS**, **dBTP**, **RMS**, **Phase Correlation**, and a live **Vector Goniometer Scope** for stereo image diagnostics.
- **Web MIDI Tap-to-Learn**: Map physical MIDI controllers (knobs, faders, transport pads) directly to Sonora controls via click-to-assign MIDI learn.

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

## 🗂️ Repository Structure

```text
/
├── index.html   # Sonora Studio (UI, AudioWorklet FX, SonicDSP engine & codecs)
└── README.md    # Project overview, architecture & quickstart guide
```

---

<div align="center">

**Sonora** — *Precision multitrack audio, entirely in your browser.*

</div>
