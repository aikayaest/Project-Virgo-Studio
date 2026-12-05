# Virgo Studio — System Architecture

This document gives developers and coding agents a complete structural map of **Virgo Studio v2** so you can understand data flow, subsystem boundaries, and where to make changes without hunting through the entire codebase.

---

## 1. High-Level System Diagram

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                     React 19 + TypeScript UI (src/)                          │
│  useDawStore (project/UI) · usePlaybackStore (60 Hz playhead/meters)         │
│  useWorkspaceStore (docks/presets) · useDragStore (direct-object drag)       │
└───────────────────────────────────┬──────────────────────────────────────────┘
                                    │ Tauri v2 IPC (src/ipc/virgoBridge.ts)
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                 Tauri v2 Desktop Host (apps/virgo-desktop)                   │
│  main.rs · ai_producer.rs · studio_library.rs · visualizer_export.rs         │
│  diagnostics.rs · Named-Pipe MCP Listener · OS Credential Manager (DPAPI)    │
└───────────┬───────────────────────┬──────────────────────────┬───────────────┘
            │                       │                          │
            ▼                       ▼                          ▼
┌─────────────────────┐  ┌─────────────────────┐   ┌──────────────────────────┐
│ Unified Command     │  │ Real-Time Audio     │   │ Out-of-Process Plugins   │
│ Engine & Storage    │  │ Engine (WASAPI)     │   │ (virgo-plugins + ipc)    │
│                     │  │                     │   │                          │
│ virgo-session (61)  │  │ virgo-engine        │   │ virgo-plugin-host.exe    │
│ virgo-project       │  │   ├─ rt_bridge rtrb │   │   ├─ clap_host.rs        │
│   ├─ MySong.virgo/  │  │   ├─ meters (60 Hz) │   │   ├─ vst3_host.rs        │
│   ├─ history.sqlite │  │   ├─ midi (WinMM)   │   │   └─ editor_win32.rs     │
│   └─ watcher        │  │   └─ recorder (WAV) │   │ Shared-memory audio ring │
│ virgo-model         │  │ virgo-media + dsp   │   │ + Postcard control pipe  │
└───────────▲─────────┘  └─────────────────────┘   └──────────────────────────┘
            │
            │ Local Windows Named Pipe (zero open TCP ports, Allow/Deny consent)
            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│       Headless CLI & Stdio MCP Server (apps/virgo-cli + virgo-mcp)           │
│  8 JSON-RPC 2.0 meta-tools · inspect · commands · render · analyze · import  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. End-to-End Data Flows

### State Mutation Flow (UI, CLI, and MCP Share One Path)
1. **UI** calls `virgoBridge.execute(...)` (or **MCP agent** calls `command_run` / `command_tx_run` over the named pipe via `virgo-cli mcp --attach`).
2. `virgo-session::engine` validates parameters (`ParamType::Path` confinement, `AgentPermissionMode`, `expected_revision` optimistic concurrency), applies the mutation to `ProjectState`, and records an undoable history entry.
3. `virgo-project` atomically writes only changed JSON files into `MySong.virgo/` (with 450 ms debounced autosave and 750 ms self-write watcher suppression) and stores compressed snapshots in `.virgo/history.sqlite` (SQLite WAL).
4. `virgo-desktop` emits the updated snapshot back to React and pushes either:
   - a **lock-free `LiveParamUpdate`** (`TrackMixer`, `TrackAudible`, `MasterVolume`, `TrackSynth`, `TrackFx`, `MasterFx`) directly into the running audio graph without dropping voices or reverb tails, or
   - an **asynchronous `GraphRenderer` rebuild** swapped onto the WASAPI RT thread via `rtrb` (old processors are reclaimed off the RT thread).

### Live = Offline Audio Parity
Both real-time WASAPI playback (`virgo-engine`) and offline WAV/FLAC/MP3 export (`virgo-media`) execute the exact same `GraphRenderer` (`crates/virgo-media/src/renderer.rs`), `CompiledTempoMap` (`crates/virgo-model/src/lib.rs`), `AudioAssetCache`, and `virgo-dsp` processors.

### Out-of-Process Plugin Isolation
- `virgo-plugins::scanner` scans CLAP/VST3 plugins in parallel with a 24-hour crash quarantine cache.
- `virgo-plugins::supervisor` spawns isolated `virgo-plugin-host.exe` workers (`ByBinary`, `ByVendor`, or `PerInstance` grouping) communicating over lock-free `memmap2` shared-memory audio rings (`virgo-ipc::shm`) and Postcard control pipes (`virgo-ipc::protocol`).
- A 32-block hang watchdog detects crashes/hangs and auto-recovers the worker from its SHA-256 preset blob (`assets/blobs/<sha256>.bin`) in `< 1.5 s` without dropping the main DAW audio stream.

---

## 3. Rust Workspace Map (14 Crates)

