# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.98, 2026-12-01)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.98-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.98/ManiacEngine-0.98-windows-x64.zip) (105 MB) | `7efa52d8f02a1e31cd9a52f4157cb8b42db2782e3dc05aa7aefb7cd84ef9ebad` |
| Linux (x86-64) | [ManiacEngine-0.98-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.98/ManiacEngine-0.98-linux-x86_64.tar.gz) (121 MB) | `d55b9e361988b2529d2cbfe147cbcce22c49d5a9340dc3ad3cb052af27004de2` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.98-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.98-macos.zip) (83 MB) | `63ea1a0a2173168f5fc12d0200537a26b24910474e2958d9c22c99684262cbad` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.98.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.98/ManiacEngine-0.98.mapp) (119 MB) | `21ed128d3672d789ee74a76ebd2c398e65eaa5e34109a7e5e3e63962db15b061` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Vulkan / DX12: probe GI, far shadows and Sun Scattering like OpenGL
- glTF / GLB LODs from the mesh extras
- Fixed a crash with some model animations
- OpenGL stays the default; Vulkan / DX12 can be slower in big games
