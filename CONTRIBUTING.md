# Contributing to Virgo Studio

Thank you for your interest in **Virgo Studio**! Right now, Virgo Studio is an early-alpha project primarily built and tested by one person — **community testers, musicians, and pull requests are genuinely welcome and hugely appreciated.**

You don't need to be a Rust or DSP expert to make a big impact.

---

## 1. Ways to Help (No Coding Required)

### Test the Alpha & Report Bugs
Real-world usage is the #1 thing Virgo Studio needs right now. Try making a short track, loading your favorite 64-bit CLAP/VST3 plugins, synthesizing vocals in Vocal Studio, or exporting a Visualizer MP4 — and tell us what breaks or feels awkward.

When filing a **[GitHub Issue](https://github.com/aikayaest/Project-Virgo-Studio/issues)**:
1. Open **Settings → Diagnostics & Logs** inside Virgo Studio and click **Export / Copy Sanitized Bug Report Bundle** (it automatically strips API keys and personal secrets while keeping crash backtraces and logs).
2. Describe what you were doing and the exact steps to reproduce the issue.
3. Mention your Windows version, audio device/mode (WASAPI Shared/Exclusive), and any third-party plugin involved.

### Share UX Feedback, Presets & Ideas
- Tell us where the UI feels confusing for beginners or slower than your usual DAW workflow.
- Suggest or contribute original MIT/CC0 synth presets, starter templates, or Visualizer GLSL scenes.

---

## 2. Contributing Code (Pull Requests)

### Great Areas to Jump In
- **Bug fixes & stability:** Fixing UI edge cases, audio/MIDI timing quirks, undo/redo glitches, or crash reports from Issues.
- **CLAP / VST3 plugin compatibility:** Testing popular free/commercial 64-bit plugins and improving host compatibility in `apps/virgo-plugin-host` & `crates/virgo-plugins`.
- **UI & UX polish:** Refining Pro Studio, Play Mode, Vocal Studio, Visualizer Studio, themes, and accessibility in `src/`.
- **Visualizer scenes & lyric engines:** Adding pure-GLSL shader scenes or kinetic typography engines in `src/visualizer/`.
- **Docs & tutorials:** Improving `README.md`, `SETUP.md`, `AGENTS.md`, or the in-app Beginner's Guide.

### Local Development Setup (Windows 10/11)
Prerequisites: **Git**, **Rust (stable MSVC + VS Build Tools C++)**, and **Node.js 18+ LTS**.

```powershell
git clone https://github.com/YOUR_USERNAME/Project-Virgo-Studio.git
cd Project-Virgo-Studio
powershell -ExecutionPolicy Bypass -File .\setup.ps1 -NoLaunch -SkipVoicebank -SkipOrchestra
```

For fast frontend iteration, run `npm.cmd run dev:vite`, or build the full desktop app with `npm.cmd run build`. See [ARCHITECTURE.md](ARCHITECTURE.md) for the full system & module map, [SETUP.md](SETUP.md) for all flags, and [AGENTS.md](AGENTS.md) for MCP/agent workflows.

### Pull Request Workflow
1. **Fork** the repository and create a descriptive branch from `main` (e.g., `fix/piano-roll-snap` or `feat/visualizer-crt-scene`).
2. Keep each PR focused on one bug fix or feature so it's easy to review and test.
3. **Run the full verification suite before opening your PR:**
   ```powershell
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   npm.cmd run typecheck
   npm.cmd run build:renderer
   ```
4. If your PR changes user-facing behavior, add a concise entry under `CHANGELOG.md`.
5. Open a Pull Request against `main` with a clear summary of what changed and how you tested it (screenshots or short clips are awesome for UI/Visualizer changes).

---

## 3. Project Standards & Guardrails

To keep Virgo Studio fast, safe, and legally clean for everyone, all PRs must follow these rules:

- **100% MIT Clean-Room License:** Never copy or vendor GPL/LGPL/AGPL code or proprietary SDKs (no VST2, no Steinberg ASIO SDK). All contributed code is licensed under [MIT](LICENSE).
- **Rust Safety & Lints:** Keep `unsafe_code = "forbid"` in workspace crates and pass `cargo clippy --workspace --all-targets -- -D warnings` with zero warnings.
- **Security & Privacy:** Never reintroduce open localhost TCP servers or plaintext secret files (secrets use Windows Credential Manager via `keyring`, and MCP runs exclusively over a local Windows named pipe with user consent).
- **Encoding & Formatting:** Use UTF-8 **without BOM** for Rust, TypeScript, JSON, and Markdown files; keep `.ps1` scripts pure ASCII.
- **Keep Personal/Runtime Data Untracked:** Never commit `projects/`, `exports/`, `target/`, `dist/`, `.env`, `.virgo-secrets.json`, or downloaded runtime assets (`assets/voicebanks/`, `assets/soundfonts/*.sf2`, `assets/samples/`).
- **Branding:** Use **Virgo Studio** in user-facing UI and docs, and avoid competitor-style naming in UI copy.

---

## Need Help Getting Started?

Not sure where to start or want to check if an idea fits the roadmap before coding? Open a **[GitHub Issue](https://github.com/aikayaest/Project-Virgo-Studio/issues)** and say hello!
