<div align="center">

<a href="#-3-second-launch">
  <img src="./assets/sonora-hero.svg" alt="Sonora — On-Device Multitrack Audio Studio" width="100%" />
</a>

<br />

<p>
  <img src="https://img.shields.io/badge/Architecture-Single--File_HTML-2dd4bf?style=for-the-badge&logo=html5&logoColor=090a0d" alt="Single-File HTML" />
  <img src="https://img.shields.io/badge/Privacy-100%25_On--Device-34d399?style=for-the-badge&logo=shield&logoColor=090a0d" alt="100% On-Device" />
  <img src="https://img.shields.io/badge/Audio_Engine-AudioWorklet_%2B_Worker-a78bfa?style=for-the-badge&logo=webrtc&logoColor=090a0d" alt="AudioWorklet + Web Worker" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-38bdf8?style=for-the-badge" alt="Zero Dependencies" />
</p>

<h3>
  A complete multitrack audio workstation, stem separator, spectral repair lab, and mastering console<br/>
  engineered inside a single zero-build <code>index.html</code> file.
</h3>

<p>
  <a href="#-3-second-launch">Quick Launch</a> ·
  <a href="#%EF%B8%8F-studio-capabilities">Capabilities</a> ·
  <a href="#-signal--worker-architecture">Architecture</a> ·
  <a href="#-export--codec-matrix">Codecs</a> ·
  <a href="#%EF%B8%8F-keyboard-shortcuts">Shortcuts</a>
</p>

</div>

<br />

<div align="center">
  <img src="./assets/sonora-pillars.svg" alt="Sonora Studio Pillars" width="100%" />
</div>

---

## ⚡ 3-Second Launch

No `npm install`. No bundler. No server upload. No account.

```bash
# Option 1 — Serve locally (recommended for AudioWorklet & OPFS Swap)
npx serve .
# or with Python:
python3 -m http.server 8080
```

Then open `http://localhost:8080` in Chrome, Edge, Safari, or Android Chrome — or simply double-click `index.html` (Sonora automatically falls back to inline DSP when `file://` restricts Blob Workers).

> **Zero-Upload Guarantee:** Every waveform decode, stem split, spectral heal, and MP3/FLAC encode executes strictly inside your browser's memory and local OPFS/IndexedDB storage.

<div align="center">
  <img src="./assets/sonora-waveform-divider.svg" alt="" width="100%" />
</div>

## 🎚️ Studio Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎛️ Multitrack &amp; Range Sculptor</h3>
      <ul>
        <li><b>3-Lane Timeline:</b> <b>Track 1</b> non-destructive split regions, <b>Track 2</b> bed/backing track, and <b>Track 3</b> stems &amp; soundboard clips.</li>
        <li><b>Per-Clip FX:</b> Non-destructive <b>Pitch</b> (<code>±12 st</code>), <b>Speed</b> (<code>0.5×–2.0×</code>), <b>Formant</b> preservation, fades, gain, pan &amp; color themes.</li>
        <li><b>Sidechain Ducking &amp; Carve:</b> Automatic Track 2 gain ducking and dynamic spectral frequency carving driven by Track 1 speech/vocals.</li>
        <li><b>Range Sculptor &amp; Beat-Grid:</b> Visual micro-map trim bar, zero-crossing snap, and BPM Beat-Grid subdivision snapping.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧠 Smart Stems &amp; Spectral Lab</h3>
      <ul>
        <li><b>Non-Blocking Stem Split:</b> Background <b>2-Stem</b> (Vocals / Instrumental) and <b>4-Stem</b> (Vocals / Drums / Bass / Other) separation with floating progress dock.</li>
        <li><b>Spectral Heal Brush:</b> Paint box or freehand masks directly on the spectrogram to heal, attenuate, or solo-band isolate noises.</li>
        <li><b>Silence &amp; Jump-Cut Scanner:</b> Auto-detect quiet gaps, preview skip playback, or crossfade-cut silences in one click.</li>
        <li><b>Word-Chip Transcript (<code>TxEd</code>):</b> Auto-segment speech or align pasted scripts to cut filler words with <code>15 ms</code> crossfades.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Real-Time Mastering Console</h3>
      <ul>
        <li><b>Live AudioWorklet DSP:</b> Zero-bake <code>SonoraLiveFxProcessor</code> with Tape Warmth saturation, Chorus, Echo, Lo-Fi bitcrush, and Auto-Pan.</li>
        <li><b>Precision EQ Suite:</b> 5-band parametric EQ, Dynamic EQ, and Spectrum <b>Match EQ</b> against any reference track.</li>
        <li><b>Binaural 3D &amp; IR Reverb:</b> Interactive 360° spatial panner pad plus built-in &amp; custom Impulse Response convolution.</li>
        <li><b>True-Peak Clip Guard:</b> Always-available <code>-1.0 dBTP</code> safety ceiling, M/S stereo imager, brickwall limiter, and LUFS loudness metering.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎙️ Capture, MIDI I/O &amp; Vault</h3>
      <ul>
        <li><b>Pro Recorder &amp; Podcast Deck:</b> Pre-roll punch-in recording, multi-take comping, metronome, and Intro/Outro podcast assembly.</li>
        <li><b>Web MIDI Learn &amp; USB I/O:</b> Bind any hardware CC knob or pad to <b>15</b> studio controls, and route multi-channel USB-C audio interfaces.</li>
        <li><b>Copy-On-Write Studio Undo:</b> Instant full-studio undo/redo across PCM audio, clip moves, envelopes, markers, mixer faders, and live FX.</li>
        <li><b>OPFS &amp; <code>.sonora</code> Bundles:</b> Large buffers auto-swap to Origin Private File System (<code>≥ 8 MB</code>); export complete multi-track <code>.sonora</code> zip projects.</li>
      </ul>
    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/sonora-waveform-divider.svg" alt="" width="100%" />
