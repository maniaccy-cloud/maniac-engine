# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0, 2026-12-02)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0/ManiacEngine-1.0-windows-setup.exe) (70 MB) | `c2ff5bc999aa42afff2d4be3831dc238c4dcc844b0066c8959765264433cd73f` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0-macos.dmg) (99 MB) | `004f12d536621729845c7179002f7ebd019a5f98bfd52d0b9086b93fcfaf06e5` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0/ManiacEngine-1.0-amd64.deb) (87 MB) | `955e374e805486d11e5ab7724428c7b9df65933ad5c0f330be217ef1d2a7a05e` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0/ManiacEngine-1.0-windows-x64.zip) (113 MB) | `b799da505b3602c90253393669c62fa9db6b088b32141949611634737f7b660a` |
| Linux (x86-64) - portable | [ManiacEngine-1.0-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0/ManiacEngine-1.0-linux-x86_64.tar.gz) (129 MB) | `f8af76a83beb4105c6d6da0ef24f69edc438c5e27359e051ee65337a7bb8fc71` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0-macos.zip) (83 MB) | `2d8e3037d926369ca80c36545aa042e7bbc277fd4ec4053de6744898a1be7cf4` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0/ManiacEngine-1.0.mapp) (127 MB) | `c74bf61c629869cc3ca83498f65579bf7e93b505169d95983976cb3f9ade9380` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Maniac Engine 1.0: installers on every platform - Setup.exe for Windows, a .dmg for macOS, a .deb for Ubuntu / Debian (the zip / tar.gz stay as portable copies)
- AI navigation covers the whole map (every static collider, up to 1 km) and is built on all CPU cores
- Doors become Door links for AI automatically (hinged, sliding, hatches); bots open them as they pass
- No camera shake above 60 Hz; AI LOD; instant 'no path' answers (Engine.reachable); narrow doorways walkable, thin walls respected; move_to/find_path 'within' reach; Engine.preload
- Safe zone: the next circle is known from the start of the wait (Zone.info), with a Centre On Land option
- actor:swap_slots(a, b) for inventories, predicted on the client
