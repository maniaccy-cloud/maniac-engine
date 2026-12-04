- Unreal Engine 5 skeleton: the Mannequin's bones carry UE5's names (pelvis, spine_01, upperarm_l ...); UE5 models and animations find the same bones; the old names still work
- Leader Pose: a character in parts (body, head, clothes) moves as one (skeletalMesh.leaderPose)
- Snap To Ground from the command line, MCP and Lua: actor.snap, actor.move --snap, level.ground, actor:snap_to_ground(), Engine.ground_height()
- No more stripes in the sun's shadows on the ground when looking into a low sun (receiver plane bias, OpenGL / DX12 / Vulkan)
- The MCP server no longer dies on a failing command (file_read on a .glb) and refuses a level of another project
- Presets keep the project's occlusion culling (new set_graphics field occlusion_culling); Epic leaves Maniac RT off on cards without ray tracing hardware
- Wind on instanced meshes without vertex colours bends from the model's foot (no more whole palm swaying); Maniac RT GI settles faster
- A warning when the engine is older than the project it opens
- A progress bar and the percentage in the title while collision is built for many heavy models (the editor no longer looks frozen)

macos: [ManiacEngine-1.0.6-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.6-macos.dmg), SHA-256 `ece7050d92f91247f5390aad7168fe435035aecef28f724ed047397583800693`.

macos: [ManiacEngine-1.0.6-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.6-macos.zip), SHA-256 `2507c9b684c75ad0ec89c372575844f1b0e7a9aa3a05615d8f4b728844059f36`.

The downloads only; the source code is not public. EULA.txt applies.
