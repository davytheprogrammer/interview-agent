# Interview Agent: AI Interview and Meeting Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/davytheprogrammer/interview-agent)](https://github.com/davytheprogrammer/interview-agent/releases/latest)
[![Built with Tauri 2](https://img.shields.io/badge/Built_with-Tauri_2-24C8D8.svg)](https://v2.tauri.app/)

**Interview Agent** is an open-source AI interview assistant with real-time transcription, coding help, and screenshot analysis. The desktop app, **Live Companion**, keeps contextual suggestions in a floating window alongside your meeting or editor. It is built with Tauri, Rust, React, and TypeScript for Windows and Linux.

**[Download the latest release](https://github.com/davytheprogrammer/interview-agent/releases/latest)** · [Getting started](#getting-started) · [Contribute](CONTRIBUTING.md) · [Report a bug](https://github.com/davytheprogrammer/interview-agent/issues/new?template=bug_report.yml)

## What it does

| Mode | Input | Result |
| --- | --- | --- |
| **Meeting** | Computer output audio, transcribed through Meta Muse Voice Transcribe | Conversational suggestions with recent question context and follow-up handling |
| **Coding** | A typed question or microphone input, with optional context | Code explanations, debugging help, and suggested solutions |
| **Screenshot** | A screen capture and optional question | Visual explanations of code, questions, or diagrams, with follow-up prompts for the same capture |

- **Floating teleprompter:** an always-on-top window with wide Meeting and Screenshot layouts, a compact Coding view, and adjustable opacity.
- **Live speech-to-text:** Windows WASAPI capture and Linux PulseAudio/PipeWire capture feed the transcription worker. Meeting mode uses computer output; Coding mode can use the microphone.
- **Multiple AI providers:** choose Gemini, Together AI, Rax AI, Meta Muse, or NVIDIA in Settings and test a connection.
- **Conversation context:** recent turns help handle follow-up questions and speech split across short pauses.
- **Capture controls:** start listening explicitly, use Privacy Stop to stop capture, and inspect available audio sources in Settings.
- **OS credential storage:** provider keys are stored through the operating system keyring.

Response times depend on the provider, model, network, and request. Windows capture exclusion is an OS request, not a guarantee that a meeting or recording application will hide the window.

<p align="center">
  <img src="docs/screenshots/pelt-desktop-linux.png" alt="Interview Agent Live Companion Linux desktop interface with Meeting, Coding, and Screenshot tabs" width="440">
</p>

*Linux desktop snapshot from an earlier build. Current builds also include wider layouts and opacity controls.*

## Downloads

| Platform | Release | Download |
| --- | --- | --- |
| Windows x64 | [v0.2.0-windows](https://github.com/davytheprogrammer/interview-agent/releases/tag/v0.2.0-windows) | [Installer](https://github.com/davytheprogrammer/interview-agent/releases/download/v0.2.0-windows/Live.Companion_0.2.0_x64-setup.exe) · [Standalone executable](https://github.com/davytheprogrammer/interview-agent/releases/download/v0.2.0-windows/LiveCompanion.exe) |
| Linux amd64 | [v0.1.0-linux](https://github.com/davytheprogrammer/interview-agent/releases/tag/v0.1.0-linux) | [Debian package](https://github.com/davytheprogrammer/interview-agent/releases/download/v0.1.0-linux/Live.Companion_0.1.0_amd64.deb) |

The Linux package is an older release and does not imply feature parity with Windows or the current `main` branch. A standalone Windows executable may still need external runtimes; use the installer first. See [all releases](https://github.com/davytheprogrammer/interview-agent/releases) for release notes and available assets.

## Getting started

1. Install a release for your platform and open **Live Companion**.
2. Open **Settings**, select a provider, enter your own API key, and test the connection.
3. Add a **Meta Muse** key for live transcription. The current audio worker requires it even when another provider generates answers.
4. Check computer audio or microphone access in Settings, then select Meeting, Coding, or Screenshot.
5. Start listening or submit a question. Use **Privacy Stop** when you want capture to end.

For screenshot analysis, configure Gemini or Meta credentials. The current implementation can fall back between these providers when both are configured. Text generation can also fall back to another configured provider when the selected one fails.

## AI providers

| Provider | Integration in the current source |
| --- | --- |
| Google Gemini | Text generation and screenshot analysis, with configured model fallbacks |
| Together AI | Text generation through its chat completions API |
| Rax AI | Text generation using `rax-4.0` |
| Meta Muse | Muse Spark for text and screenshot analysis; Muse Voice Transcribe for live speech |
| NVIDIA | Text generation through NVIDIA's API using `poolside/laguna-xs-2.1` |

Provider access, model availability, and usage charges are controlled by each service. Check [provider.rs](src-tauri/src/provider.rs) and [transcribe.py](scripts/transcribe.py) for the configured models and endpoints. This repository does not include API credentials or promise free provider usage.

## Build from source

Install Node.js 22.12 or newer, npm, the current stable Rust toolchain with edition 2024 support, and the [Tauri platform prerequisites](https://v2.tauri.app/start/prerequisites/).

```sh
git clone https://github.com/davytheprogrammer/interview-agent.git
cd interview-agent
npm ci
npm run tauri dev
```

Audio capture also needs the platform-specific Python runtime and dependencies described in [CONTRIBUTING.md](CONTRIBUTING.md#development-setup). A frontend build alone does not provide native capture or provider access.

For a frontend check:

```sh
npm run build
```

For native tests:

```sh
cargo test --manifest-path src-tauri/Cargo.toml --locked
```

Read [BUILDING.md](BUILDING.md) for resource staging and Linux/Windows packaging commands, and [CONTRIBUTING.md](CONTRIBUTING.md#checking-a-change) for test limitations. Packaging still includes legacy Vosk resources; the current live transcription worker uses Meta Muse.

## How it works

```text
React + TypeScript interface
        │ Tauri commands and events
        ▼
Rust desktop core
        ├── Python audio worker ──► Meta Muse transcription
        ├── Provider adapters ────► AI text and vision services
        ├── Native screen capture and window controls
        └── OS keyring and local SQLite storage
```

The interface lives in `src/`, native behavior in `src-tauri/src/`, and the audio worker and packaging helpers in `scripts/`. Windows and Linux have separate capture and packaging paths.

## Privacy and screen sharing

Live audio is transmitted to Meta Muse during transcription. Questions, conversation context, and captured screenshots are sent to the configured services for processing, including fallback providers when applicable. Provider keys are stored through the OS credential store; never paste them into issues, logs, or screenshots.

Windows can request capture exclusion, but screen-sharing behavior depends on the OS and the meeting or recording application. Test your actual setup before relying on it. The maintainer has reported using the Windows app during Micro1 and Turing interviews with screen sharing enabled; that is a maintainer report, not an endorsement or a guarantee for other setups.

Report vulnerabilities privately through [SECURITY.md](SECURITY.md).

## Frequently asked questions

### Is Interview Agent free and open source?

The source code is available under the [MIT License](LICENSE). You supply your own provider credentials, and provider usage may incur charges.

### Can it work offline?

The current AI responses and live transcription require external services and a network connection. Bundled legacy speech resources do not make the current worker an offline transcription engine.

### Is this a Cluely alternative?

Interview Agent is an independent open-source option for people exploring Cluely alternatives. Its focus is a floating meeting assistant, coding help, and screenshot analysis. It is not affiliated with Cluely.

### Why does the app say Live Companion?

**Interview Agent** is the repository name; **Live Companion** is the desktop app name and appears in the interface and installer filenames.

## Contributing and support

Start with the [contributing guidelines](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md). Reproducible bug reports, documentation fixes, and tests on real Windows or Linux devices are useful contributions.

- [Report a bug](https://github.com/davytheprogrammer/interview-agent/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/davytheprogrammer/interview-agent/issues/new?template=feature_request.yml)
- [Read the security policy](SECURITY.md)

Maintained by [Davis Ogega (@davytheprogrammer)](https://github.com/davytheprogrammer) and contributors. If the project is useful, star the repository to keep track of it.

## License

[MIT](LICENSE). Bundled components retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
