# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.95, 2026-11-29)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.95-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.95/ManiacEngine-0.95-windows-x64.zip) (79 MB) | `98bbabcea8500315f5b30ce6df6d675137e30ee5bd2016dc3806c7705e0411c6` |
| Linux (x86-64) | [ManiacEngine-0.95-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.95/ManiacEngine-0.95-linux-x86_64.tar.gz) (96 MB) | `0987ec7802dbff4eac786c6f40e0ece4ca3dda2a0d264620d7bd3e4c95c5ea01` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.95-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.95-macos.zip) (74 MB) | `f0a59ee5e48978e01f53bc16d62e0e8bc78093b7ef84fe5c89f15766794d5bf2` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.95.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.95/ManiacEngine-0.95.mapp) (95 MB) | `d4605a57be7c94f11ba20326f65a63a8f8b6c2860d834f9644facc8cdbb0054d` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Character Movement: prone, lean, gravity per character, air control, fall damage; bots stop at cliffs
- Weapons: body and leg damage, empty and round-by-round reloads, spread by stance, scope sway, grenades and an explosion effect, first-person view models
- UI: combo box, widget switcher, wrap and scale boxes, spin box, rich text, tool tips, nested widgets; buttons with a gamepad
- Lua tweens, 3D world-to-screen, camera view control, 2D paths and camera shake, physical materials for steps and impacts
- Godot .tscn scenes import as models; models can keep their own origin; oceans to the horizon; a lighter dedicated server
- The SDK carries the online client
