# atlas-120-jeskolabuzzvst

**Tracker machine** · Sequence a bit-reduced tracker voice.

![Atlas 120 Tracker machine CLAP editor with Transpose, Pulse, Crunch and Slide controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [aleph-void/JeskolaBuzzVST](https://github.com/aleph-void/JeskolaBuzzVST) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Windows VST3 wrapper bringing classic Jeskola Buzz tracker machines into modern DAWs

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-120-jeskolabuzzvst/releases) page:

- **Linux (`x86_64`)**: `atlas-120-jeskolabuzzvst-linux-x86_64.clap.tar.gz` — extract `atlas-120-jeskolabuzzvst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-120-jeskolabuzzvst-macos-arm64.clap.tar.gz` — extract `atlas-120-jeskolabuzzvst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=120 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_120_jeskolabuzzvst.so` to `atlas-120-jeskolabuzzvst.clap`.
On macOS, package `target/release/libatlas_120_jeskolabuzzvst.dylib` into `atlas-120-jeskolabuzzvst.clap/Contents/MacOS/atlas-120-jeskolabuzzvst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
