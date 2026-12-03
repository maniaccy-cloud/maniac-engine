- 144 Hz+ screens: everything attached to the player is drawn with the body; actor:drawn_transform(); socket "root"; Input.simulate moves the camera (MouseX, PadRightX); no Aim on a carrier
- glTF KHR_materials_unlit (VRoid / VRM characters) drawn Unlit; Mesh Grass: grass on a mesh's up-facing faces
- Project Settings > Max FPS and t.MaxFPS; Engine.set_engine_indicators(false) and Engine.engine_prompt() for the game's own HUD
- set_instance_transform / instance_transform: one copy sent alone (trees that shake when hit no longer resend the batch); pooled items stop at their stack size
- Mass.nearest_agent / remove_agent; actor:heading() and steering_toward(); a warning when a script field hides an actor method; hidden static meshes keep their collision; set_component(collision=false) takes the collider away at once

macos: [ManiacEngine-1.0.1-macos.dmg](https://store.maniaclab.app/apps/ManiacEngine-1.0.1-macos.dmg), SHA-256 `92db7366dd3c53d0ca3a34ef2c7e34e5d55a3713a254ea7b9d20ca4afe55f266`.

macos: [ManiacEngine-1.0.1-macos.zip](https://store.maniaclab.app/apps/ManiacEngine-1.0.1-macos.zip), SHA-256 `b2a96850278192e1742b582539006aa2e62b230ff45f76d1f8cd0f0fbd9c85ff`.

The downloads only; the source code is not public. EULA.txt applies.
