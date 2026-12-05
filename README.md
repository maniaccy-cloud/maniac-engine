# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.13, 2026-12-05)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.13-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.13/ManiacEngine-1.0.13-windows-setup.exe) (73 MB) | `5600973c5f640514bc609761db018052d352bd5dd6879675faa99fd91586c549` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.13-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.13-macos.dmg) (103 MB) | `86901170becfcaded76bd62a6242052649cd2e85f3e4ae6e3362f7f3991827ea` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.13-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.13/ManiacEngine-1.0.13-amd64.deb) (89 MB) | `9ae1fd595a3c37f3f95a48fef66717e09175e105a6624c9774e61f4c77a4d751` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.13-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.13/ManiacEngine-1.0.13-windows-x64.zip) (119 MB) | `642a319544fbf2957e08565772a8cdabd8795e9769f6dbbce37f71f4340da058` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.13-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.13/ManiacEngine-1.0.13-linux-x86_64.tar.gz) (135 MB) | `f1880f5d82711df9deeb72e4db7770644ba0e2646c3535081f2109329941d3a5` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.13-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.13-macos.zip) (88 MB) | `1647611e5f4a1d702ef4b5fcd4d12d6b5ae1a2b1a24b9c0e1b86c05acf294ed8` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.13.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.13/ManiacEngine-1.0.13.mapp) (132 MB) | `d1852fa533ce0a74925c9286b30acc9aee43cc246d2ec6743d89b7ab486f4058` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Navigation Bounds (Unreal's Nav Mesh Bounds Volume): the navigation grid is made only inside its box, with its own Cell Size - a big map's grid no longer samples the whole level at Play
- The player's actor:move_to returns true when he walks there (in a level without a navigation grid it said false while he walked)
