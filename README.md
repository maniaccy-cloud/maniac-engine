# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.5, 2026-12-04)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.5-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.5/ManiacEngine-1.0.5-windows-setup.exe) (72 MB) | `89aabbef0190e934f2e634c516419e500d6da486f1e769c47c15990ad1f77b95` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.5-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.5-macos.dmg) (103 MB) | `60fae7414101f7d07ba7caf086b45a5e520bec4e144d4975b13aac36617a7355` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.5-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.5/ManiacEngine-1.0.5-amd64.deb) (89 MB) | `defedbea6564991979471be391266358295a208536a6ee4018d150fbc415f3ec` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.5-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.5/ManiacEngine-1.0.5-windows-x64.zip) (118 MB) | `6904a715a40be41534ba2b635ef5ef9c02bf97fc0021c1442cd9411e6d177ec7` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.5-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.5/ManiacEngine-1.0.5-linux-x86_64.tar.gz) (134 MB) | `252e360aa4f51a83a7f231c7a3710086791a274782ad337cf8b2f98e1ec01264` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.5-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.5-macos.zip) (87 MB) | `00def91c4d50096807c9f1708d7eff32559e825d4ae6a008a0610f14b38d3afa` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.5.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.5/ManiacEngine-1.0.5.mapp) (132 MB) | `7b98d81404ae2dea5d58dd772cb09dc57c0d463d0b07199ebdc8676ca9f927a9` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- The navigation grid is kept on disk and read back when the world is the same (Solwake: 16 s at every start, now milliseconds); no false hang report while it is built
- glTF clearcoat is folded into the material's gloss (it came out matte)
- A static mesh that changes nearly every frame no longer makes the GI probes recapture round it; MANIAC_PROFILE=1 logs the probes captured/relit, MANIAC_GI_DEBUG=1 what waits and what changed
