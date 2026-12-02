# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.99.1, 2026-12-02)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.99.1-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99.1/ManiacEngine-0.99.1-windows-x64.zip) (113 MB) | `659c38f849b37520fc03272a19b06fca821104a0b279e5cd68b69bf5e8182499` |
| Linux (x86-64) | [ManiacEngine-0.99.1-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99.1/ManiacEngine-0.99.1-linux-x86_64.tar.gz) (129 MB) | `7947db025fce0f0b8f8a5907001f50475c68e28710a09141f66d1923724ca370` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.99.1-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.99.1-macos.zip) (83 MB) | `345a2e72cd426b9ae109d3bedb098b3b14fb3c6a12386b7b0fdb12561cd6de50` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.99.1.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99.1/ManiacEngine-0.99.1.mapp) (127 MB) | `850bba6ca4ba02d12a17aa4118dd1854d94ee134b5bf5563054a6777c634af7e` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Characters: eye colours visible in any glTF viewer, eyes aimed through the lids, a parted short cut with Wave, three hair LODs in one GLB, two sample recipes
- Multiplayer: idle players are disconnected after 300 s (configurable), and Tab → Report player saves a report on the server
- Direct3D 12 / Vulkan: water uses OpenGL's levels of detail (16× fewer triangles on Medium); Probe GI skips the unused volume
- Web: files with spaces, Greek or # load; clear error messages; the loop follows the browser's frames
