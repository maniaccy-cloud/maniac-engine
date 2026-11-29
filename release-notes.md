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

macos: [ManiacEngine-0.96-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-0.96-macos.zip), SHA-256 `419f5c587a1636e5e54c13df0da3c047bbd11075ee9a755d739b8961c8838dcc`.

The downloads only; the source code is not public. EULA.txt applies.