### Library Crates (`crates/`)
| Crate | Key Modules | Responsibility |
| --- | --- | --- |
| `virgo-model` | `lib.rs`, `presets.rs`, `starter.rs`, `theory.rs` | Schema v2 `ProjectState`, `Track`, `Clip`, `CompoundChildClip`, `AutomationPoint.curve`, `CompiledTempoMap`, `TakeLane`/`CompRegion`, `PluginSlot`, 23 synth presets, 8 drum kits, music theory. |
| `virgo-project` | `layout.rs`, `fs_atomic.rs`, `blobs.rs`, `history.rs`, `watcher.rs` | Split-folder `MySong.virgo/` layout, `write_atomic_if_changed`, SHA-256 blob store, SQLite WAL revision history, `problems.txt` diagnostics, live filesystem watcher. |
| `virgo-session` | `commands.rs`, `engine.rs`, `assets.rs`, `vault.rs`, `visualizers.rs` | 61 typed `COMMAND_SPECS`, atomic transactions (`tx.begin/commit/rollback`), `AgentPermissionMode`, confined asset loader, Markdown/Obsidian Vault bridge (`visibility: private` guard), custom visualizer storage. |
| `virgo-mcp` | `pipe.rs`, `stdio.rs` | Local Windows named-pipe attach bridge and JSON-RPC 2.0 stdio MCP server exposing 8 compact meta-tools. |
| `virgo-dsp` | `synth.rs`, `sf2.rs`, `sampler.rs`, `fx.rs`, `biquad.rs`, `vocal_fx.rs`, `analyzer.rs` | Allocation-free 23-archetype PolyBLEP synth, `rustysynth` SF2 (+ RIFF odd-chunk normalizer), WSOLA time-stretch, Track/Bus/Master FX with sidechain & PDC, Auto-Tune/STFT denoiser/Voice Changer, BS.1770-4 LUFS + Mix Doctor. |
| `virgo-media` | `renderer.rs`, `decode.rs`, `encode.rs`, `comping.rs`, `daw_export.rs` | Unified `GraphRenderer` (including compound-clip expansion & equal-power audio crossfades), `symphonia` decoding, WAV/FLAC/320k MP3 encoding, multi-take comp flattener, `.mid`/`.dawproject`/`.virgodaw` export. |
| `virgo-engine` | `engine.rs`, `device.rs`, `rt_bridge.rs`, `processor.rs`, `meters.rs`, `midi.rs`, `recorder.rs` | WASAPI Shared/Exclusive audio backend, lock-free `rtrb` command/reclaim queues, 60 Hz atomic `MeterBank`, WinMM MIDI input + 30 s retrospective capture ring, 24-bit WAV disk-streaming recorder. |
| `virgo-vocals` | `pipeline.rs`, `runtime.rs`, `g2p.rs`, `cache.rs`, `harmony.rs`, `voicebank.rs`, `dsp.rs`, `formant.rs` | Pure-Rust DiffSinger ONNX singing (`ort` v2 CUDA 12 / DirectML / CPU), EN/JA/TR G2P, SHA-256 `.phrase_cache/`, multi-voicebank manager, diatonic harmony & 4-part choir stack generator. |
| `virgo-ipc` | `protocol.rs`, `shm.rs`, `transport.rs` | Shared-memory ring buffers and Postcard framing for out-of-process plugin workers. |
| `virgo-plugins` | `scanner.rs`, `supervisor.rs`, `bridge.rs` | Parallel 24h quarantine plugin scanner, isolation supervisor, hang watchdog, and `PluginSlotProcessor` bridge into `GraphRenderer`. |
| `virgo-interop` | `dawproject_import.rs`, `midi_import.rs`, `als_import.rs`, `flp_import.rs`, `report.rs` | Clean-room importers for `.dawproject`, `.mid`, Ableton `.als`, and FL Studio `.flp` with dropped-device warning reports. |

### Application Binaries (`apps/`)
| App | Key Modules | Responsibility |
| --- | --- | --- |
| `virgo-desktop` | `main.rs`, `ai_producer.rs`, `studio_library.rs`, `visualizer_export.rs`, `diagnostics.rs` | Tauri v2 desktop binary (`Virgo Studio.exe`), async `spawn_blocking` IPC handlers, DPAPI secrets (`keyring`), Dry/Wet AI Producer, Home/Trash/Covers/Templates/Presets library, FFmpeg/WebGL Visualizer MP4 export, rolling disk logs & panic crash reports, Ed25519 signed updater & single-instance guard. |
| `virgo-cli` | `main.rs` | Headless CLI & MCP attach client (`mcp`, `inspect`, `commands`, `migrate`, `render`, `analyze`, `devices`, `voicebanks`, `plugin`, `import`). |
| `virgo-plugin-host` | `main.rs`, `clap_host.rs`, `vst3_host.rs`, `editor_win32.rs`, `synthetic.rs` | Out-of-process 64-bit CLAP (`clack-host`) and VST3 (`vst3`) worker with floating Win32 HWND plugin editors and synthetic test plugins. |

