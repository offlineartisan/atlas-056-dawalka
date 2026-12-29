# atlas-056-dawalka

**Glass currents** · Blend drifting noise and resonant clusters.

![Atlas 056 Glass currents CLAP editor with Shards, Drift, Air and Shimmer controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [pcixmix/DAWalka](https://github.com/pcixmix/DAWalka) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Stable Audio 3 text-to-audio DAW plugin (macOS MLX)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-056-dawalka/releases) page:

- **Linux (`x86_64`)**: `atlas-056-dawalka-linux-x86_64.clap.tar.gz` — extract `atlas-056-dawalka.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-056-dawalka-macos-arm64.clap.tar.gz` — extract `atlas-056-dawalka.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=56 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_056_dawalka.so` to `atlas-056-dawalka.clap`.
On macOS, package `target/release/libatlas_056_dawalka.dylib` into `atlas-056-dawalka.clap/Contents/MacOS/atlas-056-dawalka`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
