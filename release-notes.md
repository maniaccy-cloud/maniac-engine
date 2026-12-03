- Character Creator: brows and lashes are meshes of real hairs (Mindfront's CC0 sets from MakeHuman: 14 brows, 5 lashes), bound to the skin so they follow every face and blink; new Brow Style / Lash Style; the skins' eyelids are no longer orange
- Vehicles and every simulated body are drawn between their last two physics steps above 60 Hz, with their wheels, driver, passengers and the seated player's camera: no shaking at 144 Hz
- Socket "root" is always the actor (VRoid models no longer turned 90 degrees); instance_transform returns the angles it was given; Input.simulate("MouseX") turns the camera on balloons and carriers too
- Every Lua function that takes a position takes x, y, z or a table {x, y, z} / {x=, y=, z=}; Data Validation reads names like "Lap%02d.wav" as a pattern (files that fit are used and packaged), not as a missing file
- glTF errors say what is wrong (a node with two parents, a loop, an index out of range); a per-instance tint with alpha 0 reads as opaque
- Headless screenshots wait 16 frames so far LODs are loaded; DX12 asked for on Linux falls back to OpenGL quietly

macos: [ManiacEngine-1.0.2-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.2-macos.dmg), SHA-256 `cbe47b2a2fcf6cf01ff406c4816094c560758229ca7ef5e2e2a236d12308c088`.

macos: [ManiacEngine-1.0.2-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.2-macos.zip), SHA-256 `ac428055074cbe2e86b770236c160caa25354e7c8834ab6950ae84bf990db2ff`.

The downloads only; the source code is not public. EULA.txt applies.
