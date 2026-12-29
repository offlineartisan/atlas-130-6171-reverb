# atlas-130-6171-reverb

**Parallel chambers** · Switch between two chamber algorithms.

![Atlas 130 Parallel chambers CLAP editor with Topology, Decay, Diffuse and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [unicornsasfuel/6171_reverb](https://github.com/unicornsasfuel/6171_reverb) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Pure Faust recreation of classic 1961 & 1971 Schroeder-era algorithmic reverb topologies

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-130-6171-reverb/releases) page:

- **Linux (`x86_64`)**: `atlas-130-6171-reverb-linux-x86_64.clap.tar.gz` — extract `atlas-130-6171-reverb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-130-6171-reverb-macos-arm64.clap.tar.gz` — extract `atlas-130-6171-reverb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=130 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_130_6171_reverb.so` to `atlas-130-6171-reverb.clap`.
On macOS, package `target/release/libatlas_130_6171_reverb.dylib` into `atlas-130-6171-reverb.clap/Contents/MacOS/atlas-130-6171-reverb`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
