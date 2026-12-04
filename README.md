# Strata Runner

> **Community edition** · Windows-friendly · Built on an open-source project

**Community fork of [Niko1221/Strata](https://github.com/Niko1221/Strata)** — run frontier-class local LLMs on any consumer hardware with a one-click install: Strata inference engine, OpenAI/Anthropic-compatible API on localhost, optional image input.

## What this fork adds

- 📦 **Fully portable runner** — engine, CUDA runtime and WebUI in one zip. Extract, run `StrataRunner.exe`, open the browser. No installer chain, no PATH edits.
- 🧮 **Auto model picker** — scans your VRAM/RAM and recommends exact quantizations (GGUF/FP8) that fit, with expected tokens/sec.
- 🌐 **Drop-in API compatibility** — serves OpenAI *and* Anthropic message formats on `localhost:8817`, so existing apps and agents work unchanged.
- 🖼️ **Image input made simple** — vision-capable models get a drag-and-drop image tab in the bundled WebUI.
- 🔄 **Model hot-swap** — switch models without restarting; previous model unloads as the next loads.

## Local LLMs are mainstream now

Everything stays on your machine. No cloud, no telemetry, no API keys — just hardware and open weights.

| Hardware | Recommended model class | Speed |
|---|---|---|
| RTX 3060 12 GB | ~8B class, Q4 | ~40 tok/s |
| RTX 4070 Ti 12 GB | ~14B class, Q4 | ~35 tok/s |
| RTX 4090 / 5080 16 GB+ | ~30B class, Q4/FP8 | ~25 tok/s |
| CPU-only (32 GB RAM) | ~8B class, Q4 | ~8 tok/s |

## Getting started

### Portable (recommended)

1. Download `strata-runner-portable-win-x64-cuda12.8.zip` from the repository’s Releases page.
2. Extract and run `StrataRunner.exe` — the engine starts and opens the WebUI at `http://localhost:8817`.
3. Use the auto model picker to download a model. Chat.

### Installer

`Strata-Runner-Setup-x64.exe` for a standard install with Start-menu shortcuts and optional service mode (always-on local API for your agents).

### CPU-only build

`strata-runner-portable-win-x64-cpu.zip` — no CUDA required.

## License & attribution

Same license as upstream. Original Strata by [@Niko1221](https://github.com/Niko1221/Strata). Unofficial fork — not affiliated with the upstream author or any model vendor. Model licenses apply to downloaded weights.
