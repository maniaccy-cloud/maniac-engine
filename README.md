# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.12, 2026-12-04)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.12-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.12/ManiacEngine-1.0.12-windows-setup.exe) (73 MB) | `cb3f10cf12220eaf0e36f53c4636f96adda2ca6356ebd7b8616ca3269880debd` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.12-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.12-macos.dmg) (102 MB) | `073d8b1d6c95f6e6b850800c119861183f2a17e730a664c7fa11748462254dae` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.12-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.12/ManiacEngine-1.0.12-amd64.deb) (89 MB) | `707ab472504f5600af01242d6b6461da2c586ae8eaf6074d563f070444debb25` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.12-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.12/ManiacEngine-1.0.12-windows-x64.zip) (119 MB) | `352559f1df362c7faacfdba2bfbfe5fd19d2ba59985a05e8c86f078cb8bb4955` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.12-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.12/ManiacEngine-1.0.12-linux-x86_64.tar.gz) (135 MB) | `2e8734dbf0422ef12ae53bff7320ad171c291f07c655199b369abbc6f24cb805` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.12-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.12-macos.zip) (88 MB) | `e718d7bc27087432e4fbc15276c24d91db3f4b5af69d2a075b88fd284bf1517f` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.12.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.12/ManiacEngine-1.0.12.mapp) (132 MB) | `a666c8e75ae87ad7be5fa3a8dee49f00fdc74f8c304fa8ca9a0e319f9d54ce3d` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Rain saved as "rain" draws rain again (it drew blue-purple Magic dots); Rain.mfx no longer lights an orange light of its own
- A rolled camera picks where the picture shows; Engine.world_to_screen is false before the near plane, past the far one and behind an orthographic camera
- The Fog preset keeps its density under the stylised day; restart_particles() also empties the graphics card's particles; set_particles() with no argument plays
- Save.delete is true only when the slot is really gone; consumables come out of the slot in hand; on_equipped gives the 1-based slot; slot 0 and a count of 0 are refused
- Each wheel step is a press; Input.last_device() follows the newest press; actor:move_to walks the player's pawn; Lua has os.time, os.clock and os.date
