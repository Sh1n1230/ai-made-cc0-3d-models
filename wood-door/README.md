# Wooden Door

An old plank door with rusty iron bands in a stone frame, plus a version of the ironwork lying on the floor.

![Wooden Door](previews/overview.jpg)

<table><tr><td><img src="previews/back.jpg" width="280" alt="Wooden Door: back"></td><td><img src="previews/close.jpg" width="280" alt="Wooden Door: close"></td><td><img src="previews/fallen.jpg" width="280" alt="Wooden Door: fallen"></td></tr></table>

| Model | Description | Triangles | Size (m) | Files |
| --- | --- | --- | --- | --- |
| `SM_WoodDoor` | The door. The frame, planks, and ironwork are separate objects | 14,612 | 1.69 × 0.31 × 2.5 | [FBX](models/SM_WoodDoor.fbx) · [GLB](models/SM_WoodDoor.glb) |
| `SM_WoodDoor_IronFallen` | The fallen ironwork, for after the planks are gone | 3,380 | 1.14 × 1.28 × 0.07 | [FBX](models/SM_WoodDoor_IronFallen.fbx) · [GLB](models/SM_WoodDoor_IronFallen.glb) |

Sizes are width × depth × height.

The origin is on the floor at the center of the doorway, so to swing the door open, set a pivot at the hinges first. `SM_WoodDoor_IronFallen` shares that origin, so placing both at the same position lines them up.

## Textures

Three 2048 px texture sets: frame, panel, and iron.

Texture channels:

| File | Contents |
| --- | --- |
| `*_BaseColor.png` | Color (sRGB) |
| `*_Normal.png` | Normal map (OpenGL, +Y) |
| `*_MetallicSmoothness.png` | Red: metallic, alpha: smoothness (Unity layout) |
| `*_AO.png` | Ambient occlusion |

The FBX files use the PNG textures in the same folder. In your engine, assign the metallic/smoothness and AO maps by hand. The GLB files have all maps built in as 2048 px JPEG.
