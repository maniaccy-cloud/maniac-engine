# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.94, 2026-11-29)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.94-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.94/ManiacEngine-0.94-windows-x64.zip) (78 MB) | `795473477264f25c70148d9e1a1dd46946e73cbffbde894f2aa39b56ef48f1ae` |
| Linux (x86-64) | [ManiacEngine-0.94-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.94/ManiacEngine-0.94-linux-x86_64.tar.gz) (94 MB) | `c3fd2ab3641f57534a70bab01ec7cb9b3ab1a7bdd87d6eb0ef91edbd99df0b33` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.94-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.94-macos.zip) (73 MB) | `e6217ade778127c405f5fe3a3e0be7679e7585011a50157804f90dbd914fdcf1` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.94.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.94/ManiacEngine-0.94.mapp) (93 MB) | `8eba1e4b23206755715f25da5106516e5a2989e85ddcad82e8cc99098b494d89` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Hardware ray tracing on Vulkan and DirectX 12 for Maniac RT (ray queries, DXR 1.1)
- ML Deformer: a skinned mesh learns from its own clips the shape dual-quaternion skinning keeps, on every renderer
- Niagara simulation stages: flocks and piles over a neighbour grid
- Low and Medium get the sun's shadows; the shade at Low is no longer deep blue; sunset sea, moonlit night, clean clouds at Low
- Fixes from four test games: characters turned by scripts keep walking, scripts see simulated keys and the pad, bots hold fire during the drop, no crash closing a crowd on Vulkan
- The Mannequin gets a fighter's set, swim, climb, glide, slide and roll
