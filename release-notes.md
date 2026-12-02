- Maniac Engine 1.0: installers on every platform - Setup.exe for Windows, a .dmg for macOS, a .deb for Ubuntu / Debian (the zip / tar.gz stay as portable copies)
- AI navigation covers the whole map (every static collider, up to 1 km) and is built on all CPU cores
- Doors become Door links for AI automatically (hinged, sliding, hatches); bots open them as they pass
- No camera shake above 60 Hz; AI LOD; instant 'no path' answers (Engine.reachable); narrow doorways walkable, thin walls respected; move_to/find_path 'within' reach; Engine.preload
- Safe zone: the next circle is known from the start of the wait (Zone.info), with a Centre On Land option
- actor:swap_slots(a, b) for inventories, predicted on the client

macos: [ManiacEngine-1.0-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0-macos.dmg), SHA-256 `004f12d536621729845c7179002f7ebd019a5f98bfd52d0b9086b93fcfaf06e5`.

macos: [ManiacEngine-1.0-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0-macos.zip), SHA-256 `2d8e3037d926369ca80c36545aa042e7bbc277fd4ec4053de6744898a1be7cf4`.

The downloads only; the source code is not public. EULA.txt applies.
