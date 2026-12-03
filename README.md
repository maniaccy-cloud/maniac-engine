# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.3, 2026-12-03)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.3-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.3/ManiacEngine-1.0.3-windows-setup.exe) (72 MB) | `df792ee112954fee7a1f63e4690f2346eaa23a1e21a51542d95ae09d3ce5bd30` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.3-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.3-macos.dmg) (101 MB) | `780d8edc5c86d912ea15d4acb7b9dc6c1495f614d154800d80eb10b6e5f9eb0f` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.3-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.3/ManiacEngine-1.0.3-amd64.deb) (89 MB) | `547a12ebc0be8751331315ed7f2572549615b74e020d271236f402d940db9ff1` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.3-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.3/ManiacEngine-1.0.3-windows-x64.zip) (118 MB) | `80e00f3aaa0de325d5ab9191000abc222be666b2504859204d03e908e855601f` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.3-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.3/ManiacEngine-1.0.3-linux-x86_64.tar.gz) (134 MB) | `9a01403141b87015568668a91f16646c900c8c67f585842a5ee2505511b51f57` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.3-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.3-macos.zip) (87 MB) | `8ef8b9149b08bbd9dbf2741045a426428fcba9a6959b461f5c2b2c3647dd92a9` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.3.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.3/ManiacEngine-1.0.3.mapp) (132 MB) | `b9eabb8684fa11838e1f5d74bb2f81dc2878da1b410aef6ef79232cd6dd0f175` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- The sun's far shadow distance is saved with the level and set with world.set sun.farShadowDistance (it stayed at 1500 m)
- Far shadows and Virtual Shadow Map pages are drawn at a fixed LOD: no more jumps every ~190 m or trees changing shadow as you come closer
- enter_vehicle works on a vehicle spawned in the same frame
- Docs: the WheelModel: tag for your own wheel models, and how Camera.set_view's yaw relates to actor:forward()
