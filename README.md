# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.6, 2026-12-04)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.6-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.6/ManiacEngine-1.0.6-windows-setup.exe) (73 MB) | `197c32697bc7c700a276fe3be651533e838cd1200400a3a150a115e20221d800` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.6-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.6-macos.dmg) (103 MB) | `ece7050d92f91247f5390aad7168fe435035aecef28f724ed047397583800693` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.6-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.6/ManiacEngine-1.0.6-amd64.deb) (89 MB) | `693d469a1c51e745ea016b0295f1bbb44873d12e5882b7d7190ca1ee548b3b07` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.6-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.6/ManiacEngine-1.0.6-windows-x64.zip) (118 MB) | `08fe06dbc26829a3a42285e06505cb0a3b3fb2769266a2af7a79acaca3ace3a3` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.6-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.6/ManiacEngine-1.0.6-linux-x86_64.tar.gz) (134 MB) | `f9c192ef2c52020697b2da044a014cba48a96d05f7c38865e8744c423cba2341` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.6-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.6-macos.zip) (88 MB) | `2507c9b684c75ad0ec89c372575844f1b0e7a9aa3a05615d8f4b728844059f36` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.6.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.6/ManiacEngine-1.0.6.mapp) (132 MB) | `882d9f322735c27ce4991813e102e7e920320a6fab5ea81c7337e3f663fd61cc` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Unreal Engine 5 skeleton: the Mannequin's bones carry UE5's names (pelvis, spine_01, upperarm_l ...); UE5 models and animations find the same bones; the old names still work
- Leader Pose: a character in parts (body, head, clothes) moves as one (skeletalMesh.leaderPose)
- Snap To Ground from the command line, MCP and Lua: actor.snap, actor.move --snap, level.ground, actor:snap_to_ground(), Engine.ground_height()
- No more stripes in the sun's shadows on the ground when looking into a low sun (receiver plane bias, OpenGL / DX12 / Vulkan)
- The MCP server no longer dies on a failing command (file_read on a .glb) and refuses a level of another project
- Presets keep the project's occlusion culling (new set_graphics field occlusion_culling); Epic leaves Maniac RT off on cards without ray tracing hardware
- Wind on instanced meshes without vertex colours bends from the model's foot (no more whole palm swaying); Maniac RT GI settles faster
- A warning when the engine is older than the project it opens
- A progress bar and the percentage in the title while collision is built for many heavy models (the editor no longer looks frozen)
