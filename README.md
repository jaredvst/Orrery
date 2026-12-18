# Orrery

> A standalone, AI-native Digital Audio Workstation (DAW) built with C++20 and JUCE 9.

## Capabilities

### Audio Engine & Multicore Graph
- **Real-Time Safe Audio Callback:** Zero heap allocations, zero locks, zero disk I/O, and zero model inference on the audio thread.
- **Dependency-Aware Multicore Processing:** Parallel graph scheduler with deterministic rendering (`0.0` sample difference between 1-worker and 8-worker execution).
- **Exact Plugin Delay Compensation (PDC):** Sample-accurate latency compensation across parallel routes, sends, sidechains, and isolated plugin workers.
- **Unbounded Project Scale:** No arbitrary limits on playlist lanes, mixer inserts, instruments, patterns, effect slots, or routing—bounded only by system resources.
- **Surround & Multi-Bus Routing:** Full surround bus support, sidechaining, and flexible mixer routing.

### Plugin Hosting & Isolation
- **VST3 & CLAP Hosting:** Native support for VST3 and CLAP plugins on a unified scan, automation, modulation, state, and PDC pipeline.
- **Out-of-Process Plugin Isolation:** Dedicated worker processes (`WindowsPluginWorker` / `PluginAudioWorker`) with automatic crash recovery so a misbehaving plugin never takes down your session.
- **Advanced Plugin Browser:** Favorites, recent/frequent tracking, custom folders, multi-category tags, custom names, search/filter, presets, and drag-and-drop chain presets.

### Built-In Version Control
- **Persistent Session History:** Searchable history across sessions with named snapshots and branches.
- **Selective Object Restore:** Restore individual clips, patterns, instruments, plugin states, mixer strips, or automation curves without reverting unrelated work.
- **Content-Addressed Incremental Storage:** Never duplicates audio files; includes automatic crash recovery and explicit conflict resolution.

### (PLANNED) Universal DAW Interchange
- **FL Studio (`.flp`)** and **Ableton Live (`.als`)** editable import/export, plus **DAWproject** support.
- Preserves placements, MIDI, routing, automation, tempo maps, plugin state, and clip edits, with detailed compatibility reports and optional rendered-audio fallbacks.
- **Portable Project Archives:** Export self-contained ZIP archives with dependency manifests and optional rendered substitutes.

### Universal Modulation
- **Many-to-Many Routing:** Route any modulation source to any suitable parameter, including modulator-of-modulator chains.
- **Rich Source Library:** LFOs, envelopes, audio amplitude, frequency bands, transients, MIDI note/velocity, MPE, math, and random sources.
- **Per-Route Shaping:** Independent depth, polarity, smoothing, range, and curve controls with deterministic, sample-accurate rendering and feedback protection.

### Native DSP & Advanced Audio Editing
- **Native Processors:** Parametric/linear-phase/spectral EQ (`EqProcessor`), multi-voice sampler (`SamplerProcessor`), texture/room-tone generator (`TextureProcessor`), and transparent limiting (`OrreryLimiter`).
- **Pitch & Timing Editing:** Monophonic and polyphonic note/pitch editing, timing/formant/amplitude/vibrato control, vocal alignment, and chord-aware correction.
- **Non-Destructive Clip Processing:** Per-clip effect chains, automation, and modulation with Make Unique, split, duplicate, and trim.
- **Professional Metering:** Integrated LUFS, true peak, spectrum, phase, and mix diagnosis.

### Neural Audio & AI-Native Architecture
- **One Command Layer & Built-In MCP Server:** Every DAW operation is a named, versioned command with a machine-readable schema, validation, atomic transactions (all-or-nothing, single undo step, dry-run diff), and stable persisted object IDs.
- **Offline Render & Analysis Loop:** Agents can render tracks, time ranges, or arrangements offline and inspect levels, LUFS, spectrum, onsets, and pitch.
- **Local Neural Audio Tools:** Stem separation and Audio-to-MIDI transcription (monophonic, polyphonic, and drums with GM mapping) running on background job queues with GPU/CPU fallback.
- **Embedded Knowledge Base:** Built-in SQLite FTS5 offline manual and assistant knowledge pack.

### Hardware, Sync & Customizable UI
- **Hardware Integration:** MIDI learn for any parameter, controller profiles, feedback, MCU/HUI support, external instruments/effects with measured latency, MIDI clock, and Link.
- **Customizable Hybrid UI:** JUCE + WebView2 interface with dockable, detachable, resizable panels, custom themes, density, typography, shortcuts, macros, and high-DPI/multi-monitor support.

---

## Architecture Benchmarks

Measured on the release architecture benchmark suite (`bench-architecture-baseline.json`):

| Benchmark | Workload | Result |
| :--- | :--- | :--- |
| **RT Automation (129 tracks)** | 188 blocks, real-time callback | **95.76 µs** mean (`101.40 µs` p95, **0** RT allocations) |
| **Multicore Parallel Graph** | 1 worker vs. 8 workers | **75.82 µs** (1w) → **42.77 µs** (8w) · `0.0` max sample diff |
| **Native EQ (`EqProcessor`)** | 12-band IIR (1s audio) | **9.57 ms** |
| **Native EQ (Spectral)** | 8-band spectral (1s audio) | **29.62 ms** |
| **Native EQ (Linear Phase)** | 10× kernel rebuilds | **1.46 ms** |
| **Native Sampler** | 16 voices (1s audio) | **84.33 ms** (`0.10 ms` idle over 2s) |
| **Command Core** | 200× read-only / 50× mutate | **15.12 µs/call** (read) · **198.43 µs/call** (mutate) |
| **Project Store (VC)** | Restore 68 versions | **48.80 ms** (`302.16 ms` for 10× commits) |
| **Waveform Peak Query** | 20× zoomed-out 1500px queries | **0.16 ms** |
| **MIDI Seek & Choke** | 10k-event `setSong` / 200× seek flush | **1.56 ms** / **5.03 ms** |

---

## Tech Stack

- **Language:** C++20
- **Framework:** JUCE 9
- **UI:** Native JUCE + WebView2
- **Storage & Search:** Embedded SQLite 3.55.0 (FTS5)
- **Plugin Formats:** VST3, CLAP
- **Audio Backends:** Windows ASIO / WASAPI

---

## Building from Source (Windows)

```powershell
cmake -S apps/Orrery -B build/OrreryDAW -G "Visual Studio 17 2022" -A x64
cmake --build build/OrreryDAW --config Release --target OrreryDAW
```

The compiled executable is output to:

```text
build/OrreryDAW/OrreryDAW_artefacts/Release/Orrery.exe
```
