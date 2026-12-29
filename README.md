# atlas-120-jeskolabuzzvst

**Tracker machine** · Sequence a bit-reduced tracker voice.

![Atlas 120 Tracker machine Scandinavian Portable CLAP editor with Transpose, Pulse, Crunch and Slide controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [aleph-void/JeskolaBuzzVST](https://github.com/aleph-void/JeskolaBuzzVST) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Windows VST3 wrapper bringing classic Jeskola Buzz tracker machines into modern DAWs

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-120-jeskolabuzzvst/releases) page:

- **Linux (`x86_64`)**: `atlas-120-jeskolabuzzvst-linux-x86_64.clap.tar.gz` — extract `atlas-120-jeskolabuzzvst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-120-jeskolabuzzvst-macos-arm64.clap.tar.gz` — extract `atlas-120-jeskolabuzzvst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
