# Maniac Engine

A game engine and editor for **Windows, Linux, macOS and Maniac OS** by [Maniac Lab](https://maniaclab.app/en/engine/):
levels, lighting, characters, gameplay, online play and packaging. Free to download and use; a royalty of 2% applies
only to what a game earns above US$1,000,000 - see [EULA.txt](EULA.txt).

This repository holds **the downloads only** (Releases). The source code of the engine is not public.

## Download (0.96, 2026-11-29)

| System | File | SHA-256 |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [ManiacEngine-0.96-windows-x64.zip](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.96/ManiacEngine-0.96-windows-x64.zip) (97 MB) | `46ec49b8f7f05193151e951bfa791fc1eb35725c5d61219352ea69e805825c4b` |
| Linux (x86-64) | [ManiacEngine-0.96-linux-x86_64.tar.gz](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.96/ManiacEngine-0.96-linux-x86_64.tar.gz) (112 MB) | `d0e92f9bcf810dd8d407487bca13ea67b2ddd070c155236699268987199a497f` |
| macOS 13.3+ (Apple Silicon) | [ManiacEngine-0.96-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.96-macos.zip) (75 MB) | `419f5c587a1636e5e54c13df0da3c047bbd11075ee9a755d739b8961c8838dcc` |
| Maniac OS (.mapp, signed) | [ManiacEngine-0.96.mapp](https://github.com/maniaccy-cloud/maniac-engine/releases/download/v0.96/ManiacEngine-0.96.mapp) (111 MB) | `5108e2e75bdc359abce23f9fff093b59a0719e2ca516f54265b05e31ab2bb7b3` |

Unpack it anywhere and open `ManiacEngine` (`Maniac Engine.app` on a Mac: the first time, right-click > Open, as it is
not signed by Apple). On Maniac OS, Maniac Engine is in the Maniac Store. The editor updates itself
(Help > Check for Updates; Editor Preferences > Install Updates Automatically).

## For AI assistants (Claude and others)

Maniac Engine runs on a Linux machine with no screen: an assistant can make, play and package a game on its own
machine, without the user's computer. See [AI.md](AI.md) - the steps, and the skill file to give the assistant.

## What is new

- Lua modules work in packaged games (cooked .luac), load() for Lua text
- Lua sees the command line and environment: Engine.args, Engine.arg, Engine.env
- Online from Lua: Http requests, Engine.open_url, Maniac ID sign-in for store purchases
- Every developer can sell his game's coins or gems through the Maniac Store (Shop in Lua), paid to his Stripe account
- Fall damage with an exponent or a curve of points; per-round reloads time their first round
- Windows games package from Linux and Linux games from Windows
- Store purchases from a game: ManiacID.buy, owns and purchases
- Player options from Lua: field of view, look sensitivity, frame-rate limit
- UI.text_field: typing over the game and its menus
- Weapons given with rounds and magazines: give_weapon, give_magazines, set_ammo
- C++ games can open web pages (Platform::openWithSystem in the engine library)
- A game's own Linux program runs on older Linux too (glibc 2.35+), like the engine's
