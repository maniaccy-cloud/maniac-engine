# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.4, 2026-12-03)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.4-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.4/ManiacEngine-1.0.4-windows-setup.exe) (72 MB) | `92393671cbf8118b5b40f7544ebc1993cc804054d0e48fd8cab6fa80d33ddb83` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.4-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.4-macos.dmg) (100 MB) | `629cf50dafa943d061c1406a6869d396fc95c62fabd820a769ed96382fcd1290` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.4-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.4/ManiacEngine-1.0.4-amd64.deb) (89 MB) | `f8e8d0f9d1f9ab257f8a788b588fe070bea6d8e0475d317b0d1afe1e5bd9c3e0` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.4-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.4/ManiacEngine-1.0.4-windows-x64.zip) (118 MB) | `c466ddff054b9290f057118fe28dbebf154b427ef7c2d7b615bf42430f6764dc` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.4-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.4/ManiacEngine-1.0.4-linux-x86_64.tar.gz) (134 MB) | `879cee59eee986af52bce89adc5e5a405718b1ffc32e859180db84ecb2964664` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.4-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.4-macos.zip) (87 MB) | `91ef9acbbd3718123521b98e8e63555526ad8cd126a88079998a543ed4c30212` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.4.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.4/ManiacEngine-1.0.4.mapp) (132 MB) | `76b068a99c985cbf5908f120cad8f44ba5d8f299f9332e64cc09cedc6cda55ba` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Updates go in even when another Maniac Engine runs from the same folder (an AI assistant's MCP server, a --cmd): it used to restart as the old version without a word; a failure is now shown at the next start, and the update window opens at once
- In the rain, walls are glossy but no longer mirrors, and a light's highlight on detail smaller than a pixel is spread (specular anti-aliasing): no more green/pink dots and dashes of neon lights on facades and palms