---

## 4. Frontend Architecture (`src/`)

- **State Stores (`src/store/`):**
  - `useDawStore.ts` — Semantic project state, selection, undo/redo, active mode (`pro | play | vocal | visualizer`), themes, and coalesced IPC sync. **Always use `useShallow` or granular selectors** — never call bare `useDawStore()`.
  - `usePlaybackStore.ts` — High-frequency 60 Hz playhead beat & meter peaks, intentionally decoupled so playback ticks never re-render heavy studio panels.
  - `useWorkspaceStore.ts` — Modular dock zones, floating windows, dock lock, **6 workspace layout presets** (`default`, `sound_design`, `beatmaker`, `vocal_booth`, `mixing`, `minimal`), and Quick-Tools Rail config.
  - `useDragStore.ts` — Direct-object drag state for clips, tracks, notes, FX, and dock panels.
- **IPC Bridge (`src/ipc/virgoBridge.ts`):** Typed wrapper around Tauri v2 `invoke` and event listeners.
- **Four Native Studio Modes:**
  - **Pro Studio & Home (`src/components/`):** `StudioDockShell.tsx`, `ArrangementView.tsx`, `PianoRollView.tsx`, `StepSequencerView.tsx`, `MixerView.tsx`, `ClipPropertiesInspector.tsx`, `InstrumentInspector.tsx`, `PluginRackPanel.tsx`, `AiProducerPanel.tsx`, `ProjectHubView.tsx`, `StudioBrowserRail.tsx`, `PresetLibraryPanel.tsx`, `TakeCompingAndTempoPanel.tsx`, `SnapshotHistoryPanel.tsx`, `CommandPaletteModal.tsx`, `SettingsModal.tsx`.
  - **Play Mode (`src/components/PlayModeView.tsx`):** Drum pads `1–8`, scale-locked piano, 7-chord picker, and Append/Replace Pro Studio export.
  - **Vocal Studio (`src/vocal-studio/`):** `VocalStudioModeView.tsx` + `VocalNoteCanvas.tsx` (note/syllable canvas, pitch/vibrato SVG curves, DiffSinger synthesis & routing).
  - **Visualizer Studio (`src/visualizer/`):** `VisualizerModeView.tsx`, `webglRenderer.ts`, `builtinScenes.ts`, `lyricCatalog.ts`, `lyricRenderer.ts`, `LyricTimelineRack.tsx`, `SandboxedCustomCanvas.tsx`, `frameBuilder.ts`.

---

## 5. "Where to Edit What" Cheat Sheet

| Task | Primary Files |
| --- | --- |
| Add a new typed UI / CLI / MCP command | `crates/virgo-session/src/commands.rs` (spec) → `crates/virgo-session/src/engine.rs` (handler) → `src/ipc/virgoBridge.ts` (if desktop shortcut needed) |
| Add a new Project / Track / Clip field | `crates/virgo-model/src/lib.rs` (use `#[serde(default)]` for backward compatibility) → `src/types/daw.ts` |
| Add or tune a DSP synth / FX module | `crates/virgo-dsp/src/synth.rs` or `fx.rs` → wire in `crates/virgo-media/src/renderer.rs` → expose controls in `ClipPropertiesInspector.tsx` / `InstrumentInspector.tsx` |
| Add a new automation target | `crates/virgo-media/src/renderer.rs` (block-rate evaluation) + `src/components/AutomateParamMenu.tsx` |
| Add a new Visualizer GLSL scene or lyric engine | `src/visualizer/builtinScenes.ts` + `webglRenderer.ts` or `lyricCatalog.ts` + `lyricRenderer.ts` |
| Add a Home Hub / Trash / Preset library action | `apps/virgo-desktop/src/studio_library.rs` → register command in `apps/virgo-desktop/src/main.rs` → `src/ipc/virgoBridge.ts` |

---

## 6. Core Invariants (Do Not Break)

1. **Zero allocations or locks on the WASAPI audio thread:** Everything inside `virgo-engine` RT callbacks and `virgo-dsp` audio rendering must be allocation-free; drop old state off-thread via `rtrb` reclaim rings and use `try_lock` for plugin bridges.
2. **Never block the Tauri main GUI thread:** Heavy desktop commands (rendering, scanning, imports, AI Producer HTTP, vocal synthesis) must run inside `async` `tauri::async_runtime::spawn_blocking`.
3. **React Rules of Hooks & Selector Isolation:** Never place hooks after early `return` statements; never subscribe to the whole `useDawStore()` object in components.
4. **Security & Privacy:** Keep `unsafe_code = "forbid"`, `ParamType::Path` confinement, `visibility: private` Markdown Vault filtering, Windows DPAPI `keyring` for secrets, and zero open localhost TCP ports.
5. **100% MIT Clean-Room:** No GPL/LGPL/AGPL code and no proprietary VST2/ASIO SDKs.
