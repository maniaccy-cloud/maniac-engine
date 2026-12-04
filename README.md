# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.7, 2026-12-04)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.7-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.7/ManiacEngine-1.0.7-windows-setup.exe) (73 MB) | `8dcdc0b4fc7ce572fb3c4f91cb55bbf73a47605b9f8634f50851d1b571ac43e0` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.7-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.7-macos.dmg) (101 MB) | `445fc3d231276d947bdaecd9d891b8c197207000ca2d2af5e12cde10826afcbf` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.7-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.7/ManiacEngine-1.0.7-amd64.deb) (89 MB) | `9936d5063e6b50e465445d9ad786a8a195664211b44db7a8688974fecd5d162d` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.7-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.7/ManiacEngine-1.0.7-windows-x64.zip) (118 MB) | `5b3fcb9c894fc199e38a3afb86fc9c8dfdc8444bfa645aa8c952cac62f322070` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.7-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.7/ManiacEngine-1.0.7-linux-x86_64.tar.gz) (134 MB) | `2891b5a59e941686154741e4851f15d1cf355a9849db3bd12e6b738c87aa3aac` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.7-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.7-macos.zip) (88 MB) | `cac28823b675133c1c707cede7a0490d12801d05226aa851f74f704dacc47fc6` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.7.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.7/ManiacEngine-1.0.7.mapp) (132 MB) | `b0e36121bc4788659608fb2f529bb310fc68f4435ff8269593f23194e642a6e6` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Play-tests (play, test from the command line or MCP) keep the game's saves in a folder of their own: a test no longer changes the player's progress
- Engine.level_name() and Engine.level_path() in Lua
- A tint on skeletal meshes: skeletalMesh.tint and actor:set_tint (monsters of several colours from one model)
