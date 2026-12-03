- The navigation grid is kept on disk and read back when the world is the same (Solwake: 16 s at every start, now milliseconds); no false hang report while it is built
- glTF clearcoat is folded into the material's gloss (it came out matte)
- A static mesh that changes nearly every frame no longer makes the GI probes recapture round it; MANIAC_PROFILE=1 logs the probes captured/relit, MANIAC_GI_DEBUG=1 what waits and what changed

macos: [ManiacEngine-1.0.5-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.5-macos.dmg), SHA-256 `60fae7414101f7d07ba7caf086b45a5e520bec4e144d4975b13aac36617a7355`.

macos: [ManiacEngine-1.0.5-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.5-macos.zip), SHA-256 `00def91c4d50096807c9f1708d7eff32559e825d4ae6a008a0610f14b38d3afa`.

The downloads only; the source code is not public. EULA.txt applies.
