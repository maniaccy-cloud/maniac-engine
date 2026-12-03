# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (1.0.1, 2026-12-03)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) - installer | [ManiacEngine-1.0.1-windows-setup.exe](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.1/ManiacEngine-1.0.1-windows-setup.exe) (70 MB) | `cc299ce1be44c4da97d5e11db95a0bba1f0603a03daffc0457e59c522b2cdbf6` |
| macOS 13.3+ (Apple Silicon) - installer | [ManiacEngine-1.0.1-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.1-macos.dmg) (98 MB) | `92db7366dd3c53d0ca3a34ef2c7e34e5d55a3713a254ea7b9d20ca4afe55f266` |
| Ubuntu / Debian (x86-64) - .deb | [ManiacEngine-1.0.1-amd64.deb](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.1/ManiacEngine-1.0.1-amd64.deb) (87 MB) | `8afcc350635e4b9f063d3e3f6741537766ac723fc4b45c523f0f25d643f0504f` |
| Windows 10 / 11 (64-bit) - portable | [ManiacEngine-1.0.1-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.1/ManiacEngine-1.0.1-windows-x64.zip) (113 MB) | `a30be56e272af77b87ff8ccd76b03c4e20851ad4bce2aba0210783c3ca43bbb1` |
| Linux (x86-64) - portable | [ManiacEngine-1.0.1-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.1/ManiacEngine-1.0.1-linux-x86_64.tar.gz) (129 MB) | `343cdd638cc100d818efca69600dd4144c8fc97dc98839b30f4a1cf5a2277d96` |
| macOS 13.3+ (Apple Silicon) - portable | [ManiacEngine-1.0.1-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.1-macos.zip) (83 MB) | `b2a96850278192e1742b582539006aa2e62b230ff45f76d1f8cd0f0fbd9c85ff` |
| Maniac OS (.mapp, signed) | [ManiacEngine-1.0.1.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v1.0.1/ManiacEngine-1.0.1.mapp) (127 MB) | `deb255d5568cf30416cc9c723567f242f9f43dff22a7d7e91c4dfac634071738` |

Install it: `Setup.exe` on Windows, the `.dmg` on a Mac (drag Maniac Engine to Applications; the first time, right-click >
Open, as it is not signed by Apple), the `.deb` on Ubuntu / Debian (`sudo apt install ./ManiacEngine-<version>-amd64.deb`).
Or take the portable zip / tar.gz: unpack it anywhere and open `ManiacEngine`. On Maniac OS, Maniac Engine is in the Maniac
Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- 144 Hz+ screens: everything attached to the player is drawn with the body; actor:drawn_transform(); socket "root"; Input.simulate moves the camera (MouseX, PadRightX); no Aim on a carrier
- glTF KHR_materials_unlit (VRoid / VRM characters) drawn Unlit; Mesh Grass: grass on a mesh's up-facing faces
- Project Settings > Max FPS and t.MaxFPS; Engine.set_engine_indicators(false) and Engine.engine_prompt() for the game's own HUD
- set_instance_transform / instance_transform: one copy sent alone (trees that shake when hit no longer resend the batch); pooled items stop at their stack size
- Mass.nearest_agent / remove_agent; actor:heading() and steering_toward(); a warning when a script field hides an actor method; hidden static meshes keep their collision; set_component(collision=false) takes the collider away at once