</div>

## 🔀 Signal & Worker Architecture

<div align="center">
  <img src="./assets/sonora-signal-flow.svg" alt="Sonora AudioWorklet and Web Worker DSP Signal Flow" width="100%" />
</div>

<details>
<summary><b>🔬 Inspect internal DSP &amp; persistence pipeline</b></summary>

1. **Dual-Engine Execution (`SonicDSP`)** — Heavy offline transforms (`separateStems`, WSOLA time-stretch/pitch-shift, `autoTune`, `declick`, `declip`, `denoise`, `dereverb`, `spectralRepair`, `vocalRider`, `crosstalkGate`, `multibandCompress`, `encodeFlac`, `lamejs`) run off the main thread via an inline Blob Web Worker with progress streaming and cancellation.
2. **Zero-Bake Live Monitoring (`SonoraLiveFxProcessor`)** — Real-time playback routes tracks through per-lane gain/pan/ducking nodes into a reorderable `FXRack` (`hpEq → gainEnv → compLim → deess → spatial → workletFx → masterMsLim`) guarded by True-Peak Clip Guard.
3. **Copy-On-Write Undo & OPFS Swap (`OPFSSwap`)** — Metadata/clip/mixer edits capture lightweight shallow snapshots referencing immutable `Float32Array` PCM channels; destructive PCM edits clone safely before mutating and offload large history frames to OPFS disk storage alongside IndexedDB crash recovery.

</details>

<div align="center">
  <img src="./assets/sonora-waveform-divider.svg" alt="" width="100%" />
</div>

## 📦 Export & Codec Matrix

| Format | Mode | Details | Best For |
| :--- | :--- | :--- | :--- |
| **WAV** | `16 / 24 / 32f` PCM | Bit-exact uncompressed studio master | Archival, DAW stems, mastering |
| **FLAC** | `16 / 24-bit` Lossless | Embedded pure-JS encoder (`~50%` smaller) | Lossless distribution &amp; backups |
| **MP3** | Constant Bitrate | Embedded `lamejs` MP3 encoder | Universal sharing &amp; compatibility |
| **Opus** | `.ogg` / `.webm` | Compact modern speech &amp; web codec | Voice notes &amp; lightweight streams |
| **AAC** | `.m4a` | Apple &amp; mobile-friendly container | Podcasts &amp; mobile playback |
| **`.sonora`** | `.zip` Project Bundle | Lossless T1/T2/T3 audio, clips, markers, cover art &amp; FX rack | Cross-device full-session saving |

> **Video Audio Extraction:** Drop `.mp4` or `.webm` files directly onto the homescreen console to extract, edit, and master their audio track locally.

<div align="center">
  <img src="./assets/sonora-waveform-divider.svg" alt="" width="100%" />
</div>

## ⌨️ Keyboard Shortcuts

Press <kbd>?</kbd> anytime inside Sonora to open the shortcut reference, or <kbd>Ctrl</kbd>+<kbd>K</kbd> for the **Command Palette**.

<details>
<summary><b>View full keyboard &amp; workflow cheat sheet</b></summary>

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| <kbd>Space</kbd> | Play / Pause | <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo |
| <kbd>Home</kbd> / <kbd>End</kbd> | Jump to start / end | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> | Redo |
| <kbd>←</kbd> <kbd>→</kbd> | Move selection edges (`200 ms`) | <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>V</kbd> / <kbd>M</kbd> | Copy / Paste / Mix |
| <kbd>Shift</kbd>+<kbd>←</kbd> <kbd>→</kbd> | Fine-tune edges (`10 ms`) | <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all |
| <kbd>↑</kbd> <kbd>↓</kbd> | Nudge playhead (`1 s` / `50 ms` w/ Shift) | <kbd>T</kbd> / <kbd>Delete</kbd> | Trim / Delete selection |
| <kbd>L</kbd> | Toggle loop selection | <kbd>I</kbd> / <kbd>R</kbd> | Insert silence / Reverse |
| <kbd>[</kbd> / <kbd>]</kbd> | Set A / B loop points | <kbd>K</kbd> | Add marker at playhead |
| <kbd>N</kbd> / <kbd>P</kbd> | Next / Previous silence | <kbd>+</kbd> / <kbd>−</kbd> / <kbd>0</kbd> | Zoom in / out / fit |
| <kbd>M</kbd> | Mute main track | <kbd>Ctrl</kbd>+<kbd>O</kbd> / <kbd>Ctrl</kbd>+<kbd>E</kbd> | Open file / Export |

</details>

---

<div align="center">
  <sub>Built as a self-contained single-file web audio workstation · <b>Sonora Studio</b></sub>
</div>
