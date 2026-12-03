# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.2, 2026-12-03)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.2-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.2/ManiacEngine-1.0.2-windows-setup.exe) (71 MB) | `3eb8135904d6f60373f9622240e5fd4e9a204048732939e022903a5b7dc4840e` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.2-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.2-macos.dmg) (102 MB) | `cbe47b2a2fcf6cf01ff406c4816094c560758229ca7ef5e2e2a236d12308c088` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.2-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.2/ManiacEngine-1.0.2-amd64.deb) (89 MB) | `388e2249ead44fd6e7ea1651d30c27da1bf4a6cb416db41aab85a0295214dc0a` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.2-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.2/ManiacEngine-1.0.2-windows-x64.zip) (116 MB) | `179f7f254779f2f938322a5f88c0dba9358018ba01d4f50433a69fef8110549b` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.2-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.2/ManiacEngine-1.0.2-linux-x86_64.tar.gz) (134 MB) | `eb7333c156ad4cc896c79419e3140bf1eb771c12e1e1818e432f2b2fc196a119` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.2-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.2-macos.zip) (87 MB) | `ac428055074cbe2e86b770236c160caa25354e7c8834ab6950ae84bf990db2ff` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.2.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.2/ManiacEngine-1.0.2.mapp) (132 MB) | `5ce2512a763bf5bc16cda0ac77ca6578184d47a7953b15415d372dd232c930da` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Character Creator: brows and lashes are meshes of real hairs (Mindfront's CC0 sets from MakeHuman: 14 brows, 5 lashes), bound to the skin so they follow every face and blink; new Brow Style / Lash Style; the skins' eyelids are no longer orange
- Vehicles and every simulated body are drawn between their last two physics steps above 60 Hz, with their wheels, driver, passengers and the seated player's camera: no shaking at 144 Hz
- Socket "root" is always the actor (VRoid models no longer turned 90 degrees); instance_transform returns the angles it was given; Input.simulate("MouseX") turns the camera on balloons and carriers too
- Every Lua function that takes a position takes x, y, z or a table {x, y, z} / {x=, y=, z=}; Data Validation reads names like "Lap%02d.wav" as a pattern (files that fit are used and packaged), not as a missing file
- glTF errors say what is wrong (a node with two parents, a loop, an index out of range); a per-instance tint with alpha 0 reads as opaque
- Headless screenshots wait 16 frames so far LODs are loaded; DX12 asked for on Linux falls back to OpenGL quietly
