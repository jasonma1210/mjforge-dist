# MJForge

A Windows game runtime manager for macOS on Apple Silicon. It assembles the required open-source runtime components into a controlled environment and helps you install and run Windows games and game-store clients.

## Requirements

- Apple Silicon (M-series) Mac
- A recent macOS with Rosetta 2
- ~2 GB free disk for runtime components

## Getting Started

See the full install guide for how to download the components, load them into the app, and launch a game:

- [Getting Started (English)](MJForge-Getting-Started-EN.md)
- [入门指南（中文）](MJForge-Getting-Started-CN.md)

## Download

Grab the app and the component packages from the [Releases](../../releases) page. The `release-manifest.json` lists the components and their checksums; `SHA256SUMS.txt` lets you verify file integrity.

## License

Runtime components are open-source (Wine, GStreamer, MoltenVK, Noto fonts, and others). See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for each component's copyright holder, license (SPDX), and source-availability information.

Vendor-licensed components (such as the Apple graphics component and Rosetta) are obtained by you through their official channels and are not distributed with this repository.
