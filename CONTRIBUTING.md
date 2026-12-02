# Contributing to Live Companion (Interview Agent)

Useful contributions include reproducible bug reports, focused fixes, documentation corrections, and improvements tested on the affected platform. Follow the [code of conduct](CODE_OF_CONDUCT.md).

## Before starting

- Search [existing issues](https://github.com/davytheprogrammer/interview-agent/issues) and pull requests before opening another one.
- Use the bug report or feature request form. For a larger feature, dependency change, or redesign, discuss the approach in an issue before building it.
- Report vulnerabilities privately using [SECURITY.md](SECURITY.md).
- Keep each pull request focused on one problem. Avoid unrelated cleanup, generated binaries, and broad formatting changes.

## Development setup

The app uses React and TypeScript for the interface, Rust and Tauri 2 for native behavior, and Python for audio capture and transcription. Windows and Linux need separate native verification.

Install Git, Node.js 22.12 or newer, npm, the current stable Rust toolchain, and the [Tauri platform prerequisites](https://v2.tauri.app/start/prerequisites/). The current Vite dependency requires Node.js `^20.19.0 || >=22.12.0`. Rust must support edition 2024.

Fork the repository, clone your fork, and create a branch from `main`. From the repository root:

```sh
npm ci
npm run tauri dev
```

For interface-only work, `npm run dev` starts Vite. Native commands, audio, credential storage, and screen capture require the Tauri app. The Tauri development command builds the interface and serves its preview; restart it after frontend changes when using that path.

For live transcription, set up Python before starting capture:

- **Linux:** create `.venv` with `python3 -m venv .venv`, then run `.venv/bin/python -m pip install websockets`. The development runtime uses `.venv/bin/python`. Install the PulseAudio utilities (`pactl` and `parec`) and use a working PulseAudio or PipeWire PulseAudio service.
- **Windows:** development capture needs a Python runtime at `resources/windows/python/python.exe`. Install `soundcard`, `numpy`, `websockets`, and `cffi` into that interpreter. The current native file-existence check does not resolve the fallback `python` through PATH, so a system Python installation alone is insufficient.
- Enter your own provider credentials in Settings. The current worker streams audio to Meta Muse and needs a working Meta key and network access; a successful local build does not verify that service.

[BUILDING.md](BUILDING.md) documents packaging commands. Resource staging still includes legacy Vosk components and has additional Python 3.10 and platform-tool requirements; it is not required for an interface-only change.

## Project layout

- `src/`: React interface, state, and styles.
- `src-tauri/src/`: native commands, providers, capture, transcription lifecycle, and storage.
- `scripts/`: transcription worker, Windows audio helper, and resource preparation.
- `tests/`: Python checks and audio fixtures.
- `src-tauri/tauri.*.conf.json`: platform packaging configuration.

## Checking a change

Run the checks relevant to your change from the repository root:

```sh
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
python3 tests/test_windows_audio.py
git diff --check
```

On Windows, use `python` instead of `python3` if that is your interpreter command. The audio-routing tests use mocks; they do not exercise a real Windows device.

For packaging changes, `python3 tests/test_package_resources.py` requires both platforms' resources to be staged using `scripts/prepare_resources.sh all` on a Linux build host. That script downloads models and runtimes. Do not run it just to check a documentation change.

`tests/test_transcription_worker.py` and `tests/test_continuous_transcription.py` target the previous Vosk worker and its event contract. The current worker uses Meta Muse; those scripts are not reliable regression checks for it until updated. Do not report them as evidence that live transcription works.

For changes to capture, providers, credentials, or session handling, also exercise the affected flow in the native app: start and stop capture, switch modes, handle denied permissions or a disconnected device, and check cancellation and error states. Verify Privacy Stop and key removal when relevant. Record the OS, provider/model, steps, and outcome without sharing credentials or private conversation data. Screen-share exclusion must be checked with the actual meeting application; it is not guaranteed by a build or mock test.

## Pull requests

Target `main` and complete the pull request template. Explain the problem, the resulting behavior, and how you verified it. Include screenshots for visible changes, using synthetic or redacted content. List skipped checks and known failures with reasons; distinguish automated checks from real device or provider tests.

Follow the surrounding code style. Add a focused regression test when fixing behavior that can be tested reliably. Update documentation when setup, configuration, or behavior changes. Include lockfile updates when dependencies change, and preserve third-party notices when adding or redistributing components.

Never commit API keys, tokens, local databases, recordings, private transcripts, or unredacted screenshots. Review the diff before submitting it.

## License

By submitting a contribution, you agree that your contribution may be distributed under the project's [MIT License](LICENSE). Only contribute material you have the right to share. Third-party code and assets must retain their own licenses and attribution; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
