# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.99, 2026-12-02)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.99-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99/ManiacEngine-0.99-windows-x64.zip) (113 MB) | `f1eb1f8e8d7d6375ba899829a1cdadb24a3a78fdf9417b97f06175bc77229b8d` |
| Linux (x86-64) | [ManiacEngine-0.99-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99/ManiacEngine-0.99-linux-x86_64.tar.gz) (129 MB) | `e994207dd62d0898eabf5c4959207ba19d099f0fb078427a5220721f458cca4a` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.98-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.98-macos.zip) (83 MB) | `f263f88f5733a4795bdcd112d5aca3eb0ac2d12275d29d3b93177fdf3937d51a` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.99.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.99/ManiacEngine-0.99.mapp) (127 MB) | `7e3a43de329ff2c5b2774a4ffd61723ee6fdb007c876965947e5876bcaa2a105` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- New: Web export (HTML5 / WebGL 2) - Package Project → Web plays your game in the browser
- UI.button invisible mode and gamepad focus; UI.image UV for minimaps
- Building: start health per material, 2×2 edits for floors, stairs and roofs; a skin's own tool model
- GLB files with common exporter mistakes load; on_interact gets the player; smoother local player
- New intro: the M on black, fading in and out
